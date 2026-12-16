# Glitch Garden 公開一式（PWA）

スマホのホーム画面に追加してアプリのように使える形です。
このフォルダの中身をそのまま静的ホスティングに置けば公開できます。
勝手に外部公開はしていないので、下の手順はMineのアカウント操作が必要です。

## 中身
- `index.html` … Glitch / Beat / Loop 3系統内蔵の本体（自己完結）
- `manifest.webmanifest` … アプリ名・アイコン・standalone表示の定義
- `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` / `apple-touch-icon.png`
- `sw.js` … オフライン起動用のservice worker（更新時は自動で入れ替わります）
- `.nojekyll` … GitHub Pages用

## GitHub Pagesで公開する手順（Mineの操作）
1. GitHubにログインし、新しいリポジトリを作る（例: `glitch-garden`、Public）。
2. このフォルダの中身（`index.html` など全ファイル）をリポジトリのルートにアップロード／pushする。
   - ブラウザだけでも可: リポジトリ画面の「uploading an existing file」から全ファイルをドラッグ&ドロップ。
3. リポジトリの Settings → Pages → Branch を `main` / `(root)` にして Save。
4. 数分後 `https://<ユーザー名>.github.io/glitch-garden/` で開けるようになる。

## ホーム画面に追加
- iPhone/iPad: Safariで公開URLを開き、共有ボタン →「ホーム画面に追加」。
  全画面（standalone）で起動し、AirPlayもそのまま使えます。
- Android: Chromeで開くと「アプリをインストール」が出るか、メニュー →「ホーム画面に追加」。

## 注意
- 公開するとURLを知る人は誰でも開けます。プリセットや設定は各自の端末内に保存され、サーバーには送られません。
- 更新版を公開する時は、新しい一式でファイルを上書きしてください。service workerが新しい版に入れ替えます
  （反映まで1〜2回開き直すことがあります）。
- Firebase Hostingなど他の静的ホスティングでも同じ中身で公開できます。
