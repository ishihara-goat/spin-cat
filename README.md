# Spin Cat

スマートフォン対応の、長押し中だけ回転する猫のWebアプリ。

## 公開・構成

GitHub Pagesで静的ファイルを配信します。ビルド、バックエンド、ログインは不要です。

```mermaid
flowchart LR
    A[GitHub main] --> B[GitHub Pages]
    B --> C[ブラウザ]
    C --> D[静止画・回転アニメーション]
    C --> E[ユーザーの音楽・動画]
    E --> F[(IndexedDB)]
```

- `index.html`: 表示・長押し判定・ローカル素材の読み込み
- `cat-idle.jpg`: 停止中の猫
- `cat-spin.webp`: 回転中の40フレーム（正面静止フレームを除外）
- 音楽: 標準音源なし。画面の「音源を追加」で手元の音声を読み込み、端末内に保存します。
- 素材: [GIPHYのSpinning Cat](https://giphy.com/gifs/ztisqLhP99tVSHG136)。猫の素材の権利は元の権利者に帰属します。
