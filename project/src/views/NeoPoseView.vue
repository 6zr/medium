<template>
  <v-app id="app-container">
    <div ref="threeContainer" class="three-container"></div>

    <v-btn
      fixed
      top
      right
      fab
      dark
      color="primary"
      class="mt-4 mr-4"
      @click="drawer = !drawer"
      style="z-index: 100;"
    >
      <v-icon>{{ drawer ? 'mdi-close' : 'mdi-menu' }}</v-icon>
    </v-btn>

    <v-navigation-drawer
      v-model="drawer"
      fixed
      right
      temporary
      width="320"
      class="pa-4"
    >
      <div style="height: 60px;"></div> 
    
      <div class="d-flex align-center mb-4">
        <v-icon color="primary" class="mr-2">mdi-human-male-height-variant</v-icon>
        <h3 class="text-h6">Pose Editor</h3>
      </div>
      
      <v-divider class="mb-4"></v-divider>

      <v-subheader>3D Model</v-subheader>
      <v-select
        v-model="selectedModel"
        :items="modelOptions"
        item-text="text"
        item-value="value"
        label="モデル選択"
        outlined
        dense
        prepend-inner-icon="mdi-account"
        @change="changeModel"
        :loading="isLoadingModel"
        class="mb-2"
      ></v-select>

      <v-divider class="mb-4"></v-divider>
    
      <v-subheader>Body Controls</v-subheader>
      
      <div v-for="(label, key) in bodyControls" :key="key" class="d-flex align-center mb-1">
        <v-slider
          v-model="params[key]"
          :label="label"
          :min="ranges[key].min"
          :max="ranges[key].max"
          :step="ranges[key].step || 1"
          thumb-label
          hide-details
          dense
          class="flex-grow-1"
        ></v-slider>
        <v-btn
          icon
          small
          @click="params.frozen[key] = !params.frozen[key]"
          :color="params.frozen[key] ? 'error' : 'grey lighten-1'"
          class="ml-2"
        >
          <v-icon small>{{ params.frozen[key] ? 'mdi-lock' : 'mdi-lock-open-variant' }}</v-icon>
        </v-btn>
      </div>
    
      <v-divider class="my-4"></v-divider>
    
      <v-subheader>Camera & Scene</v-subheader>
      <div v-for="(label, key) in sceneControls" :key="key" class="d-flex align-center mb-1">
        <v-slider
          v-model="params[key]"
          :label="label"
          :min="ranges[key].min"
          :max="ranges[key].max"
          :step="ranges[key].step || 1"
          thumb-label
          hide-details
          dense
          class="flex-grow-1"
        ></v-slider>
        <v-btn
          icon
          small
          @click="params.frozen[key] = !params.frozen[key]"
          :color="params.frozen[key] ? 'error' : 'grey lighten-1'"
          class="ml-2"
        >
          <v-icon small>{{ params.frozen[key] ? 'mdi-lock' : 'mdi-lock-open-variant' }}</v-icon>
        </v-btn>
      </div>

      <div class="d-flex justify-center my-2">
        <v-btn small text color="primary" @click="resetCameraFit">
          <v-icon small left>mdi-image-filter-center-focus</v-icon>
          カメラ位置をモデルにフィット
        </v-btn>
      </div>
    
      <v-divider class="my-4"></v-divider>
    
      <v-subheader>Animation & Audio</v-subheader>
      <v-switch v-model="isDancing" label="ダンスモード (自動ポーズ)" color="secondary"></v-switch>
      <v-slider 
        v-if="isDancing"
        v-model="params.danceSpeed" 
        label="ポーズ切り替え間隔" 
        :min="ranges.danceSpeed.min" 
        :max="ranges.danceSpeed.max" 
        :step="ranges.danceSpeed.step"
        thumb-label
      ></v-slider>

      <v-switch 
        v-model="isAudioEnabled" 
        label="ポーズ・シンセサイザー" 
        color="orange"
        @change="handleAudioToggle"
      ></v-switch>
      <v-select
        v-if="isAudioEnabled"
        v-model="params.waveform"
        :items="['sine', 'square', 'sawtooth', 'triangle']"
        label="波形 (音色)"
        dense
        outlined
        class="mt-2"
        @change="updateWaveform"
      ></v-select>

      <v-divider class="my-4"></v-divider>
      <v-subheader>Stage & Display</v-subheader>
      <v-select
        v-model="selectedBg"
        :items="bgStyles"
        item-text="text"
        item-value="value"
        label="ステージ背景"
        outlined
        dense
        prepend-inner-icon="mdi-checkerboard"
        @change="applyStageStyle"
        class="mb-2"
      ></v-select>
      <v-switch
        v-model="params.showStageGrid"
        label="トレモグリッドを表示"
        color="info"
        hide-details
        class="ma-0 pa-0 mb-2"
      ></v-switch>
      <v-switch
        v-model="params.showAxes"
        label="RGB座標軸を表示"
        color="success"
        hide-details
        class="ma-0 pa-0"
      ></v-switch>
    </v-navigation-drawer>

    <div class="bottom-controls">
      <v-btn
        x-large
        rounded
        color="secondary"
        elevation="10"
        @click="randomize"
        class="white--text px-10"
      >
        <v-icon left>mdi-dice-5</v-icon>
        Random Pose
      </v-btn>
    </div>
  </v-app>
