# 07. 8th Wall移植ガイド

この章では、MonkeyPaintシステムを8th Wallプロジェクトに移植する際の具体的な手順と注意点を解説します。

## 8th Wall環境の特徴

### 制約と特性

| 項目 | 詳細 |
|------|------|
| **Three.jsバージョン** | r123（固定） |
| **レンダラー** | 8th Wallが管理（XR8.Threejs.xrScene()） |
| **カメラ** | AR用カメラ（8th Wallが管理） |
| **レンダーループ** | 8th Wallのフレームワーク内 |
| **パフォーマンス** | モバイルデバイスが主ターゲット |

### 利点

- Three.jsが既に統合されている
- AR機能との統合が容易
- レンダリングパイプラインが最適化済み

## 移植手順

### ステップ1: ファイルの準備

#### 必要なファイル

MonkeyPaintから以下のファイルを移植：

```
src/
├── ScenePainter.js      # ペイント処理の核心
├── CursorNode.js        # カーソル処理（要修正）
└── UnwrapUVs.js         # UV自動生成（オプション）
```

#### 不要なファイル

- `MonkeyPaint.js`: 8th Wallのパイプラインと統合するため再実装
- `ThreeQuery.js`: 必須ではない
- `index.html`: 8th Wallプロジェクトのものを使用

### ステップ2: ScenePainter.jsの修正

#### 2.1 UV変数名の置換

**方法1: 一括置換**

`ScenePainter.js`内の全ての`vMapUv`を`vUv`に置換：

```bash
# Unix/Linux/Mac
sed -i 's/vMapUv/vUv/g' ScenePainter.js

# Windows (PowerShell)
(Get-Content ScenePainter.js) -replace 'vMapUv', 'vUv' | Set-Content ScenePainter.js
```

**方法2: 動的対応**

ファイルの先頭に追加：

```javascript
// Three.js r123互換性レイヤー
const UV_VAR = 'vUv';  // r123用

// シェーダ内で使用
`transformed = vec3(${UV_VAR}, 0.);`
```

#### 2.2 ColorSpace/Encoding の変更

```javascript
// 変更前（r160）
texture.colorSpace = THREE.SRGBColorSpace;
renderTargetOptions.colorSpace = THREE.NoColorSpace;
renderer.outputColorSpace = 'srgb-linear';

// 変更後（r123）
texture.encoding = THREE.sRGBEncoding;
renderTargetOptions.encoding = THREE.LinearEncoding;
renderer.outputEncoding = THREE.LinearEncoding;
```

#### 2.3 Textureサイズの取得

```javascript
// 変更前（r160）
const width = sourceTexture.source.data.width;
const height = sourceTexture.source.data.height;

// 変更後（r123）
const width = sourceTexture.image.width;
const height = sourceTexture.image.height;
```

`ScenePainter.js:707-708`を修正：

```javascript
let uPaintTextureSize = {
    value: new THREE.Vector2(
        sourceTexture.image.width,
        sourceTexture.image.height
    )
}
```

### ステップ3: 8th Wallパイプラインへの統合

#### 3.1 基本構造

```javascript
// 8th Wallパイプラインコンポーネント
const paintPipelineModule = () => {
    let scenePainter = null;
    let paintMesh = null;

    return {
        name: 'paintpipeline',

        onStart: ({ canvas, canvasWidth, canvasHeight }) => {
            const { scene, camera, renderer } = XR8.Threejs.xrScene();

            // ScenePainterの初期化は、モデルロード後に行う
        },

        onUpdate: ({ processCpuResult }) => {
            if (scenePainter) {
                const time = performance.now();
                scenePainter.update(time);
            }
        },

        onRender: () => {
            // 8th Wallが自動的にレンダリング
        }
    }
}

// パイプラインの追加
XR8.addCameraPipelineModules([
    paintPipelineModule(),
    XR8.GlTextureRenderer.pipelineModule(),
    XR8.Threejs.pipelineModule(),
    XR8.XrController.pipelineModule(),
    XRExtras.AlmostThere.pipelineModule(),
    XRExtras.FullWindowCanvas.pipelineModule(),
    XRExtras.Loading.pipelineModule(),
    XRExtras.RuntimeError.pipelineModule(),
]);
```

#### 3.2 ScenePainterの初期化

```javascript
onStart: ({ canvas, canvasWidth, canvasHeight }) => {
    const { scene, camera, renderer } = XR8.Threejs.xrScene();

    // GLTFLoaderのインポートパスを確認
    const loader = new THREE.GLTFLoader();

    loader.load('path/to/model.glb', (gltf) => {
        const model = gltf.scene;

        // CursorNodeの初期化（後述）
        const cursorNode = new CursorNode(camera, renderer);

        // PaintAppの初期化
        const PaintApp = window.PaintApp;  // グローバルに公開
        const painterApp = new PaintApp({
            THREE,
            GLTFLoader: THREE.GLTFLoader,
            GLTFExporter: THREE.GLTFExporter,
            scene,
            camera,
            controls: null,  // 8th WallではOrbitControlsは不使用
            renderer,
            gui: null,  // GUIは無効化またはモバイル用UIに置き換え
            cursorNode
        });

        // ScenePainterの作成
        scenePainter = new painterApp.ScenePainter(model);
        paintMesh = model;  // 参照を保持
    });
}
```

