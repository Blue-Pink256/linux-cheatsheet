# 障害対応 18｜手動では動くのにcronでは失敗する

## 起動されているか

| コマンド | 確認ポイント |
| --- | --- |
| `systemctl is-active crond` | cronデーモンの稼働状態 |
| `sudo crontab -u ops -l` | ユーザー・時刻・登録コマンド |
| `sudo grep -F 'job.sh' /var/log/cron` | 実行の記録。rsyslogで出力する場合 |
| `sudo journalctl -u crond --since today` | crondのエラーや実行記録 |

## 実行環境の違い

| コマンド | 確認ポイント |
| --- | --- |
| `namei -l /opt/bin/job.sh` | 実行権限と親ディレクトリの通過権限 |
| `head -n 1 /opt/bin/job.sh` | スクリプトが指定するシェル |
| `sudo -u ops env -i HOME=/home/ops PATH=/usr/bin:/bin /bin/sh -c 'command -v python3'` | 簡略化した環境でコマンドを探せるか |
| `date` | サーバー側の現在時刻とタイムゾーン |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| 実行記録なし | 曜日・タイムゾーン・ユーザー欄の有無を確認。ユーザーのcrontabと `/etc/cron.d` では書式が違う |
| `command not found` | PATHを明記し、実行ファイルは絶対パスで指定 |
| ファイルが見つからない | カレントディレクトリ依存を確認。入力・出力のパスを絶対パスへ |
| 日付付きコマンドだけ失敗 | crontab内の `%` は特殊文字。`\%` にするか、日付処理をスクリプト側に移す |

**復旧確認**　次回の定刻実行で、開始記録と期待する出力の両方を確認。

[目次](../README.md) · [26 定期実行・単発実行](../commands/Linux-26-schedule.md) · [27 環境変数・シェル](../commands/Linux-27-shell.md) · [45 Bash・終了コード・パイプ](../commands/Linux-45-bash.md)
