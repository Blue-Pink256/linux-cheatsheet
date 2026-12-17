# 44｜ソケット・ポート確認（ss・lsof）

## 待ち受け

| コマンド | 用途 |
| --- | --- |
| `ss -s` | TCP・UDPなどのソケット数の概要 |
| `sudo ss -lntp` | TCPの待ち受けとプロセス |
| `sudo ss -lnup` | UDPの待ち受けとプロセス |
| `sudo ss -lntp 'sport = :443'` | ローカル443番を待ち受けるプロセス |
| `sudo ss -lxnp` | 待ち受け中のUNIXドメインソケット |
| `sudo lsof -nP -iTCP:443 -sTCP:LISTEN` | 443番を使用中のPIDとユーザー |

## 確立済み通信と接続状態

| コマンド | 用途 |
| --- | --- |
| `ss -tn state established` | 確立済みのTCP接続を数値表示 |
| `ss -tn state established '( dport = :443 )'` | 相手側が443番の接続 |
| `ss -tn state syn-sent` | SYNを送り、接続完了を待っている通信 |
| `ss -tn state close-wait` | 相手が終了を通知し、自アプリのクローズを待つ通信 |
| `ss -Htn state established \| wc -l` | ヘッダーを除いて確立済みTCP接続を数える |
| `ss -tin` | TCPのRTTや再送に関する詳細 |

## 待ち受けアドレスの読み方

| 表示 | 意味 |
| --- | --- |
| `127.0.0.1:8080` | IPv4ループバックのみ |
| `0.0.0.0:8080` | すべてのローカルIPv4アドレス |
| `[::]:8080` | すべてのローカルIPv6アドレス。IPv4も受けるかはソケット設定による |

[目次](../README.md) · [T01 pingは通るがSSHできない](../trouble/Trouble-01-ssh-connect.md) · [T08 HTTP 502・503・504が返る](../trouble/Trouble-08-gateway.md)
