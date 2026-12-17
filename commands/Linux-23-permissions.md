# 23｜権限・所有者・ACL

## 権限を確認

| コマンド | 用途 |
| --- | --- |
| `ls -ld /srv/app` | ディレクトリ自体の所有者と権限 |
| `stat -c '%A %a %U:%G %n' app.conf` | 文字表記・数値表記・所有者・グループ・名前 |
| `namei -l /srv/app/app.conf` | 親ディレクトリを含めて経路上の権限を表示 |
| `umask` | 新規作成時に取り除く権限 |
| `getfacl app.conf` | ACLとマスクによる実効権限 |

## 基本権限の変更

| コマンド | 用途 |
| --- | --- |
| `chmod 640 app.conf` | 所有者は読み書き、グループは読み取り、その他は不可 |
| `chmod 750 bin` | 所有者は全権限、グループは一覧表示と通過が可能 |
| `chmod u+x run.sh` | 所有者に実行権限を追加 |
| `sudo chown ops:project app.conf` | 所有者とグループを変更 |
| `chgrp project app.conf` | グループだけを変更 |
| `umask 027` | 通常の新規ファイルは最大640、ディレクトリは最大750 |

## ACLで個別に許可

| コマンド | 用途 |
| --- | --- |
| `setfacl -m u:ops:r-- app.conf` | ユーザーopsに読み取り権限を設定 |
| `setfacl -x u:ops app.conf` | opsの個別ACLだけを削除 |
| `setfacl -m d:g:project:rwx shared/` | 新規作成分に継承するグループACLを設定 |

> `r=4`、`w=2`、`x=1`。ディレクトリの `x` は通過に必要。

[目次](../README.md)
