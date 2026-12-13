# Plateform 1.3.0 に含まれる第三者ソフトウェア

以下の各ソフトウェアにはリンク先のライセンス原文が適用されます。ファイル名は配布ZIP内の位置を示します。

## Three.js 0.160.0 と OrbitControls

Copyright © 2010-2023 three.js authors

- [MIT License 原文](licenses/three.LICENSE) ・ [配布元](https://www.npmjs.com/package/three/v/0.160.0)
- vendor/three.module.js はパッケージのビルド済みファイルです。
- vendor/OrbitControls.js は、Plateformでオフライン利用できるよう、読み込み先を three から ./three.module.js に変更しました。

## Manifold 3.2.1

The Manifold Authors

- [Apache License 2.0 原文](licenses/manifold.LICENSE) ・ [配布元](https://www.npmjs.com/package/manifold-3d/v/3.2.1)
- vendor/manifold.js と vendor/manifold.wasm は配布パッケージのファイルを変更せずに収録しています。

## Clipper2

Angus Johnson

- [Boost Software License 1.0 原文](licenses/Clipper2.LICENSE) ・ [開発元](https://github.com/AngusJohnson/Clipper2)
- Manifoldの断面処理に使われるライブラリです。コンパイル済みの vendor/manifold.wasm に含まれます。
- [Manifold 3.2.1 の依存関係定義](https://github.com/elalish/manifold/blob/v3.2.1/cmake/manifoldDeps.cmake)に基づき、[指定リビジョンのライセンス](https://github.com/AngusJohnson/Clipper2/blob/11ef6ca611a732e7d75fcc1b4abe89387523fa64/LICENSE)を収録しました。

## 外部ソフトウェアと参考資料

SolidCraft と Bambu Studio のアプリ本体は含まれません。利用する場合は各配布元の条件に従ってください。RP2040-Zeroの参考寸法の出典は、配布ZIPの「データ仕様.md」に記載しています。Waveshareの図面・STEP原本は含まれません。各製品名は互換性や参考資料を示すためのものです。