</template>
<style scoped>
/* スライダーの見た目をスマホ向けに調整 */
.three-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

/* 下部中央にボタンを固定 */
.bottom-controls {
  position: fixed;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 50; /* Three.jsより前面、ドロワーより背面 */
}

/* UIパネルが背景を邪魔しないように少し透過させるなどの調整 */
.v-navigation-drawer {
  background-color: rgba(255, 255, 255, 0.9) !important;
}
</style>

<script lang="ts">
import { Component, Vue, Watch } from 'vue-property-decorator';
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader';

// 体パラメータ(bodyControls)の既定スライダー範囲
const DEFAULT_BODY_RANGES: { [key: string]: { min: number; max: number } } = {
    tilt: { min: -45, max: 45 },
    rArm: { min: -30, max: 110 },
    lArm: { min: -30, max: 110 },
    rLeg: { min: -40, max: 40 },
    lLeg: { min: -40, max: 40 },
    lean: { min: -30, max: 30 },
    sideTilt: { min: -20, max: 20 }
};

// モデルごとの範囲の上書き(書いたキーの min/max だけ差し替え)
const MODEL_RANGES: { [file: string]: { [key: string]: { min?: number; max?: number } } } = {
    'real.glb': {
        rArm: { min: -70, max: 70 },
        lArm: { min: -70, max: 70 }
    },
    'real_color.glb': {
        rArm: { min: -70, max: 70 },
        lArm: { min: -70, max: 70 }
    }
};

@Component
export default class PoseSimulator extends Vue {
    // --- UI状態 ---
    private isClosed: boolean = true;
    private isDancing: boolean = false;
    private isAudioEnabled: boolean = false;
    private lastPoseChangeTime: number = 0;
    private drawer: boolean = false; // 初期状態はメニューを閉じておく

    // --- モデル選択 ---
    private modelOptions = [
        { text: 'ネオ (neo.glb)', value: 'neo.glb' },
        { text: 'アベマ (abema_proto.glb)', value: 'abema_proto.glb' },
        { text: 'クマ (bear_claude.glb)', value: 'bear_claude.glb' },
        { text: 'トナカイ (tonakai.glb)', value: 'tonakai.glb' },
        { text: 'リアル (real.glb)', value: 'real.glb' },
        { text: 'リアル・カラー (real_color.glb)', value: 'real_color.glb' }
    ];
    private selectedModel: string = 'neo.glb';
    private isLoadingModel: boolean = false;

    // --- 背景＆ステージ選択 ---
    private bgStyles = [
        { text: 'トレモ (The Grid)', value: 'training' },
        { text: 'ニュートラルグレー', value: 'gray' },
        { text: 'ライトグレー', value: 'light' },
        { text: 'ダーク', value: 'dark' }
    ];
    private selectedBg: string = 'training';

    // --- カメラ＆位置調整用パラメータ ---
    private baseModelOffset: THREE.Vector3 = new THREE.Vector3(0, 0, 0);
    private baseTargetHeight: number = 0.6;
    private baseCameraHeight: number = 0.7;
    private optimalDistance: number = 3.0;
    private isAnimating: boolean = false;

