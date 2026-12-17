# 33｜DNS・名前解決

## OSが参照する設定

| コマンド | 用途 |
| --- | --- |
| `grep '^hosts:' /etc/nsswitch.conf` | hostsファイルやDNSなどの参照順序 |
| `cat /etc/hosts` | ローカルで定義した対応表 |
| `cat /etc/resolv.conf` | DNSサーバーと検索ドメイン |
| `getent ahostsv4 web01.example.com` | OSの名前解決経路でIPv4アドレスを取得 |
| `nmcli -f IP4.DNS,IP4.DOMAIN device show enp0s3` | NICに反映されたDNS設定 |

## DNSサーバーに直接問い合わせ

| コマンド | 用途 |
| --- | --- |
| `dig web01.example.com A` | 応答のstatus・TTL・問い合わせ先・所要時間 |
| `dig +short web01.example.com AAAA` | IPv6アドレスなど回答部分を表示 |
| `dig @192.168.1.53 web01.example.com A` | DNSサーバーを指定 |
| `dig +tcp web01.example.com A` | TCPで問い合わせ |
| `dig -x 192.168.1.20` | PTRレコードで逆引き |
| `dig +short example.com MX` | メール配送先を確認 |
| `nslookup web01.example.com 192.168.1.53` | 指定DNSサーバーで名前を検索 |

## 応答の見方

| 表示 | 意味 |
| --- | --- |
| `NOERROR` | 問い合わせ処理成功。対象のレコードが0件の場合もある |
| `NXDOMAIN` | 問い合わせた名前が存在しない |
| `SERVFAIL` | DNSサーバーが処理に失敗 |
| `REFUSED` | DNSサーバーが問い合わせを拒否 |

[目次](../README.md)
