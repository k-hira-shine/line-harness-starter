# LINE Harness スターターキット

このフォルダを Cursor で開くと、LINE Harness のセットアップから日常操作まで
Cursor（AI）に日本語で指示するだけで進められます。

---

## はじめにやること（3ステップ）

### 1. このフォルダを Cursor で開く

Cursor のメニューから「Open Folder」でこのフォルダを開く。

### 2. Cursor に「LINE Harness をセットアップして」と送る

チャットにそのまま入力するだけで、AI が手順を 1 ステップずつ案内します。
所要時間：約 1〜2 時間（アカウント作成含む）

### 3. セットアップ完了後に `.cursor/mcp.json` を編集する

`.cursor/mcp.json` を開いて、以下の 2 箇所を埋める：

```json
"LINE_HARNESS_API_URL": "https://line-harness.（あなたのサブドメイン）.workers.dev",
"LINE_HARNESS_API_KEY": "（セットアップ完了時に表示された API Key）"
```

保存後、Cursor Settings → Tools & MCPs → `line-harness` のトグルをオン。
`29 tools enabled` と表示されれば完了。

---

## フォルダの中身

| ファイル | 内容 |
|---------|------|
| `README.md` | このファイル |
| `LINE_HARNESS_QUICKSTART.md` | 詳細なセットアップ手順書 |
| `.cursor/rules/line-harness-setup.mdc` | Cursor が読む手順ルール |
| `.cursor/mcp.json` | Cursor から LINE Harness を操作するための設定（要編集） |
| `setup-guide/index.html` | ブラウザで見られる図解ガイド |

---

## セットアップ後にできること

Cursor のチャットで日本語で指示するだけで：

- 「友達リストを見せて」
- 「全員に〇〇というメッセージを配信して」
- 「キーワード『予約』に反応するシナリオを作って」
- 「登録日ごとに友達数を集計して CSV に出して」

---

## 注意事項

- **API Key は他人に渡さない・Git にアップロードしない**
- `.cursor/mcp.json` は `.gitignore` で除外済み
- Channel secret / Access Token は LINE Developers から確認できる
- Cloudflare R2 は無料枠（10GB/月）を超えると課金される
