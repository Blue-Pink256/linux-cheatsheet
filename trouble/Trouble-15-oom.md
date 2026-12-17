# 障害対応 15｜メモリ不足でプロセスが突然終了する

## OOMの記録を確認

| コマンド | 確認ポイント |
| --- | --- |
| `free -h` | availableとSwapの使用量 |
| `ps -eo pid,comm,rss --sort=-rss \| head` | 現在の常駐メモリ量が大きい順。単位はKiB |
| `sudo journalctl -k -b \| grep -Ei 'out of memory\|oom-kill\|killed process'` | カーネルが記録した時刻と対象PID |
| `sudo journalctl -u app.service --since '1 hour ago'` | 終了シグナルと再起動の記録 |

## サービス単位の上限（cgroup v2）

| コマンド | 確認ポイント |
| --- | --- |
| `systemctl show app.service -p MemoryCurrent -p MemoryMax -p ControlGroup` | 現在の使用量・上限・cgroupのパス |
| `cat /sys/fs/cgroup/system.slice/app.service/memory.events` | 取得したパスに置き換え、oom・oom_killの増加を確認 |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| ホスト全体のOOM記録あり | 同時刻の `sar -r` とバッチ処理を確認。終了したPIDが最大の消費元とは限らない |
| ホストに余裕があり、対象cgroupのOOM記録あり | 当該サービスと親スライスのメモリ上限・使用量を照合 |
| 終了コード137だけ確認 | SIGKILLの可能性。OOMの記録、管理操作、タイムアウトの証跡を照合 |

> 再起動後はカウンターが残らないことがある。終了直前のログと監視記録を優先。

**復旧確認**　同程度の負荷でメモリ使用量とOOM記録を追い、再発がないか確認。

[目次](../README.md) · [06 CPU・メモリ](../commands/Linux-06-cpu-memory.md) · [08 プロセス管理](../commands/Linux-08-process.md) · [40 性能分析・プロセス調査](../commands/Linux-40-performance.md) · [48 リソース上限・カーネルパラメーター](../commands/Linux-48-limits.md) · [49 コンテナ管理（Podman）](../commands/Linux-49-podman.md)
