# Spin Cat

スマートフォン対応の、長押し中だけ回転する猫のWebアプリ。

## 公開・構成

Cloudflare Pages（https://guri-spin.pages.dev/）で静的ファイルを配信します。GitHubのmainを更新すると自動デプロイされます。ビルド、バックエンド、ログインは不要です。

```mermaid
flowchart LR
    A[GitHub main] --> B[Cloudflare Pages]
    B --> C[ブラウザ]
    C --> D[静止画・回転アニメーション]
    C --> E[ユーザーの音楽・動画]
    E --> F[(IndexedDB)]
```

- `index.html`: 表示・長押し判定・ローカル素材の読み込み
- `cat-idle.webp`: 提供された猫の写真を参考に生成した停止中の素材
- `cat-spin.webp`: 同じ猫をモデルに生成した5フレーム・約16fps・1周0.32秒の香箱座り回転アニメーション
- 音楽: 標準音源なし。画面の「音源を追加」で手元の音声を読み込み、端末内に保存します。
- 素材: ユーザー提供の写真を参考にAIで生成。元写真・室内の背景は公開しません。
