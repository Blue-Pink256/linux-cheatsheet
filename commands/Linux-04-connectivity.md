# 04｜疎通確認・通信調査

## 接続元で確認

| コマンド | 確認内容 |
| --- | --- |
| `ip route get 192.168.1.20` | 送信元IP・送信NIC・経路 |
| `ping -c 3 192.168.1.20` | ICMPで疎通を3回確認 |
| `tracepath -n 192.168.1.20` | 途中の経路とパスMTU |
| `nc -vz -w 3 192.168.1.20 22` | TCP 22番への接続確認（3秒、nmap-ncat） |
| `curl -I --max-time 5 https://example.com` | HTTPSの応答ヘッダーを確認（上限5秒） |

## 名前解決

| コマンド | 確認内容 |
| --- | --- |
| `getent ahostsv4 web01.example.com` | OSの設定に従ってIPv4アドレスを検索 |
| `dig +short web01.example.com A` | DNSにAレコードを問い合わせ（bind-utils） |
| `cat /etc/resolv.conf` | DNSの問い合わせ先や検索ドメイン |

## 接続先で確認

| コマンド | 確認内容 |
| --- | --- |
| `sudo ss -lntp` | 待ち受け中のTCPポートとプロセス |
| `sudo ss -lnup` | 待ち受け中のUDPポートとプロセス |
| `sudo ss -lntp 'sport = :22'` | TCP 22番の待ち受けアドレスとプロセス |
| `systemctl status sshd` | SSHサービスの状態と直近のログ |

**pingは通るがSSHできない場合**　接続元で `nc`、接続先で `ss` と `systemctl status sshd` を確認。

[目次](../README.md) · [T01 pingは通るがSSHできない](../trouble/Trouble-01-ssh-connect.md)
