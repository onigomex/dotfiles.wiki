## 対象
- Apple Silicon Mac


## 事前準備（売却時のみ）
1. 充放電回数（システム情報 > 電源）、モデル名（シリアル番号から調べられる）を調べて控える
1. Apple ID から Sign Out する（そうすれば、iTunes, iCloud, iMessage からも Sign Out できる）
1. Bluetooth デバイスペアリング解除
- refs. [Mac を売却、譲渡、下取りに出す前にやっておくべきこと - Apple サポート (日本)](https://support.apple.com/ja-jp/HT201065)



## 手順 | Mac を消去して macOS を再インストールする
1. OS シャットダウン
2. 電源ボタンを長押しし、Loading startup options… が表示されたら離してOK
3. Options を選択（※ Macintosh HD を選択するとそのまま起動する）
4. Disk Utility: Internal > Untitled Volume or Machintosh HD を Volume(-) から Delete（※ 単に Reinstall macOS を選ぶと初期化はできない）
5. Activate Mac 画面の右上より Wifi 再接続（設定情報が全て消滅するため）
6. Reinstall macOS


※ Disk Utility では、以下の手順でも問題ない。

1. Internal > Untitled Volume を Erase（Volume 自体は削除せずに、中身のデータだけ消去）
2. Internal > Untitled - Data Volume を Volume(-) から Delete（ここで削除しない場合、インストール時の Volume として表示されるのでややこしいから Volume ごと削除しておく）

※ Untitled Volume を削除して何も表示されなくなった場合は、以下で新規追加すれば良い（売るときは、Erase -> Delete Volume -> Add Volume する。念の為。）

- Disk Utility: Internal > APPLE SSD AP0256Q Media > Container disk4 > Volume(+) > Untitled Volume を Add
