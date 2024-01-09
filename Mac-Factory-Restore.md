## 対象
- Apple Silicon Mac


## 事前準備（売却時のみ）
### 売却時必要情報を保存
1. システム言語を日本語にする（売りやすいため）
1.  > [このMacについて] 画面をキャプチャする（※ チップ、メモリ、OS バージョン）
1. option +  > [システム情報] を開く
1. [ハードウェア] 画面をキャプチャする（※ 機種ID（これで検索すれば機器詳細を確認可能））
1. [ハードウェア > 電源 > バッテリー情報] 画面をキャプチャする（※ 状態情報:充放電回数、状態、最大容量）
1. [ハードウェア > ストレージ > マウントポイント"/"] 画面をキャプチャする（※ 容量）
1. 画像編集: シリアル番号はモザイク加工する（or 最初からキャプチャに含めない）
1. キャプチャ画像を Google Photo に Upload する
- ref. [Mac のモデル名とシリアル番号を調べる - Apple サポート (日本)](https://support.apple.com/ja-jp/102767)
- ref. [Mac ノートブックのバッテリーの充放電回数を調べる - Apple サポート (日本)](https://support.apple.com/ja-jp/102888)


### サインアウト
1. Apple ID から Sign Out する（そうすれば、iTunes, iCloud, iMessage からも Sign Out できる）
1. Bluetooth デバイスペアリング解除（※ 初期化するなら不要なはずだが念のため）
- ref. [Mac を売却、譲渡、下取りに出す前にやっておくべきこと - Apple サポート (日本)](https://support.apple.com/ja-jp/HT201065)



## 手順 | Mac を消去して macOS を再インストールする
1. OS シャットダウン
1. 電源ボタンを長押しし、Loading startup options… が表示されたら離してOK
1. Options を選択（※ Macintosh HD を選択するとそのまま起動する）
1. Disk Utility: Internal > Untitled Volume or Machintosh HD を Volume(-) から Delete（※ 単に Reinstall macOS を選ぶと初期化はできない）
1. Activate Mac 画面の右上より Wifi 再接続（設定情報が全て消滅するため）
1. Reinstall macOS


※ Disk Utility では、以下の手順でも問題ない。

1. Internal > Untitled Volume を Erase（Volume 自体は削除せずに、中身のデータだけ消去）
2. Internal > Untitled - Data Volume を Volume(-) から Delete（ここで削除しない場合、インストール時の Volume として表示されるのでややこしいから Volume ごと削除しておく）

※ Untitled Volume を削除して何も表示されなくなった場合は、以下で新規追加すれば良い（売るときは、Erase -> Delete Volume -> Add Volume する。念の為。）

- Disk Utility: Internal > APPLE SSD AP0256Q Media > Container disk4 > Volume(+) > Untitled Volume を Add
