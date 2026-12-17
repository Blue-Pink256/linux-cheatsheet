# 22｜グループ管理

## 所属グループの確認

| コマンド | 用途 |
| --- | --- |
| `id` | 現在のシェルに反映されているUID・GID・グループ |
| `id ops` | ユーザー情報から引いた所属グループ |
| `id -gn ops` | 主グループ名 |
| `id -nG ops` | 所属グループ名を列挙 |
| `groups ops` | 所属グループを表示 |
| `getent group project` | グループのGIDと明示的に登録されたメンバー |

## ローカルグループの変更

| コマンド | 用途 |
| --- | --- |
| `sudo groupadd project` | グループを作成 |
| `sudo usermod -aG project ops` | 既存の補助グループを残したまま追加 |
| `sudo gpasswd -a ops project` | ユーザーを補助グループに追加 |
| `sudo gpasswd -d ops project` | ユーザーを補助グループから除外 |
| `sudo usermod -g project ops` | 主グループを変更 |

## 反映を確認

| コマンド | 用途 |
| --- | --- |
| `newgrp project` | 別のシェルを開き、現在のグループを切り替える |
| `exit` | 元のシェルに戻る |

> `usermod -G` は補助グループ一覧を置き換える。追加なら `-aG`。変更後は再ログインして `id` で確認。

[目次](../README.md)
