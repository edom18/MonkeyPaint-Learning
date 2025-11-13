# 03. ペイントアルゴリズム詳細

この章では、MonkeyPaintのペイント処理アルゴリズムをステップバイステップで解説します。

## 全体フロー

```
1. 初期化フェーズ
   ├─ モデルとテクスチャの読み込み
   ├─ FeedbackTextureシステムの構築
   └─ UVMaskの生成

2. ペイントループ（フレーム毎）
   ├─ レイキャストでブラシ位置を取得
   ├─ UVメッシュをレンダリング（ペイント適用）
   ├─ Dilation処理
   └─ 結果をメインメッシュに適用

3. エクスポート
   └─ レンダーターゲット→Canvas→GLB
```

## フェーズ1: 初期化

### 1.1 モデルの準備

`ScenePainter.js:68-84`でテクスチャとUVの存在確認：

```javascript
if (!sourceMesh.material.map) {
    alert("Object has no Texture/Material assigned..")
    let canv = document.createElement('canvas');
    canv.width = canv.height = 1024;
    let ctx = canv.getContext('2d');
    ctx.fillStyle = 'white'
    ctx.fillRect(0, 0, canv.width, canv.height)

    sourceMesh.material.map = new THREE.Texture(canv)
    sourceMesh.material.map.colorSpace = THREE.SRGBColorSpace;
    sourceMesh.material.map.needsUpdate = true;
}

if (!sourceMesh.geometry.attributes.uv) {
    alert("Object has no UV map..")
    UnwrapUVs(sourceMesh.geometry); // 自動UV生成
}
```

**重要**: テクスチャがない場合は白色の1024x1024キャンバスを作成します。UVがない場合は自動生成されます。

### 1.2 FeedbackTextureシステムの構築

`ScenePainter.js:93`：

```javascript
let texTransformer = new TextureTransformer(sourceMesh.material.map, renderer)
```

`TextureTransformer`は`FeedbackTexture`をラップし、UV空間レンダリングのシーンを管理します。

### 1.3 UVメッシュのセットアップ

`ScenePainter.js:354-363`：

```javascript
let uvMesh = sourceMesh;
uvMesh.parent.add(paintMesh);
uvMesh.material = uvMesh.material.clone();

camera.add(uvMesh);
uvMesh.rotation.set(0, 0, 0);
uvMesh.position.set(-4.5, -3, -20);
uvMesh.scale.set(2, 2, 2);
uvMesh.position.set(-1, -1, 0);
texTransformer.uvScene.add(uvMesh); // UV空間レンダリング用シーン
```

**注意**: `uvMesh`はソースメッシュと同じオブジェクトですが、`texTransformer.uvScene`に追加されることで、別の空間でレンダリングされます。

### 1.4 UVMaskの生成

`ScenePainter.js:365`：

```javascript
let dilator = new Dilator(texTransformer, uvMesh, previewPlane, paintMesh);
```

`Dilator`のコンストラクタ内（`ScenePainter.js:701`）で`UVMask`が生成されます：

```javascript
let uvMask = new UVMask(texTransformer, uvMesh.material, uvMesh);
```

## フェーズ2: ペイント処理

### 2.1 ブラシパラメータ

`ScenePainter.js:21-34`で定義：

```javascript
let brushUniforms = {
    uBrushStrength: { value: 0.2 },      // 強さ（0〜1）
    uBrushHardness: { value: 0.2 },      // 硬さ（0〜1）
    uBrushSize: { value: new THREE.Vector3(.1, .1, .1) },  // サイズ
    uBrushColor: { value: new THREE.Vector4(1, 0, 0, 1) }  // 色（RGBA）
}
```

これらはGUIから変更可能です。

### 2.2 レイキャストとブラシ位置の取得

`ScenePainter.js:511-529`の`paintMesh.onBeforeRender`：

