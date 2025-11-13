# 02. コア技術解説

この章では、MonkeyPaintシステムで使用される主要な技術について詳しく解説します。

## 1. WebGLRenderTarget

### 概念

WebGLRenderTargetは、画面に直接レンダリングせず、テクスチャにレンダリングするための仕組みです。Unityの`RenderTexture`に相当します。

### Three.jsでの使用方法

```javascript
const renderTarget = new THREE.WebGLRenderTarget(width, height, {
    format: THREE.RGBAFormat,
    type: THREE.UnsignedByteType,
    depthBuffer: false,
    stencilBuffer: false,
    colorSpace: THREE.NoColorSpace
});

// レンダリング
renderer.setRenderTarget(renderTarget);
renderer.render(scene, camera);
renderer.setRenderTarget(null); // 画面に戻す
```

### MonkeyPaintでの実装

`ScenePainter.js:615-634`で定義される`FeedbackTexture.makeTarget`メソッド：

```javascript
let makeTarget = this.makeTarget = () => {
    let rt = new THREE.WebGLRenderTarget(texture.image.width, texture.image.height, {
        format: THREE.RGBAFormat,
        type: THREE.UnsignedByteType,
        depthBuffer: false,
        stencilBuffer: false,
        colorSpace: THREE.NoColorSpace
    });

    // レンダーターゲットを追跡するためのID管理
    rt.texture.userData.renderTargetId = rt.texture.uuid;
    FeedbackTexture.renderTargetMap[rt.texture.uuid] = rt;

    return rt;
}
```

### 重要な設定項目

| パラメータ | 値 | 理由 |
|-----------|-----|------|
| `format` | `RGBAFormat` | フルカラー情報を保持 |
| `type` | `UnsignedByteType` | 8ビット/チャンネル（十分な精度） |
| `depthBuffer` | `false` | 2Dテクスチャ処理では不要 |
| `stencilBuffer` | `false` | ステンシル処理は未使用 |
| `colorSpace` | `NoColorSpace` | 線形空間で処理（ガンマ補正なし） |

### r123での互換性

Three.js r123では`colorSpace`ではなく`encoding`を使用：

```javascript
// r160
colorSpace: THREE.NoColorSpace

// r123
encoding: THREE.LinearEncoding
```

## 2. シェーダインジェクション（onBeforeCompile）

### 概念

Three.jsの標準マテリアル（`MeshStandardMaterial`など）のシェーダコードを実行時に書き換える技術です。完全なカスタムシェーダを書くことなく、既存のライティングや機能を維持しながら拡張できます。

### 基本パターン

```javascript
material.onBeforeCompile = (shader, renderer) => {
    // ユニフォームの追加
    shader.uniforms.myUniform = { value: 0.0 };

    // 頂点シェーダの変更
    shader.vertexShader = 'uniform float myUniform;\n' + shader.vertexShader;

    // フラグメントシェーダの変更
    shader.fragmentShader = shader.fragmentShader.replace(
        '#include <output_fragment>',
        `
        #include <output_fragment>
        gl_FragColor.rgb *= myUniform;
        `
    );
};
```

### MonkeyPaintでのパッチ関数

`ScenePainter.js:12`で定義される汎用ヘルパー：

```javascript
let patch = (obj, fld, ck, fn) =>
    obj[fld] = obj[fld].replace(
        `#include <${ck}>`,
        fn(THREE.ShaderChunk[ck], `#include <${ck}>`)
    );
```

使用例（`ScenePainter.js:305-310`）：

```javascript
patch(shader, 'vertexShader', 'fog_vertex', (ck, ckinc) => {
    return ckinc + `
        vWorldPosition = (uMatrixWorld * vec4(transformed, 1.0)).xyz;
    `
});
```

### Three.jsのShaderChunk

Three.jsのシェーダは`#include`ディレクティブで構成されています：

```glsl
// 頂点シェーダの例
#include <common>
#include <uv_pars_vertex>
#include <color_pars_vertex>
// ... 多数のチャンク

void main() {
    #include <beginnormal_vertex>
    #include <begin_vertex>
    #include <project_vertex>
    // ...
}
```

