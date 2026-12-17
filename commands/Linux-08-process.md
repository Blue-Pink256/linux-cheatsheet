# 08｜プロセス管理

## プロセスの検索

| コマンド | 表示内容 |
| --- | --- |
| `ps -ef` | 全プロセスのPID・親PID・実行コマンド |
| `ps aux` | 全プロセスのCPU使用率・メモリ使用率・状態 |
| `pgrep -a -x sshd` | プロセス名が `sshd` と一致するPIDと起動コマンド |
| `ps -p 1234 -o pid,ppid,user,stat,etime,comm` | PID 1234の親PID・実行ユーザー・状態・経過時間・名前 |
| `ps -L -p 1234` | 指定したプロセスのスレッド一覧 |
| `top -p 1234` | 指定したプロセスの負荷を継続表示 |

## CPU・メモリの使用量順

| コマンド | 表示内容 |
| --- | --- |
| `ps -eo pid,comm,pcpu --sort=-pcpu` | CPU使用率が高い順（起動後の平均） |
| `ps -eo pid,comm,rss --sort=-rss` | 常駐メモリが多い順（KiB） |

## 練習用プロセスの起動と終了

| コマンド | 操作（同じBashで上から順に実行） |
| --- | --- |
| `sleep 300 & pid=$!` | バックグラウンドで起動し、PIDを変数に保存 |
| `jobs -l` | 現在のシェルのジョブとPIDを確認 |
| `ps -p "$pid" -o pid,stat,comm` | 対象が `sleep` か確認 |
| `kill -TERM "$pid"` | 終了を要求（SIGTERM） |

[目次](../README.md) · [T14 CPU使用率が下がらない](../trouble/Trouble-14-high-cpu.md) · [T15 メモリ不足でプロセスが突然終了する](../trouble/Trouble-15-oom.md)