```javascript
paintMesh.onBeforeRender = () => {
    let hits = cursorNode.raycast(paintMesh)

    if (hits[0]) {
        // ブラシ位置（ワールド座標）
        let v = uBrushPoint.value;
        v.copy(hits[0].point)

        // ブラシ法線
        let n = uBrushNormal.value;
        n.copy(hits[0].face.normal).add(v)
        n.sub(v);
    } else {
        // 画面外に配置
        uBrushPoint.value.set(0, -1000, 0)
    }

    // マウスボタン1が押されている場合、ペイント
    if ((buttons == 1) && (drawing || replaying))
        draw();
}
```

**フロー**:
1. レイキャストでマウス位置のワールド座標を取得
2. `uBrushPoint`に設定
3. マウスボタンが押されている場合、`draw()`を呼び出し

### 2.3 ペイント適用（draw関数）

`ScenePainter.js:467-486`：

```javascript
let draw = () => {
    let fbt = texTransformer.feedbackTexture;
    let iterations = 0;

    do {
        try {
            updateReplay(); // リプレイシステム
        } catch (e) {
            console.log(e)
            replaying = false;
            replay = []
        }

        // UVメッシュの入力テクスチャを前フレームの結果に設定
        uvMesh.material.map = fbt.renderTarget.texture;

        // UVメッシュをオフレンダーターゲットにレンダリング
        texTransformer.renderUVMeshToTarget(fbt.offRenderTarget);

        // プレビューと実際のメッシュにテクスチャを適用
        previewPlane.material.map = fbt.renderTarget.texture;
        paintMesh.material.map = fbt.renderTarget.texture;

        // 次のフレーム用に入力を更新
        uvMesh.material.map = fbt.offRenderTarget.texture;

        iterations++;
    } while (replaying && (iterations < 100))

    dilator.apply(fbt); // Dilation処理
}
```

**重要な処理**:
1. `uvMesh.material.map = fbt.renderTarget.texture`: 前フレームの結果を読み取り元に
2. `texTransformer.renderUVMeshToTarget(fbt.offRenderTarget)`: ペイント処理
3. `dilator.apply(fbt)`: シーム削減処理

### 2.4 UV空間でのレンダリング

`ScenePainter.js:684-692`の`TextureTransformer.renderUVMeshToTarget`：

```javascript
this.renderUVMeshToTarget = (destination) => {
    this.feedbackTexture.renderOperation(destination, (renderer, scene, camera) => {
        renderer.render(scene, camera);      // 元のシーンをレンダリング
        renderer.render(uvScene, camera);    // UVシーンを上書き
    });

    this.feedbackTexture.swap() // ピンポンスワップ
}
```

**2回のレンダリング**:
1. `scene`: 元のテクスチャをコピー（`FeedbackTexture.mesh`）
2. `uvScene`: UVメッシュをペイント（ブラシの影響を適用）

`autoClearColor = false`により、2つ目のレンダリングは1つ目の上に累積されます。

## UVメッシュシェーダの詳細

### 頂点シェーダ（UV→3D変換）

`ScenePainter.js:532-560`の`uvMesh.material.onBeforeCompile`：

```javascript
shader.vertexShader = `
    varying vec3 vWorldPosition;
    uniform mat4 uMatrixWorld;
` + shader.vertexShader;

patch(shader, 'vertexShader', 'begin_vertex', (ck) => {
    return `
        #include <begin_vertex>
        #ifdef USE_MAP
            vWorldPosition = (uMatrixWorld * vec4(transformed, 1.)).xyz;
            transformed = vec3(vMapUv, 0.);
        #endif
    `
});
```

**処理**:
1. 元の3D座標を`vWorldPosition`（varying変数）に保存
2. `transformed`（出力頂点位置）を`vec3(vMapUv, 0.)`に置き換え

これにより：
- **ラスタライザ**: UV座標系でトライアングルをラスタライズ
- **フラグメントシェーダ**: 各ピクセル（テクセル）が元のワールド座標を`vWorldPosition`で取得可能

### フラグメントシェーダ（ペイント適用）

`ScenePainter.js:562-608`：

```glsl
// ユニフォーム変数の追加
uniform vec4 uBrushColor;
uniform vec3 uBrushPoint;
uniform vec3 uBrushSize;
uniform float uBrushHardness;
uniform float uBrushStrength;
uniform vec2 uCursorPosition;
varying vec3 vWorldPosition;

uniform mat4 uCamViewMatrix;
uniform mat4 uCamProjectionMatrix;
uniform sampler2D uPaintSourceTexture;
```

