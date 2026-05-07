# LINE Harness セットアップガイド

このガイドは、LINE Harness を一から自分の環境に構築するための手順書です。

API Key、Channel secret などの秘密情報はこのファイルに書かないでください。

---

## 所要時間

約 1〜2 時間（アカウント作成含む）

---

## 必要なもの

- Mac（またはWindows/Linux）
- インターネット接続
- クレジットカード（Cloudflare R2 の有効化に必要。無料枠内なら課金なし）
- スマートフォン（LINE アプリ入り）

---

## ステップ 1：ツールの確認

ターミナルで以下を実行して、インストール済みか確認する。

```bash
git --version
node --version
npm --version
```

すべて表示されれば OK。入っていない場合は以下からインストールする。

- Git: https://git-scm.com/
- Node.js（npm 付属）: https://nodejs.org/  ※ LTS 版を選ぶ

---

## ステップ 2：作業フォルダの作成

```bash
mkdir ~/LINE_Harness
cd ~/LINE_Harness
```

---

## ステップ 3：Cloudflare アカウントの作成

1. https://cloudflare.com/ にアクセス
2. 「Sign Up」からアカウントを作成（無料）
3. メール認証を完了させる

---

## ステップ 4：Cloudflare R2 の有効化

1. Cloudflare Dashboard にログイン
2. 左メニュー「Storage & databases」→「R2 Object Storage」→「Overview」を開く
3. 「Purchase R2 Plan」または「Activate」ボタンを押す
4. クレジットカードと Billing address を登録して有効化する

> 無料枠：ストレージ 10GB / 月、Class A 操作 100万回 / 月

---

## ステップ 5：Cloudflare Workers サブドメインの登録

1. Cloudflare Dashboard 左メニュー「Compute」→「Workers & Pages」を開く
2. 画面内に「workers.dev subdomain」の登録欄があるので、好きなサブドメインを入力して登録する

> 例：`myproject.workers.dev`
> ※ 個人名や本名を入れないよう注意。後から変更できるが手間がかかる。

---

## ステップ 6：LINE 公式アカウントの作成

1. https://manager.line.biz/ にアクセス
2. LINE アカウントでログインして「アカウントを作成」
3. アカウント名（例：`テストアカウント`）を入力して作成する
4. 作成後に「Basic ID」（`@` から始まる ID）を控えておく

---

## ステップ 7：Messaging API の有効化

1. LINE Official Account Manager で作成したアカウントを開く
2. 「設定」→「Messaging API」を開く
3. プロバイダーを選択（なければ新規作成）して「有効化」する
4. LINE Developers に遷移するので、以下を控えておく
   - **Channel ID**
   - **Channel secret**
5. 「Messaging API 設定」タブを開き、「チャネルアクセストークン（長期）」を発行して控える

---

## ステップ 8：LINE Login チャネルの作成

1. https://developers.line.biz/ にアクセス
2. 同じプロバイダー内で「新規チャネル作成」→「LINE Login」を選ぶ
3. チャネル名（例：`テストアカウントログイン`）を入力して作成
4. 「チャネル基本設定」タブで以下を控えておく
   - **Channel ID**
   - **Channel secret**
5. 「公開」状態にする（「未公開」のままだと動かない）

---

## ステップ 9：LIFF アプリの作成

1. LINE Login チャネルの「LIFF」タブを開く
2. 「追加」ボタンを押して LIFF アプリを作成する
3. 設定値：

| 項目 | 値 |
|------|-----|
| サイズ | Full |
| エンドポイント URL | 仮で `https://example.com` と入力（後で変更） |
| Scope | openid / profile / chat_message.write にチェック |
| 友だち追加オプション | On（Aggressive） |

4. 作成後に **LIFF ID** を控えておく

---

## ステップ 10：LINE Harness のインストール

ターミナルで以下を実行する。

```bash
cd ~/LINE_Harness
npx create-line-harness@latest
```

途中で以下を聞かれるので、控えておいた情報を入力する。

- Cloudflare アカウント（ブラウザで認証）
- Cloudflare workers.dev サブドメイン
- Messaging API Channel ID / Channel secret / Channel access token
- LINE Login Channel ID / Channel secret
- LIFF ID

> `pnpm` がないとエラーになる場合は以下を実行してから再度インストールする：
> ```bash
> sudo corepack enable pnpm
> ```

---

## ステップ 11：セットアップ完了後の確認

インストールが完了すると、以下が表示される。

