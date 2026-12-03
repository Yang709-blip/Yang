# AR Connect（卓上 / 空中）

遠隔卓上ゲーム用のAR映像提示システム。PCの映像を、VR SHINECONに入れたスマホに卓上または空中で重ねて表示します。

| ファイル | 用途 |
|---|---|
| `index.html` | スマホ用 Viewer（VR SHINECON二眼 / 単眼、卓上・空中、マーカーあり・なし） |
| `sender.html` | PC用 Sender（カメラ / 画面共有を配信、視聴側の提示条件を切り替え） |

## 公開URL

Yangリポジトリの `ar-viewer03/` フォルダで管理します。

- スマホ用 Viewer：https://yang709-blip.github.io/Yang/ar-viewer03/
- PC用 Sender：https://yang709-blip.github.io/Yang/ar-viewer03/sender.html

更新する場合は、このフォルダ内の `index.html` と `sender.html` を更新してください。
GitHub Pagesの反映には少し時間がかかる場合があります。

## 使い方

1. PCで `sender.html` を開き、合言葉を入れて「配信を開始」。
2. スマホで `index.html` を開き、同じ合言葉を入れて「接続する」。
3. スマホを横向きにしてVR SHINECONに入れる。
   - マーカーあり：[Hiroマーカー](https://raw.githubusercontent.com/AR-js-org/AR.js/master/data/images/hiro.png) を印刷して机に置く。
   - マーカーなし：開始時の視線の先に配置。ずれたら画面をダブルタップで置き直し。
4. 提示条件（卓上 / 空中、マーカーあり / なし）はPC側からまとめて切り替えられます。

URLで初期値を指定することもできます：`index.html?room=xxx&mode=table|air&anchor=marker|gyro&stereo=1|0`
