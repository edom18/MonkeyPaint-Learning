# 05. シェーダコード解説

この章では、MonkeyPaintで使用される各シェーダのコードを詳細に解説します。

## シェーダの種類

MonkeyPaintでは以下の4種類のシェーダが使用されます：

1. **UVペイントシェーダ**: UV空間でペイントを適用
2. **メインメッシュシェーダ**: ブラシカーソルのプレビュー
3. **UVマスクシェーダ**: UVアイランドのマスク生成
4. **Dilationシェーダ**: シーム削減のための境界拡張

## 1. UVペイントシェーダ

### 概要

UV空間でペイントを適用するシェーダです。最も重要なシェーダで、実際のペイント処理を行います。

### 頂点シェーダ

#### ユニフォーム変数とVarying変数の宣言

`ScenePainter.js:546-549`：

```glsl
varying vec3 vWorldPosition;
uniform mat4 uMatrixWorld;
```

- `vWorldPosition`: フラグメントシェーダに渡すワールド座標
- `uMatrixWorld`: モデルのワールド変換行列

#### begin_vertexチャンクの置き換え

`ScenePainter.js:551-560`：

```glsl
#include <begin_vertex>
#ifdef USE_MAP
    vWorldPosition = (uMatrixWorld * vec4(transformed, 1.)).xyz;
    transformed = vec3(vMapUv, 0.);
#endif
```

**処理の流れ**:

1. `#include <begin_vertex>`
   - Three.jsの標準処理を実行
   - `transformed`に元の3D頂点座標が設定される

2. `vWorldPosition = (uMatrixWorld * vec4(transformed, 1.)).xyz;`
   - 元の3D座標をワールド空間に変換
   - Varying変数として保存（フラグメントシェーダで使用）

3. `transformed = vec3(vMapUv, 0.);`
   - `transformed`を上書き
   - UV座標（u, v）を3D座標（x, y, z=0）に変換
   - 以降の処理でこの座標が使用される

**結果**:
- ラスタライザはUV空間でトライアングルを描画
- 各フラグメントは元のワールド座標を`vWorldPosition`で取得可能

#### 法線変数の追加（互換性対応）

`ScenePainter.js:533-543`：

```glsl
if (shader.vertexShader.indexOf('normal_pars_vertex') < 0) {
    shader.vertexShader = shader.vertexShader.replace(
        `#include <color_pars_vertex>`,
        `
        #include <color_pars_vertex>
        varying vec3 vNormal;
        `
    )
    shader.vertexShader = shader.vertexShader.replace(
        `#include <batching_vertex>`,
        `
        #include <batching_vertex>
        #include <beginnormal_vertex>
        #include <defaultnormal_vertex>
        vNormal = normalize(transformedNormal);
        `
    )
}
```

マテリアルによっては法線が定義されていないため、手動で追加します。

### フラグメントシェーダ

#### ユニフォーム変数の宣言

`ScenePainter.js:282-296`：

```glsl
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

#### ブラシ影響の計算

`ScenePainter.js:269-281`：

```glsl
float brushInfluence = 0.;
vec3 brushDelta = (vWorldPosition - uBrushPoint) / uBrushSize.x;

vec4 brushScreen = uCamViewMatrix * vec4(vWorldPosition, 1.);
brushScreen = uCamProjectionMatrix * brushScreen;
brushScreen /= brushScreen.w;

float dist = length(brushDelta);
brushInfluence = max(0., 1. - pow(dist, .1 + (uBrushHardness * 15.)));
brushInfluence *= uBrushStrength;
```

**ステップ1: ワールド空間での距離計算**

```glsl
vec3 brushDelta = (vWorldPosition - uBrushPoint) / uBrushSize.x;
float dist = length(brushDelta);
```

- `vWorldPosition`: 現在のピクセルのワールド座標
- `uBrushPoint`: ブラシ中心のワールド座標
- `uBrushSize.x`: ブラシのサイズ（正規化用）
- `dist`: 正規化された距離

**ステップ2: スクリーン空間への投影**

```glsl
vec4 brushScreen = uCamViewMatrix * vec4(vWorldPosition, 1.);
brushScreen = uCamProjectionMatrix * brushScreen;
brushScreen /= brushScreen.w;
```

カスタムブラシテクスチャ用にスクリーン座標を計算（現在の実装では未使用）。

**ステップ3: 影響度の計算**

```glsl
brushInfluence = max(0., 1. - pow(dist, .1 + (uBrushHardness * 15.)));
brushInfluence *= uBrushStrength;
```

減衰曲線の計算：

| uBrushHardness | 指数 | 特性 |
|----------------|------|------|
| 0.0 | 0.1 | 非常にソフト、広い減衰 |
| 0.5 | 7.6 | 中間 |
| 1.0 | 15.1 | ハード、急激な減衰 |

#### ペイントの適用

`ScenePainter.js:567-592`：

