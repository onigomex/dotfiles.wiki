## 対象
- M1 Mac



## 手順
1. OS シャットダウン
2. 電源ボタンを長押し（Loading startup options… が表示されたら離してOK）
3. Disk Utility: Internal > Untitled Volume を Volume(-) から Delete
4. Wifi 再接続（設定情報が全て消滅するため）
5. Reinstall macOS Big Sur


※ Disk Utility では、以下の手順でも問題ない。

1. Internal > Untitled Volume を Erase（Volume 自体は削除せずに、中身のデータだけ消去）
2. Internal > Untitled - Data Volume を Volume(-) から Delete（ここで削除しない場合、インストール時の Volume として表示されるのでややこしいから Volume ごと削除しておく）

※ Untitled Volume を削除して何も表示されなくなった場合は、以下で新規追加すれば良い（売るときは、Erase -> Delete Volume -> Add Volume する。念の為。）

- Disk Utility: Internal > APPLE SSD AP0256Q Media > Container disk4 > Volume(+) > Untitled Volume を Add
