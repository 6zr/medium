<template>
  <v-container class="doremi-editor">
    <v-card class="pa-4 mb-4">
      <v-card-title>ドレミエディタ</v-card-title>
      <v-card-text>
        <v-row align="center" no-gutters>
          <v-btn color="primary" class="mr-2" @click="togglePlay">
            <v-icon>{{ isPlaying ? 'mdi-stop' : 'mdi-play' }}</v-icon>
            {{ isPlaying ? '停止' : '再生' }}
          </v-btn>
          <v-btn outlined class="mr-2" @click="clearGrid">
            クリア
          </v-btn>
          <v-checkbox
            v-model="isRepeat"
            label="リピート"
            hide-details
            dense
            class="mt-0 pt-0 mr-4"
          ></v-checkbox>
          <v-spacer></v-spacer>
          <span class="text-caption grey--text mr-2">※実効BPMは半分程度です</span>
          <v-text-field
            v-model.number="bpm"
            label="BPM"
            type="number"
            hide-details
            dense
            style="max-width: 80px"
            @change="updateBpm"
          ></v-text-field>
        </v-row>
      </v-card-text>

      <div class="editor-container mt-4">
        <div class="piano-roll-wrapper" ref="scrollContainer">
          <div class="piano-roll">
            <!-- Time markers -->
            <div class="time-axis">
              <div class="pitch-label-spacer"></div>
              <div v-for="step in totalSteps" :key="`time-${step}`" class="time-marker" :class="{ 'measure-start': (step - 1) % 4 === 0 }">
                {{ step }}
              </div>
            </div>

            <!-- Grid Rows -->
            <div v-for="(pitch, pIdx) in reversedPitches" :key="pitch.note" class="pitch-row">
              <div class="pitch-label" :class="{ 'is-sharp': pitch.isSharp }">
                {{ pitch.label }}
              </div>
              <div
                v-for="stepIdx in totalSteps"
                :key="`cell-${pIdx}-${stepIdx}`"
                class="grid-cell"
                :class="{
                  'is-active': grid[stepIdx - 1] === (allPitches.length - 1 - pIdx),
                  'is-playing': currentStep === (stepIdx - 1),
                  'measure-start': (stepIdx - 1) % 4 === 0
                }"
                @click="toggleNote(stepIdx - 1, allPitches.length - 1 - pIdx)"
              ></div>
            </div>
          </div>
        </div>
      </div>

      <v-divider class="my-4"></v-divider>

      <v-card-actions>
        <v-text-field
          v-model="doremiString"
          label="生成されたドレミ譜"
          readonly
          outlined
          hide-details
          append-icon="mdi-content-copy"
          @click:append="copyToClipboard"
        ></v-text-field>
        <v-btn color="secondary" class="ml-2" :to="{ path: '/melody', query: { q: doremiString } }">
          演奏ページで開く
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-container>
</template>

<script lang="ts">
import { Component, Vue } from 'vue-property-decorator';
import * as Tone from 'tone';

interface PitchInfo {
  note: string;
  label: string;
  isSharp: boolean;
}

@Component
export default class DoremiEditorView extends Vue {
  totalSteps = 32;
  bpm = 240;
  grid: (number | null)[] = new Array(32).fill(null);
  currentStep = -1;
  isPlaying = false;
  isRepeat = false;
  synth: Tone.Synth | null = null;
  loop: Tone.Loop | null = null;

  allPitches: PitchInfo[] = [
    { note: 'C3', label: 'ド↓', isSharp: false },
    { note: 'C#3', label: 'ド*↓', isSharp: true },
    { note: 'D3', label: 'レ↓', isSharp: false },
    { note: 'D#3', label: 'レ*↓', isSharp: true },
    { note: 'E3', label: 'ミ↓', isSharp: false },
    { note: 'F3', label: 'ファ↓', isSharp: false },
    { note: 'F#3', label: 'ファ*↓', isSharp: true },
    { note: 'G3', label: 'ソ↓', isSharp: false },
    { note: 'G#3', label: 'ソ*↓', isSharp: true },
    { note: 'A3', label: 'ラ↓', isSharp: false },
    { note: 'A#3', label: 'ラ*↓', isSharp: true },
    { note: 'B3', label: 'シ↓', isSharp: false },
    { note: 'C4', label: 'ド', isSharp: false },
    { note: 'C#4', label: 'ド*', isSharp: true },
    { note: 'D4', label: 'レ', isSharp: false },
    { note: 'D#4', label: 'レ*', isSharp: true },
    { note: 'E4', label: 'ミ', isSharp: false },
    { note: 'F4', label: 'ファ', isSharp: false },
    { note: 'F#4', label: 'ファ*', isSharp: true },
    { note: 'G4', label: 'ソ', isSharp: false },
    { note: 'G#4', label: 'ソ*', isSharp: true },
    { note: 'A4', label: 'ラ', isSharp: false },
    { note: 'A#4', label: 'ラ*', isSharp: true },
    { note: 'B4', label: 'シ', isSharp: false },
    { note: 'C5', label: 'ド↑', isSharp: false },
    { note: 'E4', label: 'モ', isSharp: false }, // モ は仮でE4で鳴らす
  ];

  get reversedPitches() {
    return [...this.allPitches].reverse();
  }

