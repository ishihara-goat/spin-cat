# Spin Cat

スマートフォン対応の、長押し中だけ回転する猫のWebアプリ。

## 公開・構成

Cloudflare Pages（https://guri-spin.pages.dev/）で静的ファイルを配信します。GitHubのmainを更新すると自動デプロイされます。ビルド、バックエンド、ログインは不要です。

```mermaid
flowchart LR
    A[GitHub main] --> B[Cloudflare Pages]
    B --> C[ブラウザ]
    C --> D[元ネタ版]
    C --> E[グリちゃん版]
    C --> F[音楽]
```

- `index.html`: バージョン選択、長押し判定、Web Audio APIによるシームレスループ再生（8msクロスフェード）
- `meme-idle.jpg` / `meme-spin.webp`: 元ネタ版の停止・回転素材。[GIPHYのSpinning Cat](https://giphy.com/gifs/ztisqLhP99tVSHG136)。猫の素材の権利は元の権利者に帰属します。
- `cat-idle.webp` / `cat-spin.webp`: グリちゃん版の停止・回転素材（回転は5フレーム・約30fps・1周0.166秒、回転時は約0.3秒周期で上下にバウンド）。提供写真を参考にAIで生成。元写真や室内背景は公開しません。
- `spin-music.mp3`: オリジナルの短いダンスループ。元ネタの楽曲は同梱しません。以前登録した端末内の音源があれば引き続き利用します。
- 最後に選択したバージョンは端末内のlocalStorageに記憶します。