    // --- ステージオブジェクト ---
    private stageGroup: THREE.Group = new THREE.Group();
    private floorMesh: THREE.Mesh | null = null;
    private floorGrid: THREE.GridHelper | null = null;
    private wallGrid: THREE.GridHelper | null = null;

    // --- Audio Nodes ---
    private audioCtx: AudioContext | null = null;
    private masterGain: GainNode | null = null;
    private masterFilter: BiquadFilterNode | null = null;
    private nextNoteTime: number = 0;
    private beatCount: number = 0;

    // --- 音階 (C Major Pentatonic) ---
    private scale: number[] = [
        130.81, 146.83, 164.81, 196.00, 220.00, // C3, D3, E3, G3, A3
        261.63, 293.66, 329.63, 392.00, 440.00, // C4, D4, E4, G4, A4
        523.25, 587.33, 659.25, 783.99, 880.00, // C5, D5, E5, G5, A5
        1046.50 // C6
    ];

    private axesHelper: THREE.AxesHelper | null = null;

    // --- スライダーの目標値 (v-modelと連動) ---
    private params: any = {
        tilt: 0, rArm: 0, lArm: 0, rLeg: 0, lLeg: 0,
        lean: 0, sideTilt: 0, rot: 0, zoom: 3,
        cameraY: 0, targetY: 0,
        danceSpeed: 2.0,
        showStageGrid: true,
        showAxes: true,
        waveform: 'sine',
        frozen: {
            tilt: false, rArm: false, lArm: false, rLeg: false, lLeg: false,
            lean: false, sideTilt: false, rot: false, zoom: false,
            cameraY: false, targetY: false
        }
    };

    // --- 描画用の現在値 (Lerpで目標値に近づく) ---
    private current: any = {
        tilt: 0, rArm: 0, lArm: 0, rLeg: 0, lLeg: 0,
        lean: 0, sideTilt: 0, rot: 0, zoom: 3,
        cameraY: 0, targetY: 0
    };

    // --- UI設定データ ---
    private bodyControls: any = {
        tilt: '首の傾き',
        rArm: '右腕上げ',
        lArm: '左腕上げ',
        rLeg: '右足',
        lLeg: '左足',
        lean: '前後のしなり',
        sideTilt: '左右の傾き'
    };

    private sceneControls: any = {
        rot: '全体回転',
        zoom: 'ズーム',
        cameraY: 'カメラ高さ',
        targetY: '視点の高さ'
    };

    private ranges: any = {
        tilt: { min: -45, max: 45 },
        rArm: { min: -30, max: 110 },
        lArm: { min: -30, max: 110 },
        rLeg: { min: -40, max: 40 },
        lLeg: { min: -40, max: 40 },
        lean: { min: -30, max: 30 },
        sideTilt: { min: -20, max: 20 },
        rot: { min: 0, max: 360 },
        zoom: { min: 0.5, max: 10, step: 0.1 },
        cameraY: { min: -2, max: 2, step: 0.05 },
        targetY: { min: -2, max: 2, step: 0.05 },
        danceSpeed: { min: 0.5, max: 5.0, step: 0.1 }
    };

    // --- Three.js インスタンス (リアクティブ非対象) ---
    private scene!: THREE.Scene;
    private camera!: THREE.PerspectiveCamera;
    private renderer!: THREE.WebGLRenderer;
    private model: THREE.Group | null = null;
    private initialRotations: Map<string, THREE.Euler> = new Map();

    // --- Computed ---
    get currentURL(): string {
        const p = this.params;
        return `?model=${this.selectedModel}&tilt=${p.tilt}&rArm=${p.rArm}&lArm=${p.lArm}&rLeg=${p.rLeg}&lLeg=${p.lLeg}&lean=${p.lean}&sideTilt=${p.sideTilt}&rot=${p.rot}&zoom=${p.zoom}&cameraY=${p.cameraY}&targetY=${p.targetY}`;
    }

    get danceBtnStyle() {
        return {
            background: this.isDancing ? '#44ff44' : '#ff4444',
            color: 'white',
            fontWeight: 'bold'
        };
    }

    // --- Lifecycle ---
    mounted() {
        this.$nextTick(() => {
            this.initThree();
            window.addEventListener('resize', this.onWindowResize);
        });
    }