```glsl
#ifdef USE_MAP
    // ... ブラシ影響の計算 ...

    vec4 brushColor = uBrushColor;

    // カスタムブラシテクスチャ（オプション）
    ${uPaintSourceTexture ? `
        vec2 brushUV = (brushScreen.xy * .5) + .5;
        brushColor = texture2D(uPaintSourceTexture, brushUV);
    ` : ``}

    gl_FragColor = mix(sampledDiffuseColor, brushColor, brushInfluence);
    return;
#endif
```

**処理**:

1. `sampledDiffuseColor`: 元のテクセル色（Three.jsが自動的に設定）
2. `brushColor`: ブラシの色（またはカスタムテクスチャから取得）
3. `mix()`: `brushInfluence`に応じてブレンド

**カスタムブラシテクスチャ**:

`uPaintSourceTexture`が提供されている場合、スクリーン空間UV座標でサンプリング：

```glsl
vec2 brushUV = (brushScreen.xy * .5) + .5;  // -1~1 を 0~1 に変換
brushColor = texture2D(uPaintSourceTexture, brushUV);
```

これにより、スタンプブラシやテクスチャブラシが実装可能です。

#### バックフェースカリング（コメントアウト）

`ScenePainter.js:593-600`：

```glsl
/*
// BACK FACE CULLING...
vec3 camVert = vWorldPosition - uCamViewMatrix[3].xyz;
vec3 viewNormal = mat3(uCamViewMatrix) * vNormal;
if (dot(normalize(viewNormal), camVert) < 0.)
    gl_FragColor = sampledDiffuseColor;
// BACK FACE CULLING...
*/
```

裏面のペイントを防ぐコード（現在は無効化）。有効にすると、カメラから見えない面はペイントされません。

## 2. メインメッシュシェーダ（プレビュー）

### 概要

実際に画面に表示されるメッシュのシェーダです。ペイント処理は行わず、ブラシカーソルのゴーストを表示します。

### 頂点シェーダ

`ScenePainter.js:300-311`：

```glsl
uniform mat4 uMatrixWorld;
varying vec3 vWorldPosition;

// ... 元のシェーダ ...

// fog_vertexチャンクの後に追加
vWorldPosition = (uMatrixWorld * vec4(transformed, 1.0)).xyz;
```

UVペイントシェーダとは異なり、`transformed`は上書きしません（通常の3D描画）。

### フラグメントシェーダ

`ScenePainter.js:312-331`：

```glsl
// ... ブラシ変数の宣言（UVペイントシェーダと同じ）...

// ... ブラシ影響の計算（UVペイントシェーダと同じ）...

#ifdef USE_MAP
    //gl_FragColor = vec4(.0, fract(vMapUv * 10.) * .2, 1.);
#endif

// ブラシ影響の計算
float brushInfluence = 0.;
vec3 brushDelta = (vWorldPosition - uBrushPoint) / uBrushSize.x;
// ... 省略 ...

// ゴースト表示（色反転）
brushInfluence = max(0., brushInfluence - smoothstep(.1, 0., brushInfluence));
gl_FragColor = mix(gl_FragColor, vec4(1.) - gl_FragColor, brushInfluence);
```

**ゴースト表示**:

```glsl
brushInfluence = max(0., brushInfluence - smoothstep(.1, 0., brushInfluence));
gl_FragColor = mix(gl_FragColor, vec4(1.) - gl_FragColor, brushInfluence);
```

- `smoothstep(.1, 0., brushInfluence)`: 影響度が低い部分を削除
- `vec4(1.) - gl_FragColor`: 色反転
- 結果: ブラシ位置で色が反転し、視覚的フィードバックを提供

## 3. UVマスクシェーダ

### 概要

UVアイランドの領域を白で塗りつぶし、マスクを生成します。

### 頂点シェーダ

`ScenePainter.js:780-790`：

```glsl
varying vec3 vWorldPosition;
uniform mat4 uMatrixWorld;

// ... 元のシェーダ ...

patch(shader, 'vertexShader', 'begin_vertex', (ck, ckinc) => ckinc + `
    #ifdef USE_MAP
        vWorldPosition = (uMatrixWorld * vec4(transformed, 1.)).xyz;
        transformed = vec3(vMapUv, 0.);
    #endif
`)
```

UVペイントシェーダと同じロジックです。

### フラグメントシェーダ

`ScenePainter.js:791-793`：

```glsl
shader.fragmentShader = shader.fragmentShader.replace('}', `
    gl_FragColor.rgb = vec3(1.);
}`)
```

**最もシンプルなシェーダ**: 全ピクセルを白（1.0）で塗りつぶします。

**重要**: マテリアルの`side`を`THREE.DoubleSide`に設定することで、裏面も描画されます。

## 4. Dilationシェーダ

### 概要

UVアイランド外のピクセルを、最近傍のアイランド内ピクセルの色で埋めます。

### ユニフォーム変数

`ScenePainter.js:713-716`：

```glsl
uniform sampler2D uPaintTexture;
uniform vec2 uPaintTextureSize;
```

- `uPaintTexture`: ペイント後のテクスチャ
- `uPaintTextureSize`: テクスチャサイズ（ピクセル単位）

### フラグメントシェーダ

#### マスクチェック

`ScenePainter.js:721-723`：

