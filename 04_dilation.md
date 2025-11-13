# 04. Dilationシステム

## Dilationとは

Dilationは、UVアイランドの境界を"膨張"させて、テクスチャフィルタリング時のシームを削減する技術です。

### 問題：テクスチャシーム

UVマッピングされたモデルでは、以下の理由でシームが発生します：

1. **UVアイランドの境界**
   - UV空間では連続しているが、3D空間では離れた頂点
   - テクスチャの境界ピクセルが黒（または背景色）になる

2. **テクスチャフィルタリング**
   - Bilinear/Trilinear補間は周囲のピクセルをサンプリング
   - UVアイランドの境界では、アイランド外（背景）の色が混ざる
   - 結果として境界に暗い線が見える

### 解決策：Dilation

UVアイランドの外側に数ピクセルの「パディング」を作成し、アイランド内の色で埋めます。これにより、フィルタリング時にサンプリングされても正しい色が得られます。

```
Before Dilation:
┌─────────────┐
│             │
│  ┌───┐      │   ← UVアイランド（白）
│  │   │      │
│  └───┘      │
│             │   ← 背景（黒）
└─────────────┘

After Dilation:
┌─────────────┐
│             │
│ ┌─────┐     │   ← UVアイランド + パディング（白）
│ │     │     │
│ └─────┘     │
│             │
└─────────────┘
```

## システム構成

Dilationシステムは以下のコンポーネントで構成されます：

1. **UVMask**: UVアイランドの領域を示すバイナリマスク
2. **Dilator**: Dilation処理を実行
3. **Dilationシェーダ**: 最近傍ピクセルを検索して境界を埋める

## UVMask（UVマスク生成）

### 目的

UVアイランドが占める領域を白（1.0）、それ以外を黒（0.0）で示すマスクテクスチャを生成します。

### 実装

`ScenePainter.js:771-810`の`UVMask`クラス：

```javascript
function UVMask(transformer, material, uvMesh) {
    let uvMaskShader = material.clone();
    uvMaskShader.side = THREE.DoubleSide; // ★重要：両面レンダリング

    uvMaskShader.onBeforeCompile = (shader, renderer) => {
        // 頂点シェーダ
        shader.vertexShader = `
            varying vec3 vWorldPosition;
            uniform mat4 uMatrixWorld;
        ` + shader.vertexShader;

        patch(shader, 'vertexShader', 'begin_vertex', (ck, ckinc) => ckinc + `
            #ifdef USE_MAP
                vWorldPosition = (uMatrixWorld * vec4(transformed, 1.)).xyz;
                transformed = vec3(vMapUv, 0.);  // UV → 3D変換
            #endif
        `)

        // フラグメントシェーダ（白で塗りつぶす）
        shader.fragmentShader = shader.fragmentShader.replace('}', `
            gl_FragColor.rgb = vec3(1.);
        }`)
    }

    // レンダーターゲットの作成
    this.uvMaskTarget = transformer.feedbackTexture.makeTarget();

    // UVメッシュをマスクシェーダでレンダリング
    let svMat = uvMesh.material;
    uvMesh.material = uvMaskShader;

    renderer.setRenderTarget(this.uvMaskTarget);
    transformer.feedbackTexture.renderOperation(this.uvMaskTarget, (renderer, scene, camera) => {
        renderer.render(transformer.uvScene, camera);
    })

    uvMesh.material = svMat; // 元のマテリアルに戻す
}
```

### 重要なポイント

1. **`side: THREE.DoubleSide`**

   UVメッシュは平面に展開されるため、裏面も描画する必要があります。これを忘れると、一部のトライアングルが描画されません。

2. **UV → 3D変換**

   ペイント処理と同じロジックで、UV座標を3D座標として扱います。

3. **白で塗りつぶし**

   ```glsl
   gl_FragColor.rgb = vec3(1.);
   ```

   UVアイランドが占める全ピクセルを白（1.0）に設定します。

### 結果

レンダーターゲット内：
- **白（1.0）**: UVアイランドが占めるピクセル
- **黒（0.0）**: 背景（アイランド外）

