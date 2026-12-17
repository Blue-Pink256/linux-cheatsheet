# 10｜ログ調査

## サービス別・時刻別に絞る

| コマンド | 表示内容 |
| --- | --- |
| `sudo journalctl -u sshd -n 50 --no-pager` | SSHサービスの直近50件を一括表示 |
| `sudo journalctl -u sshd -f` | SSHのログを追跡。`Ctrl+C` で終了 |
| `sudo journalctl -u sshd --since "10 min ago"` | 直近10分間のSSHログ |
| `sudo journalctl --since "09:00" --until "09:30"` | 今日の9時から9時30分までのログ |
| `sudo journalctl -b -p err` | 今回の起動以降のエラー以上のログ |

## 起動・カーネル関連

| コマンド | 表示内容 |
| --- | --- |
| `sudo journalctl --list-boots` | ログが残っている起動履歴と起動番号 |
| `sudo journalctl -b` | 今回の起動以降のログ |
| `sudo journalctl -b -1` | 前回起動時のログ（保存されている場合） |
| `sudo journalctl -k -b` | 今回の起動以降のカーネルログ |

## ログファイル（rsyslogで出力している場合）

| コマンド | 操作 |
| --- | --- |
| `sudo tail -n 50 /var/log/messages` | システムログの末尾50行を表示 |
| `sudo tail -F /var/log/secure` | 認証ログをファイルの切り替え後も追跡 |
| `sudo grep -i 'failed password' /var/log/secure` | パスワード認証失敗の記録を抽出 |
| `sudo less /var/log/cron` | 定期ジョブのログを閲覧。`/` で検索、`q` で終了 |

[目次](../README.md) · [T16 サーバーが突然再起動した](../trouble/Trouble-16-reboot.md) · [T17 systemdのサービスが起動しない](../trouble/Trouble-17-systemd.md)
