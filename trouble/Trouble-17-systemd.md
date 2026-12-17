# 障害対応 17｜systemdのサービスが起動しない

## 失敗した段階を確認

| コマンド | 確認ポイント |
| --- | --- |
| `systemctl status app.service --no-pager -l` | 終了ステータスと起動コマンド |
| `sudo journalctl -u app.service -b -n 80 --no-pager` | 最初に出たエラーと再試行履歴 |
| `systemctl cat app.service` | 本体と追加設定のExecStart・User・WorkingDirectory |
| `systemctl show app -p Result -p ExecMainStatus -p FragmentPath` | 失敗理由・終了値・本体のファイル名 |
| `sudo systemd-analyze verify /etc/systemd/system/app.service` | FragmentPathに置き換え、ユニット定義を検査 |
| `sudo ss -lntp 'sport = :8080'` | 予定ポートを他のプロセスが使用中か |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| `200/CHDIR` | WorkingDirectoryの存在と経路上の通過権限 |
| `203/EXEC` | 実行ファイルのパス・実行権限・スクリプト先頭のインタープリター・SELinux |
| `217/USER` | Userの指定、ユーザー情報の取得可否、実行資格の切り替え |
| `Address already in use` | 同じポートのPIDと重複起動を確認 |
| `start-limit-hit` | 最初の失敗原因を修正。ユニット変更時はdaemon-reload後に失敗状態をリセットし再試験 |

**復旧確認**　`systemctl is-active app.service` とアプリの応答を両方確認。

[目次](../README.md) · [09 サービス管理（systemctl）](../commands/Linux-09-systemctl.md) · [10 ログ調査](../commands/Linux-10-logs.md) · [23 権限・所有者・ACL](../commands/Linux-23-permissions.md) · [44 ソケット・ポート確認（ss・lsof）](../commands/Linux-44-sockets.md) · [36 SELinux](../commands/Linux-36-selinux.md)