## Dilator（Dilation処理）

### 構造

`ScenePainter.js:696-769`の`Dilator`クラス：

```javascript
function Dilator(texTransformer, uvMesh, previewPlane, paintMesh) {
    let sourceTexture = uvMesh.material.map;

    // Dilator用のFeedbackTexture
    this.feedbackTexture = new FeedbackTexture(sourceTexture, renderer);

    // UVMaskの生成
    let uvMask = new UVMask(texTransformer, uvMesh.material, uvMesh);

    // Dilationシェーダのセットアップ
    let dilationMapShader = uvMesh.material.clone();
    let uPaintTextureSize = {
        value: new THREE.Vector2(
            sourceTexture.source.data.width,
            sourceTexture.source.data.height
        )
    }
    let uPaintTexture = {
        value: paintMesh.material.map
    }

    dilationMapShader.onBeforeCompile = (shader, renderer) => {
        // ... シェーダ設定（後述）
    }

    this.apply = (sourceFBT) => {
        // ... 適用処理（後述）
    }
}
```

### applyメソッド

`ScenePainter.js:753-768`：

```javascript
this.apply = (sourceFBT) => {
    // Dilationシェーダを使用
    this.feedbackTexture.mesh.material = dilationMapShader

    // UVマスクを入力
    dilationMapShader.map = uvMask.uvMaskTarget.texture;

    // ペイント結果を入力
    uPaintTexture.value = sourceFBT.renderTarget.texture;

    // Dilationをレンダリング
    this.feedbackTexture.renderOperation(
        this.feedbackTexture.offRenderTarget,
        (renderer, scene, camera) => {
            renderer.render(scene, camera);
        }
    );

    this.feedbackTexture.swap();

    // 結果をメインメッシュとプレビューに適用
    paintMesh.material.map = previewPlane.material.map
        = this.feedbackTexture.renderTarget.texture;
}
```

### 処理フロー

```
入力:
  - UVマスク（白=アイランド内、黒=アイランド外）
  - ペイントテクスチャ（ペイント処理後）

Dilationシェーダ:
  各ピクセルについて:
    if (マスク == 黒) {  // アイランド外
      16x16の範囲で最近傍の白ピクセルを検索
      その位置のペイント色をコピー
    } else {  // アイランド内
      元のペイント色をそのまま使用
    }

出力:
  - Dilationされたテクスチャ
```

## Dilationシェーダ

### シェーダコード

`ScenePainter.js:712-752`：

```glsl
uniform sampler2D uPaintTexture;
uniform vec2 uPaintTextureSize;

// ... 他のチャンク ...

#ifdef USE_MAP
    vec4 maskColor = texture2D(map, vMapUv); // mapはUVマスク

    if (maskColor.r < .99) {
        // アイランド外
        gl_FragColor.rgba = vec4(0.);

        const float rad = 16.;  // 検索半径（ピクセル）
        float closestDistance = sqrt(rad * rad);
        vec4 closestColor = vec4(0.);

        // 16x16の範囲を探索
        for (float y = -rad; y < rad; y++) {
            for (float x = -rad; x < rad; x++) {
                if ((abs(x) < .5) && (abs(y) < .5)) continue;  // 中心をスキップ

                vec2 txv = vec2(x, y) / uPaintTextureSize;  // ピクセルオフセット
                vec4 clr = texture2D(map, vMapUv + txv);    // マスクをサンプリング

                if (clr.r > .9) {  // アイランド内のピクセルを発見
                    float distance = length(vec2(x, y));

                    if (distance < closestDistance) {
                        closestDistance = distance;
                        closestColor = texture2D(uPaintTexture, vMapUv + txv);
                    }
                }
            }
        }

        gl_FragColor = closestColor;

    } else {
        // アイランド内 - 元のペイント色をそのまま使用
        gl_FragColor = texture2D(uPaintTexture, vMapUv);
    }
#endif
```

### アルゴリズムの詳細

1. **マスクチェック**
   ```glsl
   vec4 maskColor = texture2D(map, vMapUv);
   if (maskColor.r < .99) {
       // アイランド外の処理
   }
   ```

   現在のピクセルがUVアイランド外（黒）かどうかをチェック。

