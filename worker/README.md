# 追加機能の設定手順

サイトの「宿を追加」「編集する」「削除する」を動かす、Cloudflare Workers の設定です。最初の1回だけ行います。

**キーと合言葉は、チャットやファイルに書かないでください。** 手順3の入力欄にだけ貼ります。

## 1. Cloudflare の無料アカウントを作る
https://dash.cloudflare.com/sign-up

## 2. GitHub のキーを作る
https://github.com/settings/personal-access-tokens/new を開き、次のように選びます。

- Token name: `yado`
- Expiration: 好きな期限（切れたら作り直して手順3をもう一度）
- Repository access: **Only select repositories** → `yado` だけ
- Permissions → Repository permissions → **Contents: Read and write**（ほかは何も付けない）

## 3. ターミナルで登録する
```sh
cd ~/Desktop/Hotel/worker
npx wrangler login                     # ブラウザが開くので許可する
npx wrangler deploy                    # 最後に https://yado.○○.workers.dev と出る
npx wrangler secret put GITHUB_TOKEN   # 手順2のキーを貼る
npx wrangler secret put PASSPHRASE     # 合言葉を決めて入れる（推測されにくい長めのもの）
```

## 4. サイトにつなぐ
`index.html` の `const API=window.YADO_API??"";` の `""` を、手順3で出たURLに変えて公開します（URLは公開して問題ありません。末尾の `/` は付けない）。

## うまくいかないとき
- 「GitHubのキーが無効か、期限切れです」→ 手順2と、手順3の `GITHUB_TOKEN` をやり直す
- 合言葉を変えたい → `PASSPHRASE` をもう一度登録する。各端末で次に使うとき聞かれる

## iPhone の共有メニューから追加する
ショートカットアプリで「共有シートに表示」をオンにし、受け取ったURLを「URLエンコード」してから
`https://arikenhanuru.github.io/yado/?add=（エンコードしたURL）` を開くショートカットを作ります。