利用可能なチャンクは`THREE.ShaderChunk`オブジェクトで確認できます。

### 主要な注入ポイント

| チャンク名 | 位置 | 用途 |
|-----------|------|------|
| `begin_vertex` | 頂点変換の開始 | 頂点位置のカスタマイズ |
| `fog_vertex` | フォグ計算の後 | ワールド座標の計算 |
| `output_fragment` | 最終カラー出力前 | フラグメントカラーの変更 |

### r123での互換性

チャンクの構造は比較的安定していますが、以下の点に注意：

1. **vMapUv vs vUv**
   - r160: `vMapUv`（マテリアルマップ用UV）
   - r123: `vUv`（基本UV）

2. **normal_pars_vertex チャンクの存在確認**

   `ScenePainter.js:533`の実装：
   ```javascript
   if (shader.vertexShader.indexOf('normal_pars_vertex') < 0) {
       // 法線変数を手動で追加
   }
   ```

## 3. ピンポンレンダリング（Ping-Pong Rendering）

### 概念

フィードバックループを実現するため、2つのレンダーターゲット間でテクスチャを交互に入れ替える技術です。

**問題**: WebGLでは、同じテクスチャに対して同時に読み書きできません。

**解決策**: 2つのレンダーターゲットを用意し、交互に使用します：
- フレームN: ターゲットAから読み取り、ターゲットBに書き込み
- フレームN+1: ターゲットBから読み取り、ターゲットAに書き込み

### MonkeyPaintでの実装

`ScenePainter.js:656-660`のswapメソッド：

```javascript
let swap = this.swap = () => {
    let sv = renderTarget;
    this.renderTarget = renderTarget = offRenderTarget;
    this.offRenderTarget = offRenderTarget = sv;
}
```

使用例（`ScenePainter.js:684-692`）：

```javascript
this.renderUVMeshToTarget = (destination) => {
    this.feedbackTexture.renderOperation(destination, (renderer, scene, camera) => {
        renderer.render(scene, camera);
        renderer.render(uvScene, camera);
    });

    this.feedbackTexture.swap(); // ★スワップ
}
```

### フロー図

```
初期状態:
  renderTarget (RT0) ← 元のテクスチャ
  offRenderTarget (RT1) ← 空

フレーム1:
  読み取り: RT0
  書き込み: RT1
  swap() → RT0とRT1を入れ替え

フレーム2:
  読み取り: RT1（旧RT0の内容）
  書き込み: RT0
  swap() → RT0とRT1を入れ替え

...繰り返し
```

### renderOperation ヘルパー

`ScenePainter.js:661-673`で定義：

```javascript
this.renderOperation = (destination, fn) => {
    let saveTarg = renderer.getRenderTarget();
    renderer.setRenderTarget(destination);

    let acSave = renderer.autoClearColor;
    renderer.autoClearColor = false; // ★クリアを無効化（累積）

    fn(renderer, scene, camera);

    renderer.autoClearColor = acSave;
    renderer.setRenderTarget(saveTarg);
}
```

`autoClearColor = false`により、既存の内容の上に描画（累積）できます。

## 4. UV座標の3D空間への変換

### 概念

通常、UV座標は2D（u, v）ですが、このシステムでは3D座標（x, y, z）として扱います：
- `u` → `x`
- `v` → `y`
- `0` → `z`

これにより、オルソグラフィックカメラでUV空間を直接レンダリングできます。

### 実装（頂点シェーダ）

`ScenePainter.js:551-560`：

```javascript
patch(shader, 'vertexShader', 'begin_vertex', (ck) => {
    return `
        #include <begin_vertex>
        #ifdef USE_MAP
            vWorldPosition = (uMatrixWorld * vec4(transformed, 1.)).xyz;
            transformed = vec3(vMapUv, 0.); // ★UV → 3D変換
        #endif
    `
});
```