2. **最近傍探索**
   ```glsl
   const float rad = 16.;
   for (float y = -rad; y < rad; y++) {
       for (float x = -rad; x < rad; x++) {
           // ...
       }
   }
   ```

   16ピクセル四方の範囲を探索（合計32x32 = 1024サンプル）。

3. **距離計算**
   ```glsl
   float distance = length(vec2(x, y));
   if (distance < closestDistance) {
       closestDistance = distance;
       closestColor = texture2D(uPaintTexture, vMapUv + txv);
   }
   ```

   最も近いアイランド内ピクセルを見つけ、その色を取得。

4. **結果出力**
   ```glsl
   gl_FragColor = closestColor;
   ```

   最近傍ピクセルの色を出力。

### パフォーマンス考察

- **計算量**: 各ピクセルで最大1024回のテクスチャサンプリング
- **最適化**: アイランド外のピクセルのみで実行（大部分はスキップ）
- **半径**: 16ピクセルは経験的な値（大きすぎると遅い、小さすぎると不十分）

### より高度な実装（オプション）

現在の実装は総当たり探索ですが、以下の最適化が可能です：

1. **ジャンプフラッディングアルゴリズム**
   - 複数パスで段階的に距離を計算
   - O(log n)の計算量に削減

2. **ミップマップベース**
   - 異なる解像度で階層的に探索
   - より広い範囲を効率的にカバー

## 効果の比較

### Dilationなし

```
┌─────────────┐
│             │
│  ┌───┐      │
│  │ ■ │      │  ← ペイントされた領域
│  └───┘      │
│             │  ← 背景（黒）
└─────────────┘

フィルタリング時:
境界で黒がブレンドされ、暗い線が見える
```

### Dilationあり

```
┌─────────────┐
│             │
│ ┌─────┐     │
│ │  ■  │     │  ← ペイント + パディング
│ └─────┘     │
│             │
└─────────────┘

フィルタリング時:
境界でもペイント色がサンプリングされ、シームレス
```

## 実装時の注意点

### 1. マスク精度

```javascript
if (maskColor.r < .99) {  // 0.99を閾値に使用
```

完全な1.0ではなく0.99を閾値にすることで、浮動小数点の誤差を吸収します。

### 2. 両面レンダリング

```javascript
uvMaskShader.side = THREE.DoubleSide;
```

UVメッシュは平面なので、必ず両面レンダリングを有効にします。

### 3. テクスチャサイズの取得

```javascript
sourceTexture.source.data.width
sourceTexture.source.data.height
```

**r123での互換性**:
```javascript
// r160
sourceTexture.source.data.width

// r123
sourceTexture.image.width
```

### 4. レンダーターゲットの順序

Dilationはペイント処理の**後**に適用する必要があります：

```javascript
// 1. ペイント処理
texTransformer.renderUVMeshToTarget(fbt.offRenderTarget);

// 2. Dilation処理
dilator.apply(fbt);
```

## デバッグ方法

### UVマスクの確認

```javascript
previewPlane.material.map = uvMask.uvMaskTarget.texture;
```

プレビュープレーンにUVマスクを表示して、アイランドが正しく検出されているか確認できます。

### Dilation前後の比較

```javascript
// Dilation前
previewPlane.material.map = sourceFBT.renderTarget.texture;

// Dilation後
previewPlane.material.map = dilator.feedbackTexture.renderTarget.texture;
```

## まとめ

Dilationシステムの要点：

1. **UVMask**: UVアイランドの領域をバイナリマスクとして生成
2. **Dilator**: マスク外のピクセルを最近傍アイランド内ピクセルの色で埋める
3. **半径**: 16ピクセルのパディングでほとんどのシームを解消
4. **パフォーマンス**: アイランド外のみで実行、GPU並列処理で高速
5. **効果**: テクスチャフィルタリング時のシームを削減

次の章では、シェーダコードをさらに詳しく解析します。

→ [05. シェーダコード解説](./05_shader_details.md)
