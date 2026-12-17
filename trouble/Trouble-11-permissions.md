# 障害対応 11｜Permission deniedで読み書きできない

## 実行ユーザーと権限

| コマンド | 確認ポイント |
| --- | --- |
| `id ops` | 実行ユーザーのUID・グループ |
| `namei -l /srv/app/app.conf` | 親ディレクトリの通過権限とファイルの所有者 |
| `getfacl /srv/app/app.conf` | 個別ACLとmask、実効権限 |
| `sudo -u ops test -r /srv/app/app.conf` | ファイルが読めるか。直後の `echo "$?"` が0なら許可 |
| `sudo -u ops test -w /srv/app` | 新規作成先に書き込めるか。通過権限も別に確認 |

## SELinuxとサービスの制約

| コマンド | 確認ポイント |
| --- | --- |
| `ls -lZ /srv/app/app.conf` | 現在のラベル |
| `sudo restorecon -nv /srv/app/app.conf` | 既定ラベルとの差を変更せず確認 |
| `sudo ausearch -m AVC,USER_AVC -ts recent -i` | 拒否の対象パス・操作・プロセス |
| `systemctl show app -p User -p Group -p ProtectSystem -p ReadWritePaths` | サービス固有の実行権限と書き込み制約 |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| 既存ファイルは読めるが新規作成不可 | 親ディレクトリの `w` と `x`、ACL、マウント状態 |
| 手動なら成功、サービスなら失敗 | 実際の実行ユーザー、systemdの制約、SELinuxのドメインを比較 |
| AVCあり | 拒否された操作と期待ラベルを確認。必要な範囲だけ修正 |

**復旧確認**　手動実行だけでなく、失敗していたサービス自身の読み書きを再確認。

[目次](../README.md) · [23 権限・所有者・ACL](../commands/Linux-23-permissions.md) · [36 SELinux](../commands/Linux-36-selinux.md) · [46 sudo・実行権限](../commands/Linux-46-sudo.md)