処理の流れ：
1. 元の3D頂点座標を`vWorldPosition`に保存
2. `transformed`（最終的な頂点位置）を`vec3(vMapUv, 0.)`に置き換え
3. これにより、UV空間に「平らに」展開されたメッシュがレンダリングされる

### カメラ設定

`ScenePainter.js:649`でオルソグラフィックカメラを使用：

```javascript
const camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
```

- 視野: (-1, -1) から (1, 1)
- UV座標の範囲(0〜1)をカバーするため、メッシュは2x2のPlaneGeometryで描画

### なぜこの方法？

1. **シンプルさ**: 既存のラスタライザを活用
2. **正確性**: 各UVトライアングルが正確にピクセルにマッピングされる
3. **統合性**: Three.jsのマテリアルシステムと統合可能

## 5. レイキャスティング

### 概念

マウスのスクリーン座標から3D空間のワールド座標を取得する技術です。

### Three.jsでの実装

`CursorNode.js:64-68`：

```javascript
this.raycast = (object) => {
    raycaster.setFromCamera(this.mouse, this.camera);
    return raycaster.intersectObjects([object], true);
}
```

### マウス座標の正規化

`CursorNode.js:117-126`：

```javascript
updateCursorPosition(event) {
    const rect = this.renderer.domElement.getBoundingClientRect();
    let x = (event.clientX - rect.left);
    let y = (event.clientY - rect.top);

    this.fragMouse.set(x, y); // ピクセル座標

    x /= rect.width;
    y /= rect.height;

    this.fragMouse.y = rect.height - this.fragMouse.y; // Y軸反転
    this.mouse.set(x * 2 - 1, -y * 2 + 1); // 正規化（-1〜1）
}
```

### ブラシ位置の取得

`ScenePainter.js:512-522`：

```javascript
paintMesh.onBeforeRender = () => {
    let hits = cursorNode.raycast(paintMesh)
    if (hits[0]) {
        let v = uBrushPoint.value;
        v.copy(hits[0].point); // ワールド座標

        let n = uBrushNormal.value;
        n.copy(hits[0].face.normal).add(v);
        n.sub(v); // 法線ベクトル
    } else {
        uBrushPoint.value.set(0, -1000, 0); // 画面外
    }

    if ((buttons == 1) && (drawing || replaying))
        draw();
}
```

## 6. FeedbackTextureシステム

### 構造

`ScenePainter.js:613-674`で定義されるクラス：

```javascript
function FeedbackTexture(texture, renderer) {
    this.renderTarget = makeTarget();      // メインターゲット
    this.offRenderTarget = makeTarget();   // オフターゲット

    const geometry = new THREE.PlaneGeometry(2, 2);
    const material = new THREE.MeshBasicMaterial({ map: texture });
    const mesh = new THREE.Mesh(geometry, material);

    const scene = new THREE.Scene();
    scene.add(mesh);

    const camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);

    // 初期レンダリング（元のテクスチャをコピー）
    renderer.setRenderTarget(renderTarget);
    renderer.render(scene, camera);
    renderer.setRenderTarget(null);
}
```

### 初期化処理

元のテクスチャをレンダーターゲットにコピーすることで、以降のペイント処理のベースとなります。

### メソッド

1. **makeTarget()**: レンダーターゲットの生成
2. **swap()**: ピンポン用のスワップ
3. **renderOperation()**: レンダーターゲットへの安全なレンダリング

## まとめ

これらのコア技術が組み合わさることで、GPU上での効率的なペイント処理が実現されています：

1. **WebGLRenderTarget**: オフスクリーンレンダリング
2. **シェーダインジェクション**: 柔軟なシェーダカスタマイズ
3. **ピンポンレンダリング**: フィードバックループ
4. **UV→3D変換**: UV空間でのレンダリング
5. **レイキャスティング**: マウス→ワールド座標
6. **FeedbackTexture**: 統合システム

次の章では、これらの技術を使用した具体的なペイントアルゴリズムを解説します。

→ [03. ペイントアルゴリズム詳細](./03_paint_algorithm.md)
