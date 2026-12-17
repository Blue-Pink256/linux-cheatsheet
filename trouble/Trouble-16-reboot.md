# 障害対応 16｜サーバーが突然再起動した

## 再起動の時刻と直前の記録

| コマンド | 確認ポイント |
| --- | --- |
| `uptime -s` | 今回の起動日時 |
| `last -x -n 15` | shutdown・rebootとログインの時系列 |
| `sudo journalctl --list-boots` | 前回起動分のログが残っているか |
| `sudo journalctl -b -1 -n 100 --no-pager` | 前回の最後の100件。通常の停止処理があるか |
| `sudo journalctl -k -b -1 -p warning` | 前回のカーネル警告・エラー |
| `sudo ls -lh /var/crash/` | kdumpの既定保存先に障害時のディレクトリがあるか |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| 正常な停止シーケンスあり | 管理操作、更新ジョブ、メンテナンス、仮想基盤のイベント時刻を照合 |
| `panic` や `watchdog` の記録あり | 障害時刻のログとvmcoreを保全。kdumpの出力先も確認 |
| ログが突然途切れた | 物理機のBMC・電源、仮想基盤やクラウド側のイベントを照合 |
| 前回分がない | 永続化・保存期間・転送先ログを確認。ログの欠落だけでは原因を特定できない |

**復旧確認**　`systemctl --failed` と主要サービスの疎通を確認。原因調査用に障害時刻を記録。

[目次](../README.md) · [05 OS・カーネル情報](../commands/Linux-05-os-kernel.md) · [10 ログ調査](../commands/Linux-10-logs.md) · [28 起動・停止・再起動](../commands/Linux-28-boot.md) · [47 ログの配送・ローテーション](../commands/Linux-47-logging.md)