    // --- Methods ---
    private initThree() {
        const container = this.$refs.threeContainer as HTMLElement;
        if (!container) return;

        this.scene = new THREE.Scene();

        this.renderer = new THREE.WebGLRenderer({ antialias: true });
        this.renderer.setSize(container.clientWidth, container.clientHeight);
        this.renderer.setPixelRatio(window.devicePixelRatio);
        container.appendChild(this.renderer.domElement);
        this.setupViewDrag(this.renderer.domElement);

        // --- ライティング（黒いモデルも輪郭が際立つ格ゲー仕様） ---
        // 1. 環境光＆天・地反射光
        const hemiLight = new THREE.HemisphereLight(0xffffff, 0x3d4452, 0.75);
        this.scene.add(hemiLight);

        // 2. メインキーライト（正面右上）
        const mainLight = new THREE.DirectionalLight(0xffffff, 0.85);
        mainLight.position.set(2, 4, 3);
        this.scene.add(mainLight);

        // 3. リムライト（背面左上からのエッジハイライト：黒い体の輪郭をくっきり際立たせる）
        const rimLight = new THREE.DirectionalLight(0x8cd3ff, 0.75);
        rimLight.position.set(-2, 3, -3);
        this.scene.add(rimLight);

        // 4. フィルライト（正面左下からの補助光：暗部をソフトに補正）
        const fillLight = new THREE.DirectionalLight(0xffffff, 0.35);
        fillLight.position.set(-2, 1, 2);
        this.scene.add(fillLight);

        this.camera = new THREE.PerspectiveCamera(45, container.clientWidth / container.clientHeight, 0.1, 1000);
        this.camera.position.set(0, 1.2, 3);
        this.camera.lookAt(0, 0.6, 0);

        this.axesHelper = new THREE.AxesHelper(5);
        this.scene.add(this.axesHelper);

        // トレモステージの初期化
        this.initStage();

        this.loadModel(this.selectedModel);

        if (!this.isAnimating) {
            this.isAnimating = true;
            this.animate();
        }
    }

    private initStage() {
        this.scene.add(this.stageGroup);

        // 床プレーン (背景と同化しつつ微細な質感を出す)
        const floorGeo = new THREE.PlaneGeometry(60, 60);
        // 床はモデルより先に描き、深度を書かない（ポーズで床下に入った部分が隠れて消えるのを防ぐ）
        const floorMat = new THREE.MeshBasicMaterial({ color: 0x21252d, depthWrite: false });
        this.floorMesh = new THREE.Mesh(floorGeo, floorMat);
        this.floorMesh.renderOrder = -2;
        this.floorMesh.rotation.x = -Math.PI / 2;
        this.floorMesh.position.y = -0.01;
        this.stageGroup.add(this.floorMesh);

        // 床グリッド (トレモの床マス目：主軸ネオンシアン、一般マス目ダークスレート)
        this.floorGrid = new THREE.GridHelper(60, 60, 0x00e5ff, 0x3d4756);
        this.floorGrid.position.y = 0;
        this.floorGrid.renderOrder = -1;
        (this.floorGrid.material as THREE.Material).depthWrite = false;
        this.stageGroup.add(this.floorGrid);

        // 壁グリッド (格ゲーの背面ウォールグリッド)
        this.wallGrid = new THREE.GridHelper(60, 60, 0x00e5ff, 0x303743);
        this.wallGrid.rotation.x = Math.PI / 2;
        this.wallGrid.position.set(0, 30, -10);
        this.stageGroup.add(this.wallGrid);

        this.applyStageStyle();
    }