```glsl
vec4 maskColor = texture2D(map, vMapUv); // mapはUVマスク

if (maskColor.r < .99) {
    // アイランド外の処理
```

`map`テクスチャ（UVマスク）をサンプリングし、閾値0.99でアイランド外かどうかを判定。

#### 最近傍探索

`ScenePainter.js:724-743`：

```glsl
gl_FragColor.rgba = vec4(0.);

const float rad = 16.;  // 検索半径
float closestDistance = sqrt(rad * rad);
vec4 closestColor = vec4(0.);

for (float y = -rad; y < rad; y++) {
    for (float x = -rad; x < rad; x++) {
        if ((abs(x) < .5) && (abs(y) < .5)) continue;  // 中心をスキップ

        vec2 txv = vec2(x, y) / uPaintTextureSize;  // ピクセルオフセット
        vec4 clr = texture2D(map, vMapUv + txv);    // マスクをサンプリング

        if (clr.r > .9) {  // アイランド内のピクセル
            float distance = length(vec2(x, y));

            if (distance < closestDistance) {
                closestDistance = distance;
                closestColor = texture2D(uPaintTexture, vMapUv + txv);
            }
        }
    }
}

gl_FragColor = closestColor;
```

**アルゴリズム**:

1. **初期化**
   - `closestDistance = sqrt(16 * 16) ≈ 22.6`
   - `closestColor = vec4(0.)`

2. **32x32範囲の探索**
   - `for (float y = -rad; y < rad; y++)`: -16 〜 15（32回）
   - `for (float x = -rad; x < rad; x++)`: -16 〜 15（32回）
   - 合計: 1024回のループ

3. **中心スキップ**
   ```glsl
   if ((abs(x) < .5) && (abs(y) < .5)) continue;
   ```
   現在のピクセル自身はスキップ。

4. **ピクセルオフセット計算**
   ```glsl
   vec2 txv = vec2(x, y) / uPaintTextureSize;
   ```
   ピクセル単位のオフセットをUV座標系に変換。

5. **マスクチェック**
   ```glsl
   vec4 clr = texture2D(map, vMapUv + txv);
   if (clr.r > .9) {  // アイランド内
   ```
   オフセット位置がアイランド内かチェック。

6. **距離比較**
   ```glsl
   float distance = length(vec2(x, y));
   if (distance < closestDistance) {
       closestDistance = distance;
       closestColor = texture2D(uPaintTexture, vMapUv + txv);
   }
   ```
   より近いピクセルが見つかったら更新。

7. **結果出力**
   ```glsl
   gl_FragColor = closestColor;
   ```
   最も近いアイランド内ピクセルの色を出力。

#### アイランド内の処理

`ScenePainter.js:744-745`：

```glsl
} else {
    gl_FragColor = texture2D(uPaintTexture, vMapUv);
```

アイランド内のピクセルは、元のペイント色をそのまま使用。

### パフォーマンス最適化の可能性

#### 現在の実装

- **計算量**: O(n²) - 1024サンプル/ピクセル
- **実行対象**: アイランド外のピクセルのみ

#### 最適化案1: 早期終了

```glsl
if (closestDistance < 1.0) break;  // 十分近い場合は終了
```

#### 最適化案2: スパイラル探索

中心から外側に向かって探索し、見つかったら終了：

```glsl
for (float r = 1.; r < rad; r++) {
    // 半径rの円周上を探索
    // 見つかったらbreak
}
```

#### 最適化案3: ジャンプフラッディング

マルチパスで段階的に距離を計算：

```
パス1: ステップ16
パス2: ステップ8
パス3: ステップ4
パス4: ステップ2
パス5: ステップ1
```

O(log n)に削減可能。

## シェーダデバッグ技法

### 1. UV座標の可視化

```glsl
gl_FragColor = vec4(fract(vMapUv * 10.), 0., 1.);
```

UV座標をチェッカーパターンで表示。

### 2. ワールド座標の可視化

```glsl
gl_FragColor = vec4(fract(vWorldPosition), 1.);
```

### 3. ブラシ影響度の可視化

```glsl
gl_FragColor = vec4(vec3(brushInfluence), 1.);
```

グレースケールで影響度を表示。

### 4. 距離フィールドの可視化

```glsl
float dist = length(brushDelta);
gl_FragColor = vec4(vec3(1. - dist), 1.);
```

## まとめ

各シェーダの役割：

| シェーダ | 目的 | 主要処理 |
|---------|------|---------|
| UVペイント | ペイント適用 | UV→3D変換、ブラシ計算、ブレンド |
| メインメッシュ | カーソルプレビュー | ブラシゴースト表示 |
| UVマスク | マスク生成 | 白で塗りつぶし |
| Dilation | シーム削減 | 最近傍探索、境界拡張 |

重要なテクニック：

1. **UV→3D変換**: `transformed = vec3(vMapUv, 0.);`
2. **ワールド座標の保存**: `vWorldPosition`
3. **ブラシ影響計算**: 距離ベースの減衰
4. **最近傍探索**: 総当たり探索

次の章では、Three.jsのバージョン間の互換性について解説します。

→ [06. Three.js バージョン互換性](./06_version_compatibility.md)