### ステップ4: CursorNodeの修正

8th WallはARカメラを使用するため、CursorNodeのレイキャスティングを調整する必要があります。

#### 4.1 タッチイベントへの対応

```javascript
export default class CursorNode {
    constructor(camera, renderer) {
        this.camera = camera;
        this.renderer = renderer;

        this.mouse = new THREE.Vector2();
        this.fragMouse = new THREE.Vector2();

        const raycaster = new THREE.Raycaster();

        this.raycast = (object) => {
            raycaster.setFromCamera(this.mouse, this.camera);
            return raycaster.intersectObjects([object], true);
        }

        this.addEventListeners();
    }

    updateCursorPosition(event) {
        // タッチまたはマウスイベントから座標を取得
        let clientX, clientY;

        if (event.touches && event.touches.length > 0) {
            // タッチイベント
            clientX = event.touches[0].clientX;
            clientY = event.touches[0].clientY;
        } else {
            // マウスイベント
            clientX = event.clientX;
            clientY = event.clientY;
        }

        const rect = this.renderer.domElement.getBoundingClientRect();
        let x = (clientX - rect.left);
        let y = (clientY - rect.top);

        this.fragMouse.set(x, y);

        x /= rect.width;
        y /= rect.height;

        this.fragMouse.y = rect.height - this.fragMouse.y;
        this.mouse.set(x * 2 - 1, -y * 2 + 1);
    }

    addEventListeners() {
        const canvas = this.renderer.domElement;

        // タッチイベント
        canvas.addEventListener('touchstart', (e) => {
            e.preventDefault();
            this.updateCursorPosition(e);
        });

        canvas.addEventListener('touchmove', (e) => {
            e.preventDefault();
            this.updateCursorPosition(e);
        });

        // マウスイベント（デバッグ用）
        canvas.addEventListener('pointermove', (e) => {
            this.updateCursorPosition(e);
        });
    }
}
```

#### 4.2 カーソルビジュアルの削除

8th WallのARでは、カーソル表示は不要または別の方法で実装します：

```javascript
// CursorNode.js内の以下を削除またはコメントアウト
// - this.plane（カーソル表示用メッシュ）
// - TextureLoaderによるcursor.pngの読み込み
// - カメラへの追加
```

### ステップ5: インタラクションの調整

#### 5.1 タッチイベントの処理

8th Wallではマウスではなくタッチが主要な入力です：

```javascript
// ScenePainter.js内のイベントリスナー修正

let drawing = false;
let touchIdentifier = null;

// pointerdown → touchstart
canvas.addEventListener('touchstart', (e) => {
    e.preventDefault();

    if (e.touches.length === 1) {
        touchIdentifier = e.touches[0].identifier;

        const hits = cursorNode.raycast(paintMesh);
        if (hits.length > 0) {
            drawing = true;
        }
    }
});

// pointerup → touchend
canvas.addEventListener('touchend', (e) => {
    e.preventDefault();
    drawing = false;
    touchIdentifier = null;
});

// touchmoveは既にCursorNodeで処理
```

#### 5.2 OrbitControlsの削除

8th WallではARカメラが使用されるため、OrbitControlsは不要です：

```javascript
// 削除または無効化
// const controls = new OrbitControls(camera, renderer.domElement);

// PaintApp初期化時にnullを渡す
const painterApp = new PaintApp({
    // ...
    controls: null,  // OrbitControlsなし
    // ...
});
```

`ScenePainter.js`内のcontrols参照を全て削除または条件分岐：

```javascript
// 変更前
controls.enabled = !(cursorNode.raycast(paintMesh).length > 0);

// 変更後
if (controls) {
    controls.enabled = !(cursorNode.raycast(paintMesh).length > 0);
}
```

### ステップ6: GUIの処理

#### オプション1: GUIを無効化

モバイルでは画面が小さいため、lil-guiは不向きです：

```javascript
const painterApp = new PaintApp({
    // ...
    gui: null,  // GUIを無効化
    // ...
});

// ScenePainter.js内でguiの使用を条件分岐
if (gui) {
    gui.add(brushUniforms.uBrushStrength, "value", 0, 1.).name("Strength");
    // ...
}
```

#### オプション2: モバイルUIの実装

HTMLボタンやスライダーで置き換え：

```html
<!-- index.html -->
<div id="paint-controls">
    <input type="range" id="brush-size" min="0.002" max="0.2" step="0.001" value="0.01">
    <input type="color" id="brush-color" value="#ff0000">
    <button id="export-btn">Export</button>
</div>
```