    public applyStageStyle() {
        if (!this.scene) return;

        if (this.selectedBg === 'training') {
            const bgCol = 0x272c35;
            this.scene.background = new THREE.Color(bgCol);
            this.scene.fog = new THREE.Fog(bgCol, 10, 40);
            if (this.floorMesh) (this.floorMesh.material as THREE.MeshBasicMaterial).color.setHex(0x20242c);
            if (this.floorGrid) this.floorGrid.visible = true;
            if (this.wallGrid) this.wallGrid.visible = true;
        } else if (this.selectedBg === 'gray') {
            const bgCol = 0x4a515c;
            this.scene.background = new THREE.Color(bgCol);
            this.scene.fog = new THREE.Fog(bgCol, 15, 50);
            if (this.floorMesh) (this.floorMesh.material as THREE.MeshBasicMaterial).color.setHex(0x3e444f);
            if (this.floorGrid) this.floorGrid.visible = true;
            if (this.wallGrid) this.wallGrid.visible = false;
        } else if (this.selectedBg === 'light') {
            const bgCol = 0x88909b;
            this.scene.background = new THREE.Color(bgCol);
            this.scene.fog = new THREE.Fog(bgCol, 15, 50);
            if (this.floorMesh) (this.floorMesh.material as THREE.MeshBasicMaterial).color.setHex(0x7a828d);
            if (this.floorGrid) this.floorGrid.visible = true;
            if (this.wallGrid) this.wallGrid.visible = false;
        } else { // dark
            const bgCol = 0x111317;
            this.scene.background = new THREE.Color(bgCol);
            this.scene.fog = new THREE.Fog(bgCol, 10, 35);
            if (this.floorMesh) (this.floorMesh.material as THREE.MeshBasicMaterial).color.setHex(0x0e1014);
            if (this.floorGrid) this.floorGrid.visible = true;
            if (this.wallGrid) this.wallGrid.visible = false;
        }
    }

    public changeModel(filename: string) {
        this.loadModel(filename);
    }

    // ドラッグで視点操作: 横=全体回転、縦=カメラ高さ（スライダーと連動）
    private setupViewDrag(el: HTMLElement) {
        el.style.touchAction = 'none';
        el.style.cursor = 'grab';
        let lastX = 0;
        let lastY = 0;
        let dragging = false;

        el.addEventListener('pointerdown', (e: PointerEvent) => {
            dragging = true;
            lastX = e.clientX;
            lastY = e.clientY;
            el.setPointerCapture(e.pointerId);
            el.style.cursor = 'grabbing';
        });
        el.addEventListener('pointermove', (e: PointerEvent) => {
            if (!dragging) return;
            const dx = e.clientX - lastX;
            const dy = e.clientY - lastY;
            lastX = e.clientX;
            lastY = e.clientY;

            if (!this.params.frozen.rot) {
                // 0〜360でループさせる。currentも同じだけずらして逆回転を防ぐ
                const next = this.params.rot + dx * 0.5;
                const wrapped = ((next % 360) + 360) % 360;
                this.current.rot += wrapped - next;
                this.params.rot = wrapped;
            }
            if (!this.params.frozen.cameraY) {
                const r = this.ranges.cameraY;
                const span = r.max - r.min;
                this.params.cameraY = Math.min(r.max, Math.max(r.min, this.params.cameraY + dy * span * 0.003));
            }
        });
        const end = (e: PointerEvent) => {
            dragging = false;
            el.style.cursor = 'grab';
            if (el.hasPointerCapture(e.pointerId)) el.releasePointerCapture(e.pointerId);
        };
        el.addEventListener('pointerup', end);
        el.addEventListener('pointercancel', end);
    }

    // モデルごとの範囲を既定値から作り直し、現在値を範囲内に収める
    private applyModelRanges(filename: string) {
        const overrides = MODEL_RANGES[filename] || {};
        Object.keys(this.bodyControls).forEach((key: string) => {
            const r = { ...DEFAULT_BODY_RANGES[key], ...(overrides[key] || {}) };
            this.$set(this.ranges, key, r);
            [this.params, this.current].forEach((target: any) => {
                target[key] = Math.min(r.max, Math.max(r.min, target[key]));
            });
        });
    }

    private loadModel(filename: string) {
        this.isLoadingModel = true;
        this.applyModelRanges(filename);

        if (this.model) {
            this.scene.remove(this.model);
            this.model = null;
        }

        const loader = new GLTFLoader();
        const url = `${process.env.BASE_URL}resources/glb/${filename}`;

        loader.load(url, (gltf) => {
            this.model = gltf.scene;
            this.scene.add(this.model);

            this.initialRotations.clear();
            this.model.traverse((obj: any) => {
                if (obj.isBone) {
                    this.initialRotations.set(obj.name, obj.rotation.clone());
                }
            });

            this.fitModelCamera(this.model);
            this.isLoadingModel = false;
        }, undefined, (error) => {
            console.error("モデル読み込みエラー:", error);
            this.isLoadingModel = false;
        });
    }

