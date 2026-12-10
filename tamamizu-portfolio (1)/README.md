# tamamizu portfolio

玉水（tamamizu）のゲーム制作ポートフォリオサイトです。

## GitHub Pages での公開手順

1. このフォルダの中身（`index.html` と `img/` フォルダ）を、GitHub リポジトリの一番上の階層に置いてアップロードします。
2. リポジトリの **Settings → Pages** を開き、**Branch** を `main`、フォルダを `/ (root)` にして **Save** します。
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます。

GitHub Pages では、YouTube 動画がゲーム機の画面の中で再生され、「最新情報」に X のタイムラインが表示されます。

## 作品やタイトルの書き換え

`index.html` の下の方にある `const ITEMS=[ ... ]` が作品データです。

- `t`：作品タイトル
- `s`：カセットのラベルに出る短い名前
- `imgs`：画像ファイルと、そのキャプション
- `links`：説明書に出るボタン（表示する文字、URL）
- `x` / `y` / `r`：机の上でのカセットの位置と傾き