メインロジック（`ScenePainter.js:567-605`）：

```glsl
#ifdef USE_MAP
    // ブラシ影響の計算
    float brushInfluence = 0.;
    vec3 brushDelta = (vWorldPosition - uBrushPoint) / uBrushSize.x;

    vec4 brushScreen = uCamViewMatrix * vec4(vWorldPosition, 1.);
    brushScreen = uCamProjectionMatrix * brushScreen;
    brushScreen /= brushScreen.w;

    float dist = length(brushDelta);
    brushInfluence = max(0., 1. - pow(dist, .1 + (uBrushHardness * 15.)));
    brushInfluence *= uBrushStrength;

    // ペイント適用
    vec4 brushColor = uBrushColor;

    // (オプション) カスタムブラシテクスチャ
    // vec2 brushUV = (brushScreen.xy * .5) + .5;
    // brushColor = texture2D(uPaintSourceTexture, brushUV);

    gl_FragColor = mix(sampledDiffuseColor, brushColor, brushInfluence);
    return;
#endif
```

**アルゴリズム**:

1. **距離計算**:
   ```glsl
   vec3 brushDelta = (vWorldPosition - uBrushPoint) / uBrushSize.x;
   float dist = length(brushDelta);
   ```
   - `vWorldPosition`: 現在のピクセル（テクセル）のワールド座標
   - `uBrushPoint`: ブラシ中心のワールド座標
   - `uBrushSize.x`: ブラシのサイズ

2. **影響度計算**:
   ```glsl
   brushInfluence = max(0., 1. - pow(dist, .1 + (uBrushHardness * 15.)));
   brushInfluence *= uBrushStrength;
   ```
   - `pow(dist, exponent)`: 距離に応じた減衰
   - `exponent = 0.1 + (uBrushHardness * 15.)`: 硬さによる減衰曲線の調整
     - `uBrushHardness = 0`: exponent = 0.1（ソフト）
     - `uBrushHardness = 1`: exponent = 15.1（ハード）
   - `uBrushStrength`: 全体の強さスケール

3. **ブレンディング**:
   ```glsl
   gl_FragColor = mix(sampledDiffuseColor, brushColor, brushInfluence);
   ```
   - `sampledDiffuseColor`: 現在のテクセルの色
   - `brushColor`: ブラシの色
   - `brushInfluence`: ブレンド率（0〜1）

### ブラシ影響の可視化

影響度の関数をグラフ化すると：

```
brushInfluence
    1.0 |     ___
        |    /   \         ← hardness = 0 (soft)
    0.8 |   /     \
        |  /       \
    0.6 | /         \
        |/           \
    0.4 |             \
        |              \
    0.2 |               \
        |________________\_____
    0.0                          dist
        0   0.5   1.0   1.5   2.0

    1.0 |  ___
        | |   |            ← hardness = 1 (hard)
    0.8 | |   |
        | |   |
    0.6 | |   |
        | |   |
    0.4 |  \  |
        |   \ |
    0.2 |    \|
        |_____\____________
    0.0                          dist
        0   0.5   1.0   1.5   2.0
```

## メインメッシュのシェーダ（プレビュー）

`ScenePainter.js:299-333`の`paintMesh.material.onBeforeCompile`：

このシェーダは実際のペイントは行わず、カーソル位置にブラシのゴーストを表示します。

```glsl
// ブラシ影響の計算（同じロジック）
float brushInfluence = 0.;
vec3 brushDelta = (vWorldPosition - uBrushPoint) / uBrushSize.x;
// ... 省略 ...

// ゴースト表示（色反転）
brushInfluence = max(0., brushInfluence - smoothstep(.1, 0., brushInfluence));
gl_FragColor = mix(gl_FragColor, vec4(1.) - gl_FragColor, brushInfluence);
```

**効果**: ブラシ位置で色が反転し、カーソルがどこにあるかがわかります。

## インタラクション管理

### マウスイベント

