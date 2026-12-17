# 障害対応 04｜想定外のNIC・送信元IPから通信する

## 経路を確認

| コマンド | 確認ポイント |
| --- | --- |
| `ip -br addr` | 宛先と各NICのサブネットを照合 |
| `ip route get 192.168.1.20` | 実際に選ばれるdev・src・via |
| `ip route get 192.168.1.20 from 192.168.1.10` | 自分のNICにある送信元IPを指定して比較 |
| `ip rule show` | 参照するルーティングテーブルと優先順位 |
| `ip route show table all` | main以外の経路や重複ルート |

## 設定と実通信を照合

| コマンド | 確認ポイント |
| --- | --- |
| `nmcli connection show --active` | デバイス名と接続プロファイルの対応 |
| `nmcli -f ipv4.routes,ipv4.route-metric,ipv4.never-default connection show lab` | 設定済みの経路とメトリック |
| `curl -sSI --interface enp0s3 --max-time 5 https://web01.example.com/` | 対象NICを指定したHTTPSの結果と通常経路を比較 |
| `sudo tcpdump -ni any -c 10 'host 192.168.1.20 and tcp port 22'` | 通信を再現し、送信元・出力NIC・応答を確認 |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| デフォルト経路が選ばれない | 選択された経路表内で、宛先に一致するより長いプレフィックスを探す |
| 同じ宛先の経路が複数 | 同じ表・同じプレフィックス長ならmetricを比較。通常は小さい値が優先 |
| 送信元指定で経路が変わる | ポリシールーティングとアプリのバインド先を確認 |
| 送信は正しいが返答なし | 相手側の戻り経路・FW・NAT後の送信元IPを照合 |

**復旧確認**　`ip route get` の結果と、実際の通信の送信元・戻りパケットを照合する。

[目次](../README.md) · [02 ネットワーク確認（ip）](../commands/Linux-02-ip.md) · [03 ネットワーク設定（nmcli）](../commands/Linux-03-nmcli.md) · [38 Bonding・VLAN・NIC](../commands/Linux-38-nic.md) · [34 パケット確認（tcpdump）](../commands/Linux-34-tcpdump.md) · [44 ソケット・ポート確認（ss・lsof）](../commands/Linux-44-sockets.md)
