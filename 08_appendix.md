# 08. 補足とリファレンス

## 使用されているThree.js API一覧

### コアクラス

| クラス | 用途 | ドキュメント |
|--------|------|-------------|
| `WebGLRenderer` | WebGLレンダリング | [docs](https://threejs.org/docs/#api/en/renderers/WebGLRenderer) |
| `Scene` | 3Dシーングラフ | [docs](https://threejs.org/docs/#api/en/scenes/Scene) |
| `PerspectiveCamera` | 透視投影カメラ | [docs](https://threejs.org/docs/#api/en/cameras/PerspectiveCamera) |
| `OrthographicCamera` | 正投影カメラ | [docs](https://threejs.org/docs/#api/en/cameras/OrthographicCamera) |
| `WebGLRenderTarget` | オフスクリーンレンダリング | [docs](https://threejs.org/docs/#api/en/renderers/WebGLRenderTarget) |

### ジオメトリ

| クラス | 用途 |
|--------|------|
| `BufferGeometry` | 頂点データの格納 |
| `BufferAttribute` | 頂点属性（position, uv, normal） |
| `PlaneGeometry` | 平面メッシュ |

### マテリアル

| クラス | 用途 |
|--------|------|
| `MeshStandardMaterial` | PBRマテリアル |
| `MeshBasicMaterial` | ライティングなしマテリアル |

### テクスチャ

| クラス | 用途 |
|--------|------|
| `Texture` | 基本テクスチャ |
| `CanvasTexture` | Canvasベースのテクスチャ |

### ローダー

| クラス | 用途 |
|--------|------|
| `GLTFLoader` | GLB/GLTFファイルの読み込み |
| `TextureLoader` | 画像ファイルの読み込み |
| `RGBELoader` | HDRi環境マップの読み込み |

### エクスポーター

| クラス | 用途 |
|--------|------|
| `GLTFExporter` | GLB形式でのエクスポート |

### ユーティリティ

| クラス | 用途 |
|--------|------|
| `Raycaster` | レイキャスティング |
| `Vector2` | 2Dベクトル |
| `Vector3` | 3Dベクトル |
| `Vector4` | 4Dベクトル |
| `Color` | カラー操作 |
| `Box3` | バウンディングボックス |

### コントロール

| クラス | 用途 |
|--------|------|
| `OrbitControls` | カメラ操作（8th Wallでは不使用） |

## シェーダ用語集

### GLSL基本型

| 型 | 説明 | 例 |
|----|------|-----|
| `float` | 浮動小数点数 | `float x = 1.0;` |
| `vec2` | 2D浮動小数点ベクトル | `vec2 uv = vec2(0.5, 0.5);` |
| `vec3` | 3D浮動小数点ベクトル | `vec3 pos = vec3(0.0, 1.0, 0.0);` |
| `vec4` | 4D浮動小数点ベクトル | `vec4 color = vec4(1.0, 0.0, 0.0, 1.0);` |
| `mat3` | 3x3行列 | `mat3 rotation;` |
| `mat4` | 4x4行列 | `mat4 transform;` |
| `sampler2D` | 2Dテクスチャサンプラー | `sampler2D map;` |

### シェーダ修飾子

| 修飾子 | 説明 | スコープ |
|--------|------|----------|
| `uniform` | CPU→GPU（全頂点/ピクセル共通） | 全体 |
| `attribute` | CPU→GPU（頂点ごと） | 頂点シェーダのみ |
| `varying` | 頂点シェーダ→フラグメントシェーダ | 両方 |
| `const` | コンパイル時定数 | 全体 |

### Three.js組み込み変数

#### 頂点シェーダ

| 変数 | 型 | 説明 |
|------|-----|------|
| `position` | `vec3` | 頂点座標（attribute） |
| `normal` | `vec3` | 法線（attribute） |
| `uv` / `vUv` | `vec2` | UV座標 |
| `vMapUv` | `vec2` | マップUV座標（r140+） |
| `modelMatrix` | `mat4` | モデル変換行列 |
| `viewMatrix` | `mat4` | ビュー変換行列 |
| `projectionMatrix` | `mat4` | プロジェクション行列 |
| `modelViewMatrix` | `mat4` | モデル×ビュー行列 |
| `transformed` | `vec3` | 変換後の頂点座標（変更可能） |

#### フラグメントシェーダ

| 変数 | 型 | 説明 |
|------|-----|------|
| `gl_FragColor` | `vec4` | 出力カラー |
| `sampledDiffuseColor` | `vec4` | サンプリングされたディフューズ色 |

### GLSL組み込み関数

#### 数学関数

| 関数 | 説明 |
|------|------|
| `abs(x)` | 絶対値 |
| `min(a, b)` | 最小値 |
| `max(a, b)` | 最大値 |
| `clamp(x, min, max)` | 範囲制限 |
| `pow(x, y)` | べき乗 |
| `sqrt(x)` | 平方根 |
| `length(v)` | ベクトルの長さ |
| `normalize(v)` | 正規化 |
| `dot(a, b)` | 内積 |
| `cross(a, b)` | 外積 |

#### 補間関数

| 関数 | 説明 |
|------|------|
| `mix(a, b, t)` | 線形補間: `a * (1-t) + b * t` |
| `smoothstep(e0, e1, x)` | スムーズステップ補間 |
| `step(edge, x)` | ステップ関数 |

#### テクスチャサンプリング

| 関数 | 説明 |
|------|------|
| `texture2D(sampler, uv)` | 2Dテクスチャサンプリング |

## コード内の重要な定数

### ScenePainter.js

| 定数 | 値 | 説明 | 場所 |
|------|-----|------|------|
| `rad` | 16.0 | Dilation検索半径（ピクセル） | 726行目 |
| `fps` | 60 | シミュレーションFPS | 819行目 |
| `maxSubsteps` | 10 | 最大サブステップ数 | 816行目 |

### ブラシパラメータのデフォルト値

| パラメータ | デフォルト値 | 範囲 | 説明 |
|-----------|------------|------|------|
| `uBrushStrength` | 0.2 | 0〜1 | ブラシ強度 |
| `uBrushHardness` | 0.2 | 0〜1 | ブラシ硬度 |
| `uBrushSize` | 0.1 | 0.002〜0.2 | ブラシサイズ |
| `uBrushColor` | (1, 0, 0, 1) | - | ブラシカラー（赤） |

## パフォーマンスベンチマーク

### テクスチャ解像度とパフォーマンス

| 解像度 | メモリ使用量 | Dilation処理時間（概算） | 推奨環境 |
|--------|-------------|------------------------|----------|
| 512x512 | ~1MB | ~5ms | モバイル |
| 1024x1024 | ~4MB | ~20ms | デスクトップ/高性能モバイル |
| 2048x2048 | ~16MB | ~80ms | デスクトップのみ |
| 4096x4096 | ~64MB | ~320ms | ハイエンドデスクトップ |

**注**: Dilation処理時間は検索半径16ピクセルでの概算値です。

### Dilation検索半径とパフォーマンス

| 半径 | サンプル数 | 処理時間（相対） | シーム削減効果 |
|------|-----------|----------------|---------------|
| 4 | 64 | 1x | 低 |
| 8 | 256 | 4x | 中 |
| 16 | 1024 | 16x | 高 |
| 32 | 4096 | 64x | 非常に高 |

## よくある問題と解決策

### Q1: ペイントが適用されない

**チェックポイント**:
1. UVマップが存在するか？
2. テクスチャが存在するか？
3. シェーダコンパイルエラーがないか？
4. レイキャストがヒットしているか？

**デバッグコード**:
```javascript
// UV確認
console.log('Has UV:', !!mesh.geometry.attributes.uv);

// テクスチャ確認
console.log('Has texture:', !!mesh.material.map);

// レイキャスト確認
const hits = raycaster.intersectObject(mesh, true);
console.log('Raycast hits:', hits.length);
```

### Q2: シームが残る

**原因**: Dilation範囲が不足

**解決策**:
1. Dilation半径を増やす（16 → 32）
2. テクスチャ解像度を上げる
3. UVアイランドの配置を見直す

### Q3: パフォーマンスが悪い

**原因**: テクスチャ解像度またはDilation範囲が大きすぎる

**解決策**:
1. テクスチャ解像度を下げる（2048 → 1024）
2. Dilation半径を減らす（16 → 8）
3. フレームスキップを実装

### Q4: 色が正しくない

**原因**: 色空間設定の不一致

**解決策**:
```javascript
// r123
texture.encoding = THREE.sRGBEncoding;
renderer.outputEncoding = THREE.LinearEncoding;

// r160
texture.colorSpace = THREE.SRGBColorSpace;
renderer.outputColorSpace = 'srgb-linear';
```

## 拡張アイデア

### 1. カスタムブラシテクスチャ

現在コメントアウトされている機能を有効化：

```glsl
vec2 brushUV = (brushScreen.xy * .5) + .5;
brushColor = texture2D(uPaintSourceTexture, brushUV);
```

ブラシ画像を読み込んで`uPaintSourceTexture`に設定。

### 2. 複数テクスチャチャンネル

Roughness、Metalness、Normal mapもペイント可能に：

```javascript
const painterApp = new PaintApp({
    // ...
    paintChannels: {
        baseColor: true,
        roughness: true,
        metalness: true,
        normal: false  // より高度
    }
});
```

### 3. レイヤーシステム

複数のペイントレイヤーを実装：

```javascript
class PaintLayer {
    constructor(width, height) {
        this.renderTarget = new THREE.WebGLRenderTarget(width, height);
        this.opacity = 1.0;
        this.blendMode = 'normal';
    }
}

// レイヤーの合成
layers.forEach(layer => {
    // ブレンド処理
});
```

### 4. アンドゥ/リドゥ

レンダーターゲットのスナップショットを保存：

```javascript
class PaintHistory {
    constructor(maxHistory = 20) {
        this.history = [];
        this.cursor = -1;
        this.maxHistory = maxHistory;
    }

    push(renderTarget) {
        // スナップショットを保存
        const snapshot = renderTargetToCanvas(renderer, renderTarget);
        this.history.splice(this.cursor + 1);
        this.history.push(snapshot);
        if (this.history.length > this.maxHistory) {
            this.history.shift();
        }
        this.cursor = this.history.length - 1;
    }

    undo() { /* ... */ }
    redo() { /* ... */ }
}
```

### 5. 対称ペイント

X軸またはY軸で対称にペイント：

```javascript
if (symmetryMode === 'x') {
    // 元のブラシポイント
    paintAt(brushPoint);

    // 対称位置
    let mirroredPoint = brushPoint.clone();
    mirroredPoint.x *= -1;
    paintAt(mirroredPoint);
}
```

## 参考リンク

### Three.js公式

- [Three.js Documentation](https://threejs.org/docs/)
- [Three.js Examples](https://threejs.org/examples/)
- [Three.js GitHub](https://github.com/mrdoob/three.js/)

### WebGL/GLSL

- [WebGL Fundamentals](https://webglfundamentals.org/)
- [The Book of Shaders](https://thebookofshaders.com/)
- [Shadertoy](https://www.shadertoy.com/) - シェーダの学習とデモ

### 8th Wall

- [8th Wall Documentation](https://www.8thwall.com/docs/)
- [8th Wall Examples](https://www.8thwall.com/examples)

### テクスチャペイント技術

- [GPU Gems: Chapter 23. Painting and Rendering Textures](https://developer.nvidia.com/gpugems/gpugems/part-iv-image-processing/chapter-23-painting-and-rendering-textures)
- [Painting with Render Targets (Unity)](https://docs.unity3d.com/Manual/class-RenderTexture.html)

### Dilationアルゴリズム

- [Jump Flooding Algorithm](https://en.wikipedia.org/wiki/Jump_flooding_algorithm)
- [Signed Distance Fields](https://steamcdn-a.akamaihd.net/apps/valve/2007/SIGGRAPH2007_AlphaTestedMagnification.pdf)

## 開発ツール

### デバッグツール

#### Three.js Inspector（ブラウザ拡張）

Chrome/Firefoxでシーンのデバッグ：
- [Chrome版](https://chrome.google.com/webstore/detail/threejs-inspector/dnhjfclbfhcbcdfpjaeacomhbdfjbebi)

#### Spector.js

WebGLキャプチャとデバッグ：
- [Spector.js](https://spector.babylonjs.com/)

### パフォーマンス測定

```javascript
// FPS測定
const stats = new Stats();
document.body.appendChild(stats.dom);

renderer.setAnimationLoop(() => {
    stats.begin();
    // レンダリング処理
    stats.end();
});
```

### メモリ監視

```javascript
// Three.jsのメモリ情報
console.log('Renderer info:', renderer.info);
// {
//   memory: { geometries: 10, textures: 5 },
//   render: { frame: 1000, calls: 50, triangles: 10000 }
// }
```

## まとめ

このドキュメントシリーズでカバーした内容：

1. **概要**: MonkeyPaintの全体像とアーキテクチャ
2. **コア技術**: WebGLRenderTarget、シェーダインジェクション、ピンポンレンダリング
3. **ペイントアルゴリズム**: UV空間でのペイント処理の詳細
4. **Dilation**: シーム削減の仕組み
5. **シェーダ詳細**: 各シェーダのコード解説
6. **バージョン互換性**: Three.js r160とr123の差異
7. **移植ガイド**: 8th Wallへの具体的な移植手順
8. **補足**: API、用語集、トラブルシューティング

これらの知識を元に、8th Wallプロジェクトへの移植を成功させてください！

## ライセンスと謝辞

### MonkeyPaint

- **作者**: Thrax (manthrax@gmail.com, vectorslave.com)
- **リポジトリ**: [https://github.com/manthrax/monkeypaint](https://github.com/manthrax/monkeypaint)

### Three.js

- **作者**: Mr.doob and contributors
- **ライセンス**: MIT
- **リポジトリ**: [https://github.com/mrdoob/three.js/](https://github.com/mrdoob/three.js/)

### 8th Wall

- **提供**: 8th Wall, Inc.
- **Webサイト**: [https://www.8thwall.com/](https://www.8thwall.com/)

---

**ドキュメント完成日**: 2025年11月13日