```
Worker URL       : https://line-harness.（サブドメイン）.workers.dev
Webhook URL      : https://line-harness.（サブドメイン）.workers.dev/webhook
Callback URL     : https://line-harness.（サブドメイン）.workers.dev/auth/callback
LIFF Endpoint URL: https://line-harness.（サブドメイン）.workers.dev/liff?id=（LIFF ID）
管理画面 URL     : https://line-harness-admin-（ID）.pages.dev
API Key          : （控えておく）
```

**API Key は安全な場所にメモしておく。後から確認できない。**

---

## ステップ 12：LINE 側の最終設定

### 応答設定

LINE Official Account Manager →「設定」→「応答設定」で以下に変更する。

| 項目 | 値 |
|------|----|
| チャット | オフ |
| あいさつメッセージ | オフ |
| Webhook | オン |
| 応答メッセージ | オフ |

### Webhook URL の設定

LINE Official Account Manager →「設定」→「Messaging API」→「Webhook URL」に以下を入力する。

```
https://line-harness.（サブドメイン）.workers.dev/webhook
```

「検証」ボタンを押して「成功」と表示されれば OK。

### LINE Login コールバック URL の設定

LINE Developers → LINE Login チャネル →「LINE ログイン設定」→「コールバック URL」に以下を入力する。

```
https://line-harness.（サブドメイン）.workers.dev/auth/callback
```

### LIFF エンドポイント URL の更新

LINE Developers → LINE Login チャネル →「LIFF」→ 作成した LIFF アプリ →「エンドポイント URL」を以下に更新する。

```
https://line-harness.（サブドメイン）.workers.dev/liff?id=（LIFF ID）
```

---

## ステップ 13：管理画面へのログイン

1. 管理画面 URL をブラウザで開く
2. API Key を入力してログイン
3. 「設定」→「LINE アカウント」→「+ アカウント追加」から LINE 公式アカウントを登録する

入力する情報：

| 項目 | 値 |
|------|----|
| アカウント名 | 公式アカウント名 |
| Channel ID | Messaging API の Channel ID |
| Channel Secret | Messaging API の Channel secret |
| Channel Access Token | Messaging API の Channel access token |
| Basic ID | `@` から始まる ID |

---

## ステップ 14：動作確認

1. スマートフォンの LINE で公式アカウントを友だち追加する
2. メッセージを送信する
3. 管理画面の「チャット」にメッセージが届いていれば成功

---

## ステップ 15：Cursor から操作できるようにする（MCP 設定）

### .cursor/mcp.json の作成

Cursor のプロジェクトフォルダ内に `.cursor/mcp.json` を作成する。

```json
{
  "mcpServers": {
    "line-harness": {
      "command": "npx",
      "args": [
        "-y",
        "@line-harness/mcp-server@latest"
      ],
      "env": {
        "LINE_HARNESS_API_URL": "https://line-harness.（サブドメイン）.workers.dev",
        "LINE_HARNESS_API_KEY": "（API Key を貼り付ける）"
      }
    }
  }
}
```

### Cursor での有効化

1. Cursor でプロジェクトフォルダを開く
2. Cursor Settings → Tools & MCPs を開く
3. `line-harness` のトグルをオンにする
4. `29 tools, 3 resources enabled` と表示されれば完了

これで Cursor のチャットから日本語で LINE Harness を操作できる。

---

## よくあるトラブル

### `spawn pnpm ENOENT` エラー

```bash
sudo corepack enable pnpm
```
を実行してから `npx create-line-harness@latest` を再実行する。

### Webhook URL の検証が失敗する

- Worker が正しくデプロイされているか確認する
- URL のタイポがないか確認する
- DNS の反映に数分かかる場合がある

### QR コードを読んでも画面が止まる / Unauthorized が出る

設定手順の漏れが考えられる。以下を確認する。

- LIFF エンドポイント URL が正しいか
- LINE Login コールバック URL が正しいか
- LINE_LOGIN_CHANNEL_SECRET が Worker シークレットに設定されているか

```bash
cd ~/.line-harness/apps/worker
npx wrangler secret put LINE_LOGIN_CHANNEL_SECRET --name line-harness
```

---

## 注意事項

- `.cursor/mcp.json` と API Key のメモは **GitHub や他人に共有しない**
- Channel secret / Channel access token は LINE Developers から確認できる
- Cloudflare R2 は無料枠があるが、超えると課金される
- 本番運用で広く使う場合は `workers.dev` ではなく独自ドメインの利用も検討する
