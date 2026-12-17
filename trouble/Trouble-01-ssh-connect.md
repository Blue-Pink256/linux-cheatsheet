# 障害対応 01｜pingは通るがSSHできない

## 接続元

| コマンド | 確認ポイント |
| --- | --- |
| `ip route get 192.168.1.20` | 想定した送信元IPとNICか |
| `nc -vz -w 3 192.168.1.20 22` | TCP 22番への接続が成功するか |
| `ssh -v -o ConnectTimeout=5 ops@192.168.1.20` | TCP接続・鍵交換・認証のどこで止まるか |

## 接続先のコンソール

| コマンド | 確認ポイント |
| --- | --- |
| `sudo ss -lntp 'sport = :22'` | sshdの待ち受けIPとポート |
| `systemctl status sshd` | 稼働状態と起動エラー |
| `sudo firewall-cmd --get-active-zones` | 受信NICや送信元に適用されるゾーン |
| `sudo firewall-cmd --zone=public --list-all` | 実際のゾーン名に置き換えて確認 |
| `sudo journalctl -u sshd --since '10 min ago'` | 同じ時刻の接続記録 |
| `sudo tcpdump -ni any -c 6 'tcp port 22 and host 192.168.1.10'` | 接続元IPを指定し、再試行時にSYNが届くか確認。終了は `Ctrl+C` |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| `timed out` | SYNが届かなければ経路と途中のFW、届けば接続先のFWと戻り経路を確認 |
| `Connection refused` | 待ち受けなし、ポート違い、FWの明示的な拒否を確認 |
| `Permission denied` | 認証まで到達。T02で鍵・ユーザー・権限を確認 |

**復旧確認**　同じ端末からSSHでログインし、`hostname` が想定したサーバーか確認。

[目次](../README.md) · [04 疎通確認・通信調査](../commands/Linux-04-connectivity.md) · [44 ソケット・ポート確認（ss・lsof）](../commands/Linux-44-sockets.md) · [35 ファイアウォール（firewalld・nftables）](../commands/Linux-35-firewall.md) · [34 パケット確認（tcpdump）](../commands/Linux-34-tcpdump.md) · [T02 SSH公開鍵が拒否される](Trouble-02-ssh-key.md)
