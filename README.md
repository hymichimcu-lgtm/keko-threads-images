# keko-threads-images — 画像置き場（準備中）

Threads公式APIの画像付き投稿は `image_url` に公開URLが必須のため、
商品画像をGitHub Pagesで公開するための置き場。

## 状態（2026-12-08 13:15 時点）

- 画像とindex.htmlはこのフォルダに準備済み。まだ公開していない。
- 公開には **公開リポジトリ `keko-threads-images` の作成＋Pages有効化** が必要。
  トニー様の一言（公開リポジトリを作る承認）が要るため、ここで止まっている。
- GitHubアカウントは `hymichimcu-lgtm`（接続済み、公開リポジトリ0件）。

## 公開後のURL（予定）

- https://hymichimcu-lgtm.github.io/keko-threads-images/pomulu-post.jpg
- https://hymichimcu-lgtm.github.io/keko-threads-images/box-main.jpg

## 画像

- `pomulu-post.jpg`（900×1125、4:5）— POMULU ヒップシート。元は `~/workspace/goals/x/files/images/pomulu-post.jpg`
- `box-main.jpg`（1000×1000）— 収納ボックス。元は `~/workspace/goals/x/files/images/box-main.jpg`

## 公開後の使い方

投稿スクリプト `hidden_files/threads-api/threads_api.py` の `--image-url` に上記URLを渡す。
例：`python3 threads_api.py post "本文" --image-url https://hymichimcu-lgtm.github.io/keko-threads-images/pomulu-post.jpg`

## なぜこの方法か

- Muse標準のファイル共有リンクは、この裏側の作業からはアップロードが許可されず、検証できなかった。
- Cloudflare Pagesはトニー様のCloudflareログインが別途要る。GitHubは接続済みで追加ログイン不要。
- 画像は楽天の商品ページから取得した公式商品画像で、投稿自体には既に使っているものと同じ。
