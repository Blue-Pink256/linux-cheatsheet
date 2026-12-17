# 38｜Bonding・VLAN・NIC

## NICと物理リンク

| コマンド | 用途 |
| --- | --- |
| `nmcli device status` | デバイス名と接続プロファイル名 |
| `ip -br link` | 各NICの状態・MACアドレス |
| `ethtool enp0s3` | 速度・全二重／半二重・物理リンクの有無 |
| `ethtool -i enp0s3` | ドライバー・ファームウェア情報 |
| `ip -s link show dev enp0s3` | 送受信エラーとドロップ |
| `sudo ethtool -S enp0s3` | ドライバー別の詳細カウンター |

## Bonding

| コマンド | 用途 |
| --- | --- |
| `cat /proc/net/bonding/bond0` | モード・各配下NICの状態・リンク断の回数 |
| `ip link show master bond0` | bond0に参加しているNIC |
| `ip -d link show bond0` | カーネルに反映されたボンド設定 |
| `nmcli -f bond.options connection show bond0` | 接続名がbond0の場合の保存済み設定 |

## VLAN

| コマンド | 用途 |
| --- | --- |
| `ip -d link show type vlan` | VLAN ID・親デバイス・プロトコル |
| `cat /proc/net/vlan/config` | VLANと親デバイスの対応（802.1Q使用時） |
| `nmcli -f vlan.id,vlan.parent connection show vlan100` | 接続名vlan100の保存済みVLAN ID・親 |

## 構成の読み方

| 表示 | 意味 |
| --- | --- |
| `active-backup` | 通常は1本で通信し、障害時に待機側へ切り替え |
| `802.3ad` | LACPを使用。スイッチ側の集約設定も確認 |
| `bond0.100@bond0` | 親はbond0。実際のVLAN IDは `ip -d link` で確認 |

[目次](../README.md)
