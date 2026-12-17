# 48｜リソース上限・カーネルパラメーター

## シェルとプロセス

| コマンド | 用途 |
| --- | --- |
| `ulimit -Sn` | 現在のシェルのファイル記述子数のソフト上限 |
| `ulimit -Hn` | 同じ上限のハード値 |
| `ulimit -a` | シェルのリソース上限一覧 |
| `prlimit --pid 1234 --nofile` | PID 1234のソフト上限とハード上限 |
| `cat /proc/1234/limits` | 実行中のプロセスの上限一覧 |
| `ls -1 /proc/1234/fd \| wc -l` | 現在のファイル記述子数の目安。閲覧権限が必要 |

## systemdサービス

| コマンド | 用途 |
| --- | --- |
| `systemctl show httpd -p MainPID -p LimitNOFILE -p LimitNOFILESoft` | メインPIDとsystemd側の設定 |
| `systemctl cat httpd` | ユニットと追加設定にある上限指定を確認 |

## システム全体の値

| コマンド | 用途 |
| --- | --- |
| `sysctl fs.file-max` | システム全体のファイルハンドル上限 |
| `cat /proc/sys/fs/file-nr` | 割り当て済み・未使用・上限の3値 |
| `sysctl net.ipv4.ip_forward` | IPv4転送の設定 |
| `sysctl net.ipv4.ip_local_port_range` | ローカルポートの自動割り当て範囲 |
| `sysctl vm.swappiness` | メモリ回収時のスワップ利用に関する設定 |

> シェルとサービスでは上限が異なる。実行中の対象は `/proc/PID/limits` で確認。

[目次](../README.md) · [40 性能分析・プロセス調査](Linux-40-performance.md) · [44 ソケット・ポート確認（ss・lsof）](Linux-44-sockets.md)
