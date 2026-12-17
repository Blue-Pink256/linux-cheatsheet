# 障害対応 12｜NFSへのアクセスで処理が固まる

## 共有先にアクセスせず、まずローカルで確認

| コマンド | 確認ポイント |
| --- | --- |
| `grep -E ' nfs4? ' /proc/mounts` | 接続先・マウント先・バージョン・hard/soft |
| `nfsstat -m` | クライアント側のマウントオプション |
| `ps -eo pid,stat,wchan:32,comm \| awk '$2 ~ /^D/'` | 割り込み不能な待ち状態のPIDと待ち場所 |
| `sudo journalctl -k --since '30 min ago' \| grep -iE 'nfs\|rpc\|blocked'` | 応答停止・復旧・長時間ブロックの時刻 |

## NFSv4の経路を確認

| コマンド | 確認ポイント |
| --- | --- |
| `getent ahostsv4 nfs01` | 想定したサーバーのIPと一致するか |
| `nc -vz -w 3 nfs01 2049` | NFSサーバーのTCP 2049番に接続できるか |
| `nfsstat -c` | クライアントのRPC再送回数が増えているか |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| `server not responding` と再送増加 | サーバーの稼働状況、経路・FW、ストレージの遅延を照合 |
| TCP接続成功でもD状態が継続 | サーバー側のNFS処理、ディスク待ち、ロック待ちを調査 |
| `server OK` が出た | 復旧時刻とアプリ側の処理再開、再送回数の推移を照合 |

> 応答停止中は共有先への `ls` や対象を限定しない `df` も待たされる場合がある。

**復旧確認**　サーバー応答の回復後、元の処理が再開し、待ち状態が解消したか確認。

[目次](../README.md) · [30 マウント・NFS](../commands/Linux-30-mount.md) · [40 性能分析・プロセス調査](../commands/Linux-40-performance.md) · [T05 通信が断続的に切れる](Trouble-05-link.md)
