# 47｜ログの配送・ローテーション

## テストログと経路

| コマンド | 用途 |
| --- | --- |
| `logger -t linux-lab 'log route test'` | 識別用タグを付けてテストログを1件送る |
| `sudo journalctl -t linux-lab -n 5` | ジャーナルに届いたか確認 |
| `sudo grep -F 'linux-lab' /var/log/messages` | messagesに出力する構成なら配送結果を確認 |
| `systemctl status rsyslog` | rsyslogの稼働状態 |
| `sudo rsyslogd -N1` | サービスを再起動せず設定を検査 |
| `sudo journalctl -u rsyslog -b -n 30` | 配送失敗や設定読み込みエラー |

## 世代管理

| コマンド | 用途 |
| --- | --- |
| `ls -l /etc/logrotate.d/` | サービスごとの設定ファイル |
| `sudo logrotate -d /etc/logrotate.conf` | 実際のローテーションや状態更新をせずに判定を確認 |
| `systemctl list-timers --all 'logrotate*'` | systemd timerを使用している場合の次回実行 |
| `sudo journalctl -u logrotate.service -n 30` | サービス経由の実行履歴 |

## 保存量の確認

| コマンド | 用途 |
| --- | --- |
| `journalctl --disk-usage` | ジャーナルが使用する容量 |
| `sudo du -sh /var/log` | ログディレクトリ全体の使用量 |
| `sudo lsof +L1` | 削除後も開いたままのファイル |

[目次](../README.md) · [T09 空き容量があるのに書き込めない](../trouble/Trouble-09-space.md) · [T10 ファイル削除後もディスクが空かない](../trouble/Trouble-10-deleted.md)
