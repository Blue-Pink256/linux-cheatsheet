# 29｜LVM・ディスク拡張

## デバイスと空き容量

| コマンド | 用途 |
| --- | --- |
| `lsblk -f` | ディスク・LVM・ファイルシステムの対応 |
| `findmnt -T /data` | 対象のデバイスと種類 |
| `sudo pvs` | 物理ボリュームと所属VG |
| `sudo vgs` | `VFree` でボリュームグループの未割り当て容量を確認 |
| `sudo lvs -o lv_path,lv_size,devices` | 論理ボリュームと利用デバイス |
| `df -hT /data` | 拡張前後のファイルシステム容量 |

## 新しいディスクを追加する場合

> **初期化はデータを失うおそれあり。** `/dev/sdb` は例。未使用ディスクであることとバックアップを確認。

| コマンド | 用途 |
| --- | --- |
| `sudo wipefs --no-act /dev/sdb` | 既存の署名を消さずに確認。空の表示だけで未使用と判断しない |
| `PV=/dev/sdb` | 検証済みデバイスの名前を変数に設定 |
| `sudo pvcreate --test "$PV"` | PV作成のテスト。メタデータは書き込まない |
| `sudo pvcreate "${PV:?対象のデバイスを指定}"` | 指定したデバイスをPVに初期化。変数が未設定なら中止 |
| `sudo vgextend vgdata "${PV:?対象のデバイスを指定}"` | 同じPVを既存VGに追加 |

## 既存LVとXFSを5GiB拡張する例

> `/data` が `/dev/vgdata/lvdata` 上のXFSとしてマウント済みで、VGに5GiB以上の空きがある場合。

| コマンド | 用途 |
| --- | --- |
| `sudo lvextend -L +5G /dev/vgdata/lvdata` | LVに5GiBを追加。`+` は増分指定 |
| `sudo xfs_growfs /data` | XFSを拡張後のLVに合わせて拡張 |
| `df -hT /data` | 増加した容量を確認 |

[目次](../README.md)
