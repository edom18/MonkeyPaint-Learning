# 06. Three.js バージョン互換性

## バージョン情報

| 環境 | Three.js バージョン | 備考 |
|------|-------------------|------|
| MonkeyPaint | r160 | テスト済み |
| 8th Wall | r123 | 固定バージョン |
| 差分 | 37リビジョン | 約2年の差 |

## 主要な差異と対応

### 1. UV変数名の変更

#### 問題

Three.js r160では、マテリアルマップ用のUV座標が`vUv`から`vMapUv`に変更されました。

#### 影響を受けるコード

**r160（MonkeyPaint）**:
```glsl
transformed = vec3(vMapUv, 0.);
```

**r123（8th Wall）**:
```glsl
transformed = vec3(vUv, 0.);
```

#### 対応方法

シェーダコードで条件分岐：

```javascript
// バージョン検出
const isR123 = THREE.REVISION === '123';
const uvVarName = isR123 ? 'vUv' : 'vMapUv';

// シェーダ生成時に使用
patch(shader, 'vertexShader', 'begin_vertex', (ck) => {
    return `
        #include <begin_vertex>
        #ifdef USE_MAP
            vWorldPosition = (uMatrixWorld * vec4(transformed, 1.)).xyz;
            transformed = vec3(${uvVarName}, 0.);
        #endif
    `
});
```

あるいは、シェーダ内で定義：

```glsl
// r123用の互換性レイヤー
#ifndef vMapUv
    #define vMapUv vUv
#endif
```

#### README記載の対応方法

`README.md:11-12`：

> For some older versions replace all "vMapUv" in ScenePainter.js
> with "vUv"

一括置換で対応可能ですが、上記の動的な方法がより柔軟です。

### 2. ColorSpace vs Encoding

#### 問題

テクスチャとレンダーターゲットの色空間設定が変更されました。

#### r160の設定

```javascript
// テクスチャ
texture.colorSpace = THREE.SRGBColorSpace;

// レンダーターゲット
renderTarget = new THREE.WebGLRenderTarget(width, height, {
    colorSpace: THREE.NoColorSpace
});

// レンダラー
renderer.outputColorSpace = 'srgb-linear';
```

#### r123の設定

```javascript
// テクスチャ
texture.encoding = THREE.sRGBEncoding;

// レンダーターゲット
renderTarget = new THREE.WebGLRenderTarget(width, height, {
    encoding: THREE.LinearEncoding
});

// レンダラー
renderer.outputEncoding = THREE.sRGBEncoding;
```

#### 対応方法

バージョン検出して分岐：

```javascript
const isR123 = THREE.REVISION === '123';

if (isR123) {
    texture.encoding = THREE.sRGBEncoding;
    renderTargetOptions.encoding = THREE.LinearEncoding;
    renderer.outputEncoding = THREE.sRGBEncoding;
} else {
    texture.colorSpace = THREE.SRGBColorSpace;
    renderTargetOptions.colorSpace = THREE.NoColorSpace;
    renderer.outputColorSpace = 'srgb-linear';
}
```

### 3. Texture.source vs Texture.image

#### 問題

テクスチャの画像データへのアクセス方法が変更されました。

#### r160

```javascript
const width = sourceTexture.source.data.width;
const height = sourceTexture.source.data.height;
```

#### r123

```javascript
const width = sourceTexture.image.width;
const height = sourceTexture.image.height;
```

#### 対応方法

```javascript
function getTextureSize(texture) {
    if (texture.source && texture.source.data) {
        // r160+
        return {
            width: texture.source.data.width,
            height: texture.source.data.height
        };
    } else {
        // r123
        return {
            width: texture.image.width,
            height: texture.image.height
        };
    }
}

const { width, height } = getTextureSize(sourceTexture);
```

### 4. ShaderChunkの差異

#### 問題

Three.jsの内部シェーダチャンクの内容が変更されている可能性があります。

#### 対応方法

1. **動的チェック**

   `ScenePainter.js:533`で実装されているように、チャンクの存在を確認：

   ```javascript
   if (shader.vertexShader.indexOf('normal_pars_vertex') < 0) {
       // チャンクがない場合、手動で追加
   }
   ```

2. **安全な置換**

   `replace()`ではなく、正規表現でパターンマッチング：

   ```javascript
   if (shader.vertexShader.includes('#include <begin_vertex>')) {
       shader.vertexShader = shader.vertexShader.replace(
           /#include <begin_vertex>/,
           `#include <begin_vertex>\n${customCode}`
       );
   }
   ```

### 5. レンダラーのプロパティ

#### 問題

一部のレンダラープロパティが非推奨または変更されました。

#### r160

```javascript
renderer.outputColorSpace = 'srgb-linear';
```

#### r123

```javascript
renderer.outputEncoding = THREE.LinearEncoding;
// または
renderer.outputEncoding = THREE.sRGBEncoding;
```

#### 対応方法

```javascript
if (isR123) {
    renderer.outputEncoding = THREE.LinearEncoding;
} else {
    renderer.outputColorSpace = 'srgb-linear';
}
```

## 互換性レイヤーの実装

### 完全な互換性ヘルパー

```javascript
class ThreeVersionAdapter {
    constructor() {
        this.version = parseInt(THREE.REVISION);
        this.isR123 = this.version <= 123;
    }

    getUVVarName() {
        return this.isR123 ? 'vUv' : 'vMapUv';
    }

