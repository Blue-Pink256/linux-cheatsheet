# 30｜マウント・NFS

## マウント先の確認

| コマンド | 用途 |
| --- | --- |
| `findmnt` | 現在のマウント構成をツリー表示 |
| `findmnt -T /data` | パスを含むファイルシステムを確認 |
| `mountpoint /data` | そのパス自体がマウントポイントか判定 |
| `lsblk -f` | デバイス・UUID・ファイルシステムの種類 |
| `cat /etc/fstab` | 保存されたマウント設定 |
| `sudo findmnt --verify --verbose` | fstabの整合性を確認。実際のマウントは行わない |

## ローカルディスクの例

| コマンド | 用途 |
| --- | --- |
| `sudo mkdir -p /mnt/check` | マウント先を作成。空であることを確認 |
| `sudo mount -o ro /dev/vdb1 /mnt/check` | 対象のパーティションを読み取り専用でマウント |
| `sudo fuser -vm /mnt/check` | 使用中のプロセスを確認 |
| `sudo umount /mnt/check` | マウントを解除 |

## NFSクライアント（nfs-utils）

| コマンド | 用途 |
| --- | --- |
| `showmount -e nfs01` | サーバーの公開一覧。NFSv4専用では取得できない場合あり |
| `sudo mkdir -p /mnt/share` | ローカルのマウント先を作成 |
| `sudo mount -t nfs -o ro nfs01:/share /mnt/share` | 共有を読み取り専用でマウント |
| `nfsstat -m` | NFSのバージョン・接続先・オプション |
| `sudo umount /mnt/share` | 使用が終わった共有を解除 |

[目次](../README.md)
