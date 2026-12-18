# Glitch Garden

Glitch / Beat / Loop の3系統を内蔵した、モダンベースミュージック向けの
サウンドデザイン環境です。

公開版: https://mineke435-wq.github.io/Glitch-Garden/

スマホのブラウザで開き、ホーム画面に追加するとアプリのように全画面で使えます。
画面上部の `glitch` / `beat` / `loop` で3系統を切り替え、`airplay` で
対応環境のAirPlay出力先を選べます。既定は `solo` で、その端末単体で鳴ります。

## 中身
- `index.html` … Glitch / Beat / Loop 3系統内蔵の本体
- `manifest.webmanifest` … アプリ名・アイコン・standalone表示の定義
- `icon.svg` … アイコン
- `sw.js` … オフライン起動用のservice worker（更新時は自動で入れ替わります）
- `.nojekyll` … GitHub Pages用

## solo / host / remote
画面上部の `solo` パッドを押すと `host`、もう一度押すと `remote`、
もう一度で `solo` に戻ります。MacとiPhoneだけのローカルネットワークで
iPhoneから操作してMacで鳴らすには、公開一式に含まれる `gg-server.py` を
Macで起動し、表示された host 用URLをMacで、remote 用URLをiPhoneで開きます。
GitHub Pagesのページ単体では中継できません。このリポジトリには
`gg-server.py` を含めていません。

プリセットや設定は各自の端末内に保存され、サーバーには送られません。
