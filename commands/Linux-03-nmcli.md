# 03｜ネットワーク設定（nmcli）

## NICと接続プロファイルの確認

| コマンド | 表示内容 |
| --- | --- |
| `nmcli device status` | NIC名・接続状態・接続プロファイル名 |
| `nmcli connection show` | 保存済みの接続プロファイル一覧 |
| `nmcli connection show --active` | 有効な接続プロファイル一覧 |
| `nmcli device show enp0s3` | 現在のIPアドレス・ゲートウェイ・DNS |

## 検証用プロファイルの作成

NIC名・IPアドレス・ゲートウェイ・DNSは環境に合わせて置き換えます。

| コマンド | 操作 |
| --- | --- |
| `sudo nmcli connection add type ethernet ifname enp0s3 con-name lab autoconnect no` | 自動接続しない `lab` を新規作成 |
| `sudo nmcli connection modify lab ipv4.addresses 192.168.1.10/24 ipv4.method manual` | 固定IPを設定 |
| `sudo nmcli connection modify lab ipv4.gateway 192.168.1.1` | ゲートウェイを設定 |
| `sudo nmcli connection modify lab ipv4.dns 192.168.1.1` | DNSサーバーを設定 |
| `nmcli -f ipv4 connection show lab` | 保存したIPv4設定を反映前に確認 |

## 切り替えと確認

> **SSHが切れる場合があります。** 元の接続名を控え、仮想マシンのコンソールから切り替えます。

| コマンド | 操作 |
| --- | --- |
| `sudo nmcli connection up lab` | `lab` を有効にして設定を反映 |
| `ip -br addr show dev enp0s3` | 反映後のIPアドレスを確認 |
| `ip route show default` | デフォルトルートを確認 |
| `sudo nmcli connection up "Wired connection 1"` | 元の接続に戻す。引用符内は切り替え前の接続名 |

[目次](../README.md) · [T03 IPでは接続できるが名前で失敗する](../trouble/Trouble-03-dns.md) · [T04 想定外のNIC・送信元IPから通信する](../trouble/Trouble-04-route.md)
