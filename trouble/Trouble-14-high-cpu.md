# 障害対応 14｜CPU使用率が下がらない

## 負荷の発生元

| コマンド | 確認ポイント |
| --- | --- |
| `mpstat -P ALL 1 5` | 一部CPUへの偏りとユーザー・カーネル処理の内訳 |
| `pidstat -u 1 5` | 時間を区切って高負荷のPIDを特定 |
| `ps -eo pid,ppid,comm,pcpu --sort=-pcpu \| head` | 起動後平均のCPU使用率、親PID、プロセス名 |
| `top -H -p 1234` | 該当PIDをスレッド単位で継続表示。終了は `q` |
| `pidstat -t -p 1234 1 3` | 負荷が集中しているTIDを特定 |
| `systemctl status 1234` | 所属するサービスを確認 |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| 1スレッドに集中 | そのTIDを記録し、アプリのループ・重い処理と発生時刻を照合 |
| `%sys` が高い | システムコールやI/Oの頻度、カーネルログを確認 |
| `%soft` が高い | NICの受信量・ドロップ・割り込みの偏りを確認 |
| 決まった時刻だけ高い | `sar -u` とcron、systemd timerの時刻を突き合わせる |

**復旧確認**　対象PIDの使用率に加え、処理件数や応答時間も平常値に戻ったか確認。

[目次](../README.md) · [06 CPU・メモリ](../commands/Linux-06-cpu-memory.md) · [08 プロセス管理](../commands/Linux-08-process.md) · [40 性能分析・プロセス調査](../commands/Linux-40-performance.md) · [26 定期実行・単発実行](../commands/Linux-26-schedule.md) · [38 Bonding・VLAN・NIC](../commands/Linux-38-nic.md)