`ScenePainter.js:337-352`：

```javascript
let drawing = false;
let buttons = 0;

document.addEventListener('pointerdown', (e) => {
    if (e.target !== renderer.domElement) return;
    buttons = e.buttons;

    if (buttons == 1) {
        // レイキャストしてメッシュにヒットした場合、OrbitControlsを無効化
        (controls.enabled = !(cursorNode.raycast(paintMesh).length > 0));

        if (!controls.enabled)
            drawing = true;
    }
});

document.addEventListener('pointerup', (e) => {
    controls.enabled = true;
    drawing = false;
    buttons = e.buttons;
});
```

**ロジック**:
- マウス左ボタン（`buttons == 1`）でメッシュをヒットした場合
  - OrbitControlsを無効化
  - `drawing = true`に設定
- マウスボタンを離したら
  - OrbitControlsを再有効化
  - `drawing = false`に設定

これにより、メッシュ上でドラッグするとペイント、空中でドラッグするとカメラ操作になります。

## リプレイシステム

### 概念

ペイントストロークを記録・再生する仕組みです。各ストロークの状態を保存し、ページリロード後に復元できます。

### 状態の保存

`ScenePainter.js:386-405`：

```javascript
let getState = () => {
    return {
        uBrushPoint: uBrushPoint.value.clone(),
        uBrushNormal: uBrushNormal.value.clone(),
        uBrushSize: brushUniforms.uBrushSize.value.clone(),
        uBrushColor: brushUniforms.uBrushColor.value.clone(),
        uBrushHardness: brushUniforms.uBrushHardness.value,
        uBrushStrength: brushUniforms.uBrushStrength.value,
        _repeat: 1,  // 連続する同じ状態のカウンター
    }
}

let setState = (st) => {
    uBrushPoint.value.copy(st.uBrushPoint)
    uBrushNormal.value.copy(st.uBrushNormal)
    brushUniforms.uBrushSize.value.copy(st.uBrushSize)
    brushUniforms.uBrushColor.value.copy(st.uBrushColor)
    brushUniforms.uBrushHardness.value = st.uBrushHardness
    brushUniforms.uBrushStrength.value = st.uBrushStrength
}
```

### 記録ロジック

`ScenePainter.js:440-466`の`updateReplay`：

```javascript
let updateReplay = () => {
    if (replaying) {
        // リプレイモード: 記録された状態を復元
        if (replayCursor >= replay.length) {
            replaying = false;
            lastState = undefined;
        } else {
            let state = replay[replayCursor];
            if (!repeatCountdown)
                repeatCountdown = state._repeat;
            else {
                repeatCountdown--;
                if (!repeatCountdown)
                    replayCursor++;
            }
            setState(state);
        }
    } else {
        // 記録モード: 状態を保存
        let state = getState();
        if (lastState) {
            if (statesEqual(state, lastState))
                lastState._repeat++;  // 同じ状態なら繰り返しカウントを増やす
            else
                replay.push(lastState)  // 新しい状態なら配列に追加
        }
        lastState = state;
    }
}
```

### 保存と読み込み

`ScenePainter.js:423-439`：

```javascript
gui.add({
    save: () => {
        localStorage.monkeyReplay = JSON.stringify(replay);
        console.log("Save size:", localStorage.monkeyReplay.length)
    }
}, "save")

gui.add({
    load
}, "load")

gui.add({
    reset: () => {
        replay = []
        location.reload();
    }
}, "reset")
```

**最適化**: 連続する同じ状態を`_repeat`カウンターで圧縮することで、保存サイズを削減しています。

## まとめ

ペイントアルゴリズムの核心：

1. **UV→3D変換**: UV座標を3D空間として扱う
2. **ワールド空間計算**: ブラシの影響をワールド座標で計算
3. **オフスクリーンレンダリング**: レンダーターゲットに結果を書き込み
4. **ピンポン**: フィードバックループで前フレームの結果を使用
5. **Dilation**: 境界のシームを削減（次章で詳説）

次の章では、Dilationシステムについて詳しく解説します。

→ [04. Dilationシステム](./04_dilation.md)
