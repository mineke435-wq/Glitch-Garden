# Glitch Garden

Glitch / Beat / Loop の3系統を内蔵した、モダンベースミュージック向けの
サウンドデザイン環境です。

公開版: https://mineke435-wq.github.io/Glitch-Garden/

スマホのブラウザで開き、ホーム画面に追加するとアプリのように全画面で使えます。
画面上部の `glitch` / `beat` / `loop` で3系統を切り替え、`airplay` で
対応環境のAirPlay出力先を選べます。既定は `solo` で、その端末単体で鳴ります。

Beat Core には Drum Forge の音作りが丸ごと入っています。kick（sub／kick body／click）と
snare（snare body／sine／noise／glass／wires／tick／spit）のレイヤー、growl、テクスチャ
（gunshot／click glitch／water drop／vinyl／metal）、hat／cymbal（各27種）がソースパッドで、
ON のものが全て同時に鳴ります。master には drive／filter／shaper／ring mod／resonator／
vocoder／flanger／phaser／stereo／eq（8バンド）／multiband／comp／transient／granular／
pre-hit／limit が Drum Forge の順序で入っており、kick 6種・snare 11種のプリセットも
そのまま使えます。pre-hit を ON にすると本体が pre-roll の分だけ遅れて鳴ります。

Loop Core は、Glitch / Beat のサウンドパッドを素材にしてループを組む場所です。
パッドごとに細いライン（レーン）が1本対応し、ラインの空きをタップして発音を置き、
波形をタップするとレーン直下に開く編集パネルで「いつ・どのように」鳴るか
（位置・quantize・swing・probability、velocity・pitch・stretch・repeat・gate・
fade・trim・reverse・phase・slice 等）を発音ごとに整えられます。画面は1つで、
編集スペースへ移動することはありません。ラインごとに出す／消す・並べ替え・solo と、
vol／cut／drive／echo／room のラインFXを持ちます。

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
