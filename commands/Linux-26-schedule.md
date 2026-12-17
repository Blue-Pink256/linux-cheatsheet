# 26｜定期実行・単発実行

## cron

| コマンド | 用途 |
| --- | --- |
| `crontab -l` | 自分の登録内容 |
| `crontab -e` | 自分の定期処理を編集 |
| `sudo crontab -u ops -l` | opsの登録内容 |
| `systemctl status crond` | cronの稼働状態 |
| `sudo tail -n 50 /var/log/cron` | 最近の実行記録（rsyslog出力時） |

## ユーザーのcrontab記入例

| 分 時 日 月 曜日 コマンド | 実行時刻 |
| --- | --- |
| `0 3 * * * /opt/bin/job.sh` | 毎日3時 |
| `*/15 * * * * /opt/bin/job.sh` | 毎時0・15・30・45分 |
| `30 9 * * 1-5 /opt/bin/job.sh` | 月～金の9時30分 |

> `/etc/crontab` と `/etc/cron.d/` では曜日とコマンドの間に実行ユーザーを入れる。

## at と systemd timer

| コマンド | 用途 |
| --- | --- |
| `systemctl status atd` | 単発ジョブの実行サービスを確認 |
| `echo '/usr/bin/date >> "$HOME/at.log"' \| at now + 5 minutes` | 5分後に1度だけ実行 |
| `atq` | 予約一覧 |
| `atrm 12` | 番号を確認してジョブ12を取り消す |
| `systemctl list-timers --all` | タイマーの次回・前回の実行日時 |
| `systemd-analyze calendar 'Mon..Fri 09:30'` | 曜日・時刻指定を解釈して次回実行を確認 |

[目次](../README.md)