    private fitModelCamera(model: THREE.Group) {
        // モデル全体のバウンディングボックスを計算
        const box = new THREE.Box3().setFromObject(model);
        const size = box.getSize(new THREE.Vector3());
        const center = box.getCenter(new THREE.Vector3());

        // モデルの足を地面(Y=0)に合わせ、水平方向(X,Z)を中心(0,0)に移動するベースオフセット
        this.baseModelOffset.set(-center.x, -box.min.y, -center.z);
        model.position.copy(this.baseModelOffset);

        const height = Math.max(size.y, 0.5);
        this.baseTargetHeight = height * 0.55;
        this.baseCameraHeight = height * 0.6;

        // カメラ画角とアスペクト比からモデル全体が収まる距離を計算
        const container = this.$refs.threeContainer as HTMLElement;
        const aspect = container && container.clientHeight > 0 ? (container.clientWidth / container.clientHeight) : 1;
        const fovRad = THREE.MathUtils.degToRad(this.camera.fov);

        const distY = (size.y / 2) / Math.tan(fovRad / 2);
        // 全体回転でも収まるよう、水平方向は x/z の大きい方を使い、手前側の奥行き分だけカメラを引く
        const halfDepth = size.z / 2;
        const horizontal = Math.max(size.x, size.z) / 2;
        const distX = horizontal / (Math.tan(fovRad / 2) * aspect);
        this.optimalDistance = (Math.max(distY, distX) + halfDepth) * 1.35;

        // モデルのサイズに合わせて壁グリッドの位置とフォグ距離を自動調整
        if (this.wallGrid) {
            const wallZ = -Math.max(6, this.optimalDistance * 1.3);
            this.wallGrid.position.set(0, 30, wallZ);
        }
        if (this.scene && this.scene.fog) {
            const fogNear = Math.max(8, this.optimalDistance * 1.2);
            const fogFar = Math.max(30, this.optimalDistance * 4.0);
            (this.scene.fog as THREE.Fog).near = fogNear;
            (this.scene.fog as THREE.Fog).far = fogFar;
        }

        // ズームやカメラ高さの調整レンジをモデルの大きさに合わせて更新
        this.ranges.zoom.min = Math.max(0.5, parseFloat((this.optimalDistance * 0.25).toFixed(1)));
        this.ranges.zoom.max = parseFloat((this.optimalDistance * 3.0).toFixed(1));
        this.ranges.zoom.step = parseFloat((this.optimalDistance * 0.05).toFixed(2));

        const heightRange = parseFloat((height * 0.8).toFixed(1));
        // カメラ高さは真上近くまで上げられるよう、他より広めにとる
        const camRange = parseFloat((height * 2.5).toFixed(1));
        this.ranges.cameraY.min = -camRange;
        this.ranges.cameraY.max = camRange;
        this.ranges.cameraY.step = parseFloat((camRange * 0.05).toFixed(2));

        this.ranges.targetY.min = -heightRange;
        this.ranges.targetY.max = heightRange;
        this.ranges.targetY.step = parseFloat((heightRange * 0.05).toFixed(2));

        this.resetCameraFit();
    }

    public resetCameraFit() {
        this.params.zoom = parseFloat(this.optimalDistance.toFixed(1));
        this.params.cameraY = 0;
        this.params.targetY = 0;
        this.current.zoom = this.params.zoom;
        this.current.cameraY = 0;
        this.current.targetY = 0;
    }

    @Watch('isDancing')
    onDancingChange(val: boolean) {
        if (val) {
            this.lastPoseChangeTime = Date.now() / 1000;
        }
    }

    public toggleDance() {
        this.isDancing = !this.isDancing;
        if (this.isDancing) this.lastPoseChangeTime = Date.now() / 1000;
    }

    public randomize() {
        const excludeKeys = ['danceSpeed', 'cameraY', 'targetY'];
        Object.keys(this.ranges).forEach((key: string) => {
            if (excludeKeys.includes(key)) return;
            if (this.params.frozen && this.params.frozen[key]) return; // 固定されている場合はスキップ
            const r = this.ranges[key];
            const val = Math.random() * (r.max - r.min) + r.min;
            this.params[key] = key === 'zoom' ? parseFloat(val.toFixed(1)) : Math.round(val);
        });
    }