```javascript
// JavaScript
document.getElementById('brush-size').addEventListener('input', (e) => {
    brushUniforms.uBrushSize.value.x = parseFloat(e.target.value);
});

document.getElementById('brush-color').addEventListener('change', (e) => {
    const color = new THREE.Color(e.target.value);
    brushUniforms.uBrushColor.value.set(color.r, color.g, color.b, 1);
});

document.getElementById('export-btn').addEventListener('click', () => {
    scenePainter.exportScene();
});
```

### ステップ7: パフォーマンス最適化

#### 7.1 テクスチャ解像度の調整

モバイルでは低解像度のテクスチャを使用：

```javascript
// 元のテクスチャがない場合のデフォルトサイズを削減
canv.width = canv.height = 512;  // 1024 → 512
```

#### 7.2 Dilation範囲の削減

```glsl
// ScenePainter.js Dilationシェーダ内
const float rad = 8.;  // 16. → 8.（検索範囲を半減）
```

パフォーマンスは4倍向上（32x32 → 16x16）。

#### 7.3 フレームスキップ

高負荷な処理をフレームスキップ：

```javascript
let frameCount = 0;

onUpdate: ({ processCpuResult }) => {
    frameCount++;

    if (scenePainter && frameCount % 2 === 0) {  // 2フレームに1回
        const time = performance.now();
        scenePainter.update(time);
    }
}
```

### ステップ8: エクスポート機能

#### 8.1 GLTFExporterの確認

Three.js r123でGLTFExporterが利用可能か確認：

```javascript
if (THREE.GLTFExporter) {
    // エクスポート機能を有効化
} else {
    console.warn('GLTFExporter not available in this version');
}
```

#### 8.2 ダウンロード処理

モバイルブラウザでは、ファイルのダウンロードに制約があります：

```javascript
function downloadBlob(blob, filename) {
    // iOS Safariでの動作を確認
    const link = document.createElement('a');
    link.href = URL.createObjectURL(blob);
    link.download = filename;
    link.click();

    // または、共有APIを使用
    if (navigator.share) {
        navigator.share({
            files: [new File([blob], filename, { type: blob.type })]
        });
    }
}
```

## トラブルシューティング

### 問題1: シェーダコンパイルエラー

**症状**: コンソールに"Shader compilation failed"

**原因**: UV変数名の不一致、またはShaderChunkの差異

**解決策**:
1. `vMapUv`が全て`vUv`に置換されているか確認
2. シェーダコードをコンソールに出力して確認：
   ```javascript
   material.onBeforeCompile = (shader) => {
       console.log('Vertex Shader:', shader.vertexShader);
       console.log('Fragment Shader:', shader.fragmentShader);
   }
   ```

### 問題2: テクスチャが真っ黒

**症状**: ペイント後のテクスチャが黒く表示される

**原因**: 色空間設定の不一致

**解決策**:
```javascript
// テクスチャのencodingを確認
console.log('Texture encoding:', texture.encoding);

// sRGBに設定
texture.encoding = THREE.sRGBEncoding;
texture.needsUpdate = true;
```

### 問題3: レイキャストが機能しない

**症状**: タッチしてもペイントされない

**原因**: カメラのプロジェクション行列やレイキャストの設定

**解決策**:
```javascript
// レイキャスト結果をデバッグ
const hits = cursorNode.raycast(paintMesh);
console.log('Raycast hits:', hits.length, hits);

// カメラの設定を確認
console.log('Camera:', camera.type, camera.projectionMatrix);
```

### 問題4: パフォーマンスが悪い

**症状**: フレームレートが低い

**解決策**:
1. テクスチャ解像度を512x512に削減
2. Dilation範囲を8に削減
3. フレームスキップを実装
4. 不要なシーンオブジェクトを削除

## 移植チェックリスト

### コード修正

- [ ] `vMapUv` → `vUv` に全て置換
- [ ] `colorSpace` → `encoding` に変更
- [ ] `source.data` → `image` に変更
- [ ] `outputColorSpace` → `outputEncoding` に変更

### 8th Wall統合

- [ ] パイプラインモジュールの実装
- [ ] `XR8.Threejs.xrScene()`からシーン・カメラ・レンダラーを取得
- [ ] OrbitControlsの削除または無効化
- [ ] GUIの無効化またはモバイルUIへの置き換え

### インタラクション

- [ ] タッチイベントの実装
- [ ] CursorNodeのタッチ対応
- [ ] カーソルビジュアルの調整

### パフォーマンス

- [ ] テクスチャ解像度の最適化
- [ ] Dilation範囲の調整
- [ ] フレームスキップの検討

### テスト

- [ ] デスクトップブラウザでの動作確認
- [ ] モバイルブラウザでの動作確認
- [ ] ARシーンでの動作確認
- [ ] パフォーマンス測定

## まとめ

8th Wallへの移植の要点：

1. **バージョン互換性**: r123用にコードを調整
2. **パイプライン統合**: 8th Wallのフレームワーク内で動作
3. **モバイル最適化**: タッチ対応、パフォーマンス調整
4. **UIの簡素化**: GUIを削除またはモバイルUIに置き換え

次の章では、補足情報とリファレンスを提供します。

→ [08. 補足とリファレンス](./08_appendix.md)