    setTextureColorSpace(texture, isSRGB) {
        if (this.isR123) {
            texture.encoding = isSRGB ? THREE.sRGBEncoding : THREE.LinearEncoding;
        } else {
            texture.colorSpace = isSRGB ? THREE.SRGBColorSpace : THREE.NoColorSpace;
        }
    }

    setRenderTargetColorSpace(options, isSRGB) {
        if (this.isR123) {
            options.encoding = isSRGB ? THREE.sRGBEncoding : THREE.LinearEncoding;
        } else {
            options.colorSpace = isSRGB ? THREE.SRGBColorSpace : THREE.NoColorSpace;
        }
    }

    setRendererOutputColorSpace(renderer, isSRGB) {
        if (this.isR123) {
            renderer.outputEncoding = isSRGB ? THREE.sRGBEncoding : THREE.LinearEncoding;
        } else {
            renderer.outputColorSpace = isSRGB ? 'srgb' : 'srgb-linear';
        }
    }

    getTextureSize(texture) {
        if (texture.source && texture.source.data) {
            return {
                width: texture.source.data.width,
                height: texture.source.data.height
            };
        } else {
            return {
                width: texture.image.width,
                height: texture.image.height
            };
        }
    }
}

// 使用例
const adapter = new ThreeVersionAdapter();

// UV変数名
const uvVar = adapter.getUVVarName();
shader.vertexShader = shader.vertexShader.replace(
    'UV_VAR',
    uvVar
);

// テクスチャ設定
adapter.setTextureColorSpace(texture, true); // sRGB
adapter.setRenderTargetColorSpace(rtOptions, false); // Linear

// レンダラー設定
adapter.setRendererOutputColorSpace(renderer, false); // Linear

// テクスチャサイズ
const { width, height } = adapter.getTextureSize(texture);
```

## その他の潜在的な差異

### 1. GLTFLoader

r123とr160でGLTFLoaderのインポートパスが異なる可能性があります：

**r160**:
```javascript
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
```

**r123**:
```javascript
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
```

### 2. OrbitControls

同様にOrbitControlsのパスも異なる可能性があります：

**r160**:
```javascript
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
```

**r123**:
```javascript
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
```

### 3. WebGLRenderTarget のコンストラクタ

基本的に同じですが、一部のオプションが追加されている可能性があります。共通のオプションのみ使用することを推奨します。

### 4. Texture.needsUpdate

このプロパティは両バージョンで同じですが、タイミングが重要です：

```javascript
texture.needsUpdate = true;  // 変更後に必ず設定
```

## テスト戦略

### 1. バージョン検出

```javascript
console.log('Three.js version:', THREE.REVISION);

if (parseInt(THREE.REVISION) < 124) {
    console.warn('Using Three.js r123 compatibility mode');
}
```

### 2. 機能テスト

```javascript
function testCompatibility() {
    const tests = {
        'vMapUv exists': () => {
            const testShader = THREE.ShaderLib.standard;
            return testShader.vertexShader.includes('vMapUv');
        },
        'colorSpace property': () => {
            const tex = new THREE.Texture();
            return 'colorSpace' in tex;
        },
        'source.data property': () => {
            const canvas = document.createElement('canvas');
            const tex = new THREE.Texture(canvas);
            return tex.source && 'data' in tex.source;
        }
    };

    for (let [name, test] of Object.entries(tests)) {
        console.log(`${name}:`, test() ? '✓' : '✗');
    }
}

testCompatibility();
```

### 3. ビジュアルテスト

同じモデルで両バージョンをテストし、結果を比較します。特に：
- 色空間の正確性
- UV展開の正確性
- Dilationの効果

## 推奨アプローチ

### オプション1: 条件分岐

各バージョンに応じてコードを分岐：

```javascript
const isLegacy = parseInt(THREE.REVISION) <= 123;

if (isLegacy) {
    // r123用のコード
} else {
    // r160用のコード
}
```

**利点**: 明確、各バージョンで最適化可能
**欠点**: コードの重複

### オプション2: 抽象化レイヤー

上記の`ThreeVersionAdapter`のような抽象化レイヤーを使用：

**利点**: コードの重複が少ない、保守性が高い
**欠点**: 追加の複雑性

### オプション3: ポリフィル

r123に不足している機能をポリフィル：

```javascript
if (!THREE.NoColorSpace) {
    THREE.NoColorSpace = '';
}

if (!Texture.prototype.colorSpace) {
    Object.defineProperty(Texture.prototype, 'colorSpace', {
        get() { return this.encoding; },
        set(value) {
            this.encoding = value === THREE.SRGBColorSpace
                ? THREE.sRGBEncoding
                : THREE.LinearEncoding;
        }
    });
}
```

**利点**: コードの変更が最小限
**欠点**: Three.jsの内部構造を変更、リスクがある

## まとめ

### 必須の変更点

| 項目 | r160 | r123 |
|------|------|------|
| UV変数 | `vMapUv` | `vUv` |
| テクスチャ色空間 | `colorSpace` | `encoding` |
| テクスチャサイズ | `source.data.width` | `image.width` |
| レンダラー出力 | `outputColorSpace` | `outputEncoding` |

### チェックリスト

- [ ] UV変数名の確認・置換
- [ ] colorSpace/encodingの変換
- [ ] テクスチャサイズ取得方法の変更
- [ ] シェーダチャンクの存在確認
- [ ] インポートパスの確認
- [ ] ビジュアルテストの実施

次の章では、8th Wallへの具体的な移植ガイドを提供します。

→ [07. 8th Wall移植ガイド](./07_migration_guide.md)