    private initAudio() {
        if (this.audioCtx) return;
        
        this.audioCtx = new (window.AudioContext || (window as any).webkitAudioContext)();
        
        this.masterFilter = this.audioCtx.createBiquadFilter();
        this.masterFilter.type = 'lowpass';
        this.masterFilter.Q.value = 1;
        
        this.masterGain = this.audioCtx.createGain();
        this.masterGain.gain.value = 0.5; // 全体の音量
        
        this.masterFilter.connect(this.masterGain);
        this.masterGain.connect(this.audioCtx.destination);
        
        this.nextNoteTime = this.audioCtx.currentTime;
    }

    private handleAudioToggle() {
        if (this.isAudioEnabled) {
            this.initAudio();
            if (this.audioCtx?.state === 'suspended') {
                this.audioCtx.resume();
            }
        }
    }

    private updateWaveform() {
        // 現在は playNote 内で params.waveform を参照しているため個別更新は不要
    }

    private getFreq(index: number): number {
        const i = Math.max(0, Math.min(this.scale.length - 1, Math.floor(index)));
        return this.scale[i];
    }

    private playNote(freq: number, time: number, type: 'melody' | 'drum' = 'melody') {
        if (!this.audioCtx || !this.masterFilter) return;

        const osc = this.audioCtx.createOscillator();
        const g = this.audioCtx.createGain();
        
        osc.connect(g);
        g.connect(this.masterFilter);

        if (type === 'melody') {
            osc.type = this.params.waveform;
            osc.frequency.setValueAtTime(freq, time);
            
            // エンベロープ (音の立ち上がりと消え方)
            // 腕の上げ具合で「余韻」の長さを変える
            const release = 0.1 + ((this.current.rArm + this.current.lArm + 60) / 200) * 0.5;
            
            g.gain.setValueAtTime(0, time);
            g.gain.linearRampToValueAtTime(0.2, time + 0.02);
            g.gain.exponentialRampToValueAtTime(0.001, time + release);
            
            osc.start(time);
            osc.stop(time + release + 0.1);
        } else {
            // ドラム (バスドラム的な低い音)
            osc.type = 'sine';
            osc.frequency.setValueAtTime(150, time);
            osc.frequency.exponentialRampToValueAtTime(40, time + 0.1);
            
            g.gain.setValueAtTime(0, time);
            g.gain.linearRampToValueAtTime(0.6, time + 0.01);
            g.gain.exponentialRampToValueAtTime(0.001, time + 0.2);
            
            osc.start(time);
            osc.stop(time + 0.3);
        }
    }

    private scheduler() {
        if (!this.audioCtx || !this.isAudioEnabled || !this.isDancing) return;

        // 1/8拍子ごとにスケジュール (danceSpeedが1ポーズ/2秒なら、8分音符は0.25秒)
        const secondsPerBeat = (this.params.danceSpeed / 8); 
        
        while (this.nextNoteTime < this.audioCtx.currentTime + 0.1) {
            // 8拍（1サイクル）ごとにポーズをランダム化 (音と同期)
            if (this.beatCount % 8 === 0) {
                this.randomize();
            }

            const c = this.current;
            
            // 1. アルペジオ (伴奏: 1/8拍子)
            const baseIdx = (c.tilt + 45) / 10 + 5;
            const octaveShift = Math.floor(c.lean / 20) * 2;
            
            // 拍数に応じて和音の音を分散させる (0, 2, 4, 7 ...)
            const chordPattern = [0, 2, 4, 7, 5, 2, 0, -2];
            const noteIdx = baseIdx + octaveShift + chordPattern[this.beatCount % 8];
            
            this.playNote(this.getFreq(noteIdx), this.nextNoteTime, 'melody');

            // 1b. 主旋律 (メロディ: 1/2拍子 = 4ステップごと)
            // アルペジオより1オクターブ高く、ゆったり鳴らす
            if (this.beatCount % 4 === 0) {
                // 首の傾き(tilt)を主旋律の跳躍幅にする
                const melodyJump = Math.floor(c.tilt / 15);
                const melodyIdx = baseIdx + octaveShift + 5 + melodyJump; // +5でオクターブ上げ
                this.playNote(this.getFreq(melodyIdx), this.nextNoteTime, 'melody');
            }

            // 2. リズム (4拍に1回ドラム)
            if (this.beatCount % 8 === 0) {
                this.playNote(60, this.nextNoteTime, 'drum');
            }

            // 3. フィルター更新 (マスターにかける)
            const armSum = (c.rArm + c.lArm + 60) / 220; 
            const cutoff = 600 + (armSum * 4000);
            this.masterFilter?.frequency.setTargetAtTime(cutoff, this.nextNoteTime, 0.1);

            this.nextNoteTime += secondsPerBeat;
            this.beatCount++;
        }
    }

