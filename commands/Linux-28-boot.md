# 28｜起動・停止・再起動

## 起動情報

| コマンド | 用途 |
| --- | --- |
| `uptime -s` | 今回の起動日時 |
| `who -b` | 最終起動の記録 |
| `last -x -n 10` | 起動・停止・ログインの直近の履歴 |
| `journalctl --list-boots` | ジャーナルに残っている起動履歴 |
| `systemctl get-default` | 既定の起動ターゲット |
| `systemctl is-system-running` | システム全体の稼働状態 |

## 起動に時間がかかる場合

| コマンド | 用途 |
| --- | --- |
| `systemd-analyze time` | 起動に要した時間の内訳 |
| `systemd-analyze blame` | ユニットの起動所要時間順 |
| `systemd-analyze critical-chain` | 起動完了を左右する依存関係と時刻 |
| `systemctl --failed` | 失敗したユニット |

## 停止・再起動の操作

> **接続とサービスが停止する操作。** 保守時間内に必要な1行だけを選ぶ。

| コマンド | 用途 |
| --- | --- |
| `sudo shutdown -r +10` | 10分後の再起動を予約 |
| `sudo shutdown -c` | 予約済みの停止・再起動を取り消す |
| `sudo systemctl reboot` | 今すぐ再起動 |
| `sudo reboot` | システムを再起動 |
| `sudo systemctl poweroff` | 今すぐ電源を切る |

[目次](../README.md)