  get doremiString() {
    const hankakuMap: { [key: string]: string } = {
      'ド': 'ﾄﾞ', 'レ': 'ﾚ', 'ミ': 'ﾐ', 'ファ': 'ﾌｧ', 'ソ': 'ｿ', 'ラ': 'ﾗ', 'シ': 'ｼ', 'モ': 'ﾓ'
    };

    let result = '';
    let i = 0;
    while (i < this.totalSteps) {
      const pitchIdx = this.grid[i];
      if (pitchIdx === null) {
        result += '・';
        i++;
        continue;
      }

      const pitch = this.allPitches[pitchIdx];
      let count = 1;
      while (i + count < this.totalSteps && this.grid[i + count] === pitchIdx) {
        count++;
      }

      const baseLabel = pitch.label.replace(/[*↑↓]/g, '');
      const decorations = pitch.label.substring(baseLabel.length);
      const hankakuBase = hankakuMap[baseLabel] || baseLabel;

      if (count === 1) {
        // 1マスだけ = 16分音符（半角）
        result += hankakuBase + decorations;
      } else {
        // 2マス以上
        // 偶数か奇数かでベースを決める
        if (count % 2 === 0) {
          // 2, 4, 6... マス: 全角ベース + 長音
          result += baseLabel + decorations;
          for (let j = 0; j < (count / 2) - 1; j++) {
            result += 'ー';
          }
        } else {
          // 3, 5, 7... マス: 全角ベース + 長音 + 半角長音
          result += baseLabel + decorations;
          for (let j = 0; j < Math.floor(count / 2) - 1; j++) {
            result += 'ー';
          }
          result += 'ｰ'; // 最後の0.5分を半角長音で補う
        }
      }
      i += count;
    }
    return result;
  }

  mounted() {
    this.synth = new Tone.Synth().toDestination();
    Tone.Transport.bpm.value = this.bpm;
  }

  beforeDestroy() {
    this.stop();
    if (this.synth) {
      this.synth.dispose();
    }
  }

  toggleNote(step: number, pitchIdx: number) {
    if (this.grid[step] === pitchIdx) {
      this.$set(this.grid, step, null);
    } else {
      this.$set(this.grid, step, pitchIdx);
      // 音を確認
      if (this.synth) {
        this.synth.triggerAttackRelease(this.allPitches[pitchIdx].note, '16n');
      }
    }
  }

  togglePlay() {
    if (this.isPlaying) {
      this.stop();
    } else {
      this.start();
    }
  }

  async start() {
    await Tone.start();
    this.currentStep = -1;
    
    this.loop = new Tone.Loop((time) => {
      const lastStep = this.currentStep;
      this.currentStep++;

      // 終端に達した時の処理
      if (this.currentStep >= this.totalSteps) {
        if (this.isRepeat) {
          this.currentStep = 0;
        } else {
          // リピートオフの場合は停止
          Tone.Draw.schedule(() => {
            this.stop();
          }, time);
          return;
        }
      }
      
      const currentPitchIdx = this.grid[this.currentStep];
      const prevPitchIdx = lastStep >= 0 && lastStep < this.totalSteps ? this.grid[lastStep] : null;

      if (currentPitchIdx !== null && this.synth) {
        // 音が変わった場合、または(リピート時の)開始点の場合はトリガー
        if (currentPitchIdx !== prevPitchIdx || this.currentStep === 0) {
          this.synth.triggerAttackRelease(this.allPitches[currentPitchIdx].note, '8n', time);
        }
      }
    }, '8n').start(0);

    Tone.Transport.start();
    this.isPlaying = true;
  }

  stop() {
    Tone.Transport.stop();
    Tone.Transport.cancel();
    if (this.loop) {
      this.loop.dispose();
      this.loop = null;
    }
    this.isPlaying = false;
    this.currentStep = -1;
  }

  clearGrid() {
    this.grid = new Array(this.totalSteps).fill(null);
  }

  updateBpm() {
    Tone.Transport.bpm.value = this.bpm;
  }

  copyToClipboard() {
    navigator.clipboard.writeText(this.doremiString).then(() => {
      // 本来はSnackbarなどで通知したいが、まずは簡易的に
      alert('コピーしました');
    });
  }
}
</script>

<style scoped>
.editor-container {
  overflow-x: auto;
  border: 1px solid #ccc;
  background: #f9f9f9;
}

.piano-roll-wrapper {
  min-width: fit-content;
}

.piano-roll {
  display: flex;
  flex-direction: column;
}

.time-axis {
  display: flex;
  border-bottom: 2px solid #666;
  background: #eee;
  position: sticky;
  top: 0;
  z-index: 2;
}

.pitch-label-spacer {
  width: 80px;
  flex-shrink: 0;
  border-right: 2px solid #666;
}

.time-marker {
  width: 30px;
  text-align: center;
  font-size: 10px;
  border-right: 1px solid #ccc;
  flex-shrink: 0;
}

.time-marker.measure-start {
  border-left: 2px solid #333;
}

.pitch-row {
  display: flex;
  height: 24px;
  border-bottom: 1px solid #eee;
}

.pitch-label {
  width: 80px;
  font-size: 12px;
  display: flex;
  align-items: center;
  padding-left: 8px;
  background: white;
  border-right: 2px solid #666;
  position: sticky;
  left: 0;
  z-index: 1;
  flex-shrink: 0;
}

.pitch-label.is-sharp {
  background: #f0f0f0;
  color: #666;
}

.grid-cell {
  width: 30px;
  flex-shrink: 0;
  border-right: 1px solid #eee;
  cursor: pointer;
}

.grid-cell:hover {
  background: rgba(0, 0, 255, 0.05);
}

.grid-cell.is-active {
  background: #4caf50;
  box-shadow: inset 0 0 4px rgba(0,0,0,0.2);
}

.grid-cell.is-playing {
  background: rgba(255, 235, 59, 0.3);
}

.grid-cell.is-active.is-playing {
  background: #8bc34a;
}

.grid-cell.measure-start {
  border-left: 1px solid #999;
}
</style>
