# 障害対応 03｜IPでは接続できるが名前で失敗する

## 問い合わせ先を比較

| コマンド | 確認ポイント |
| --- | --- |
| `getent ahostsv4 web01.example.com` | OS経由で取得したアドレス |
| `dig web01.example.com A` | DNS応答のstatusとSERVER、回答のIP |
| `dig @192.168.1.53 web01.example.com A` | 想定したDNSサーバーを直接指定した場合の結果 |
| `dig +tcp @192.168.1.53 web01.example.com A` | TCPでの応答と通常の問い合わせの差 |

## OS設定

| コマンド | 確認ポイント |
| --- | --- |
| `grep '^hosts:' /etc/nsswitch.conf` | files・dns・sssなどの参照順 |
| `grep -F 'web01' /etc/hosts` | 古いIPや同名の登録 |
| `cat /etc/resolv.conf` | nameserver・search・options |
| `nmcli -f IP4.DNS,IP4.DOMAIN device show` | NICごとのDNS・検索ドメイン |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| digは成功、getentは別IP | hostsの固定値やNSSの参照順、キャッシュを確認 |
| FQDNだけ成功 | 検索ドメインと短縮名の扱いを確認 |
| `NXDOMAIN` | 名前の綴り、問い合わせ先ゾーン、社内用DNSに向いているかを確認 |
| 通常はタイムアウト、TCPで成功 | UDP 53番の経路・FW、応答サイズや断片化を確認 |

**復旧確認**　`getent` で期待するIPを確認し、元のアプリからホスト名で再接続する。

[目次](../README.md) · [01 ホスト名](../commands/Linux-01-hostname.md) · [03 ネットワーク設定（nmcli）](../commands/Linux-03-nmcli.md) · [33 DNS・名前解決](../commands/Linux-33-dns.md) · [38 Bonding・VLAN・NIC](../commands/Linux-38-nic.md)
