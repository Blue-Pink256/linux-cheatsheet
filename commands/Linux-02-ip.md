# 02｜ネットワーク確認（ip）

## IPアドレスとNIC

| コマンド | 表示内容 |
| --- | --- |
| `ip -br addr` | NICごとの状態とIPアドレスを1行ずつ表示 |
| `ip addr` | IPv4・IPv6アドレスとプレフィックス長 |
| `ip -4 addr show dev enp0s3` | 指定したNICのIPv4アドレス |
| `ip link` | リンク状態・MACアドレス・MTU |
| `ip -s link show dev enp0s3` | 送受信量・エラー数・ドロップ数 |

## 経路と隣接機器

| コマンド | 表示内容 |
| --- | --- |
| `ip route` | IPv4のルーティングテーブル（main） |
| `ip route show default` | IPv4のデフォルトルート |
| `ip route get 8.8.8.8` | 宛先への経路と送信元IPを確認。パケットは送信しない |
| `ip rule` | 経路表を選ぶルールと優先順位 |
| `ip neigh` | 同一リンク上のIPアドレス・MACアドレス・状態 |

## `ip route get 8.8.8.8` の出力例

| 表示 | 意味 |
| --- | --- |
| `via 192.168.1.1` | 次に通るゲートウェイ |
| `dev enp0s3` | 送信に使うNIC |
| `src 192.168.1.10` | 送信元IPアドレス |

[目次](../README.md) · [T04 想定外のNIC・送信元IPから通信する](../trouble/Trouble-04-route.md) · [T05 通信が断続的に切れる](../trouble/Trouble-05-link.md)
