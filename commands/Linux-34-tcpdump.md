# 34｜パケット確認（tcpdump）

## 対象を限定して表示

| コマンド | 用途 |
| --- | --- |
| `sudo tcpdump -D` | 取得できるインターフェース一覧 |
| `sudo tcpdump -nn -i enp0s3 -c 10` | 名前とサービス名を解決せず10パケット表示 |
| `sudo tcpdump -nn -i any -c 20 'host 192.168.1.20 and tcp port 22'` | 指定ホストとのSSH通信 |
| `sudo tcpdump -nn -i enp0s3 -c 10 'icmp'` | IPv4のpingなど |
| `sudo tcpdump -nn -i enp0s3 -c 10 'port 53'` | DNSのUDP・TCP通信 |
| `sudo tcpdump -nn -i enp0s3 -c 10 'src host 192.168.1.20 and dst port 443'` | 送信元と宛先ポートを指定 |

## 保存・再表示

> 許可された通信に限定する。pcapには機密情報が含まれ得る。指定件数に届かないときは `Ctrl+C` で終了。

| コマンド | 用途 |
| --- | --- |
| `(set -C; umask 077; sudo tcpdump -i enp0s3 -c 20 -w - 'host 192.168.1.20 and tcp port 443' > web.pcap)` | 新規ファイルに自分だけが読める権限で保存 |
| `tcpdump -nn -r web.pcap` | 保存した通信を読み出す |
| `tcpdump -nn -tttt -r web.pcap 'tcp port 443'` | 日付と時刻を付けて絞り込み |

## TCPフラグ

| 表示 | 意味 |
| --- | --- |
| `[S]` | SYN。接続開始 |
| `[S.]` | SYNとACK。接続要求への応答 |
| `[.]` | ACK。受信確認 |
| `[F.]` | FINとACK。送信終了 |
| `[R] / [R.]` | RST。接続のリセット |

[目次](../README.md)