    private animate() {
        // console.log("Looping...");
        requestAnimationFrame(this.animate);

        // シンセサイザーがOFFでもダンスモード単独で自動ポーズ変更が動作するようにする
        if (this.isDancing && !this.isAudioEnabled) {
            const now = Date.now() / 1000;
            if (now - this.lastPoseChangeTime > this.params.danceSpeed) {
                this.randomize();
                this.lastPoseChangeTime = now;
            }
        }

        this.updateLerp();
        this.updateBones();
        this.scheduler();

        if (this.stageGroup) {
            this.stageGroup.visible = this.params.showStageGrid;
        }

        if (this.axesHelper) {
            this.axesHelper.visible = this.params.showAxes;
        }

        if (this.renderer && this.scene && this.camera) {
            this.renderer.render(this.scene, this.camera);
        }
    }

    private updateLerp() {
        const lerpSpeed = 0.1;
        // currentの各値をparamsにじわじわ近づける
        Object.keys(this.current).forEach((key: string) => {
            this.current[key] += (this.params[key] - this.current[key]) * lerpSpeed;
        });
    }

    private updateBones() {
        if (!this.model) return;

        const toRad = (d: number) => d * (Math.PI / 180);
        const c = this.current;

        this.model.traverse((obj: any) => {
            if (obj.isBone && this.initialRotations.has(obj.name)) {
                const init = this.initialRotations.get(obj.name)!;
                obj.rotation.copy(init);

                // ドット区切り (ボーン.003 など) でもマッチするように正規化
                const normName = obj.name.replace(/\./g, '');

                if (normName === 'ボーン003') obj.rotation.z += toRad(c.tilt);
                if (normName === 'ボーン006R') obj.rotation.z += toRad(c.rArm);
                if (normName === 'ボーン006L') obj.rotation.z += toRad(-c.lArm);
                if (normName === 'ボーン009R') obj.rotation.x += toRad(c.rLeg);
                if (normName === 'ボーン009L') obj.rotation.x += toRad(c.lLeg);
                if (normName === 'ボーン002') obj.rotation.x += toRad(c.lean * 0.6);
                if (normName === 'ボーン001') {
                    obj.rotation.x += toRad(c.lean * 0.4);
                    obj.rotation.z += toRad(c.sideTilt);
                }
            }
        });

        // モデル全体の変形・位置補正（モデル自動フィットのベースオフセットに加算）
        this.model.rotation.y = toRad(c.rot);
        this.model.rotation.z = toRad(c.sideTilt);
        this.model.position.x = this.baseModelOffset.x + (toRad(c.sideTilt) * -0.5);
        this.model.position.y = this.baseModelOffset.y + (Math.abs(c.sideTilt) * 0.02);
        this.model.position.z = this.baseModelOffset.z;

        // カメラ位置・注視点の更新
        if (this.camera) {
            const camY = this.baseCameraHeight + c.cameraY;
            const targetY = this.baseTargetHeight + c.targetY;
            this.camera.position.set(0, camY, c.zoom);
            this.camera.lookAt(0, targetY, 0);
        }
    }

    private onWindowResize() {
        const container = this.$refs.threeContainer as HTMLElement;
        if (!this.camera || !this.renderer || !container) return;
        const width = container.clientWidth || window.innerWidth;
        const height = container.clientHeight || window.innerHeight;
        this.camera.aspect = width / height;
        this.camera.updateProjectionMatrix();
        this.renderer.setSize(width, height);
    }
}
</script>
