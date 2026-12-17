# Linuxコマンド早見表・障害対応集

RHEL 9 と Bash を対象に、コマンドの使い方と出力の読み方を50のテーマにまとめました。トラブルの原因を調べるときは、[障害対応の20事例](#linux-troubleshooting)から症状を選んでください。

[システムとネットワーク](#linux-system) · [基本操作](#linux-basics) · [サーバー管理](#linux-admin) · [インフラ実務](#linux-infra) · [追加コマンド](#linux-tools) · [障害対応](#linux-troubleshooting) · [ターミナルのショートカット](terminal/memo.md)

> [!CAUTION]
> IPアドレス・ホスト名・ユーザー名・デバイス名・パスは例です。表から目的に合う操作を選び、検証環境で試してください。
> ネットワーク設定の変更でSSH接続が切れたり、ディスクの初期化でデータが失われたりすることがあります。設定変更やサービス停止の前に、対象と影響範囲を確認してください。

<a name="linux-system"></a>

## システムとネットワーク

| 回 | テーマ | 主なコマンド |
| --- | --- | --- |
| 01 | [ホスト名](commands/Linux-01-hostname.md) | hostname　hostnamectl |
| 02 | [ネットワーク確認（ip）](commands/Linux-02-ip.md) | ip addr　ip link　ip route　ip neigh |
| 03 | [ネットワーク設定（nmcli）](commands/Linux-03-nmcli.md) | nmcli device　nmcli connection |
| 04 | [疎通確認・通信調査](commands/Linux-04-connectivity.md) | ping　tracepath　nc　curl　dig　ss |
| 05 | [OS・カーネル情報](commands/Linux-05-os-kernel.md) | uname　rpm　hostnamectl　uptime |
| 06 | [CPU・メモリ](commands/Linux-06-cpu-memory.md) | lscpu　top　mpstat　free　vmstat |
| 07 | [ディスク・ファイルシステム](commands/Linux-07-storage.md) | df　du　lsof　lsblk　findmnt |
| 08 | [プロセス管理](commands/Linux-08-process.md) | ps　pgrep　top　jobs　kill |
| 09 | [サービス管理（systemctl）](commands/Linux-09-systemctl.md) | systemctl |
| 10 | [ログ調査](commands/Linux-10-logs.md) | journalctl　tail　grep　less |

<a name="linux-basics"></a>

## 基本操作

| 回 | テーマ | 主なコマンド |
| --- | --- | --- |
| 11 | [ファイル・ディレクトリ操作](commands/Linux-11-files.md) | ls　cp　mv　ln　rm |
| 12 | [ファイルの中身を確認](commands/Linux-12-read.md) | cat　less　head　tail |
| 13 | [ファイルとコマンドの検索](commands/Linux-13-find.md) | find　locate　which |
| 14 | [文字列検索と正規表現](commands/Linux-14-grep.md) | grep　正規表現 |
| 15 | [文字列加工（sed・awk・cut・tr）](commands/Linux-15-text.md) | sed　awk　cut　tr |
| 16 | [ソート・重複除去・集計](commands/Linux-16-count.md) | sort　uniq　wc |
| 17 | [パイプ・リダイレクト・xargs](commands/Linux-17-pipes.md) | tee　xargs　入出力 |
| 18 | [圧縮・展開](commands/Linux-18-archive.md) | tar　gzip　zip |
| 19 | [ファイル比較・整合性](commands/Linux-19-diff.md) | diff　cmp　sha256sum |
| 20 | [vi・Vim](commands/Linux-20-vim.md) | vi　vim |

<a name="linux-admin"></a>

## サーバー管理

| 回 | テーマ | 主なコマンド |
| --- | --- | --- |
| 21 | [ユーザー管理](commands/Linux-21-users.md) | useradd　passwd　chage |
| 22 | [グループ管理](commands/Linux-22-groups.md) | groupadd　usermod　gpasswd |
| 23 | [権限・所有者・ACL](commands/Linux-23-permissions.md) | chmod　chown　umask　setfacl |
| 24 | [パッケージ管理（dnf・rpm）](commands/Linux-24-packages.md) | dnf　rpm |
| 25 | [時刻同期（chrony・PTP）](commands/Linux-25-time.md) | timedatectl　chronyc　pmc |
| 26 | [定期実行・単発実行](commands/Linux-26-schedule.md) | crontab　at　systemd timer |
| 27 | [環境変数・シェル](commands/Linux-27-shell.md) | env　export　alias　source |
| 28 | [起動・停止・再起動](commands/Linux-28-boot.md) | shutdown　reboot　systemd-analyze |
| 29 | [LVM・ディスク拡張](commands/Linux-29-lvm.md) | pvcreate　lvextend　xfs_growfs |
| 30 | [マウント・NFS](commands/Linux-30-mount.md) | mount　umount　showmount |

<a name="linux-infra"></a>

## インフラ実務

| 回 | テーマ | 主なコマンド |
| --- | --- | --- |
| 31 | [SSH接続・鍵管理](commands/Linux-31-ssh.md) | ssh　ssh-keygen　ssh-copy-id |
| 32 | [ファイル転送（scp・sftp・rsync）](commands/Linux-32-transfer.md) | scp　sftp　rsync |
| 33 | [DNS・名前解決](commands/Linux-33-dns.md) | dig　nslookup　getent |
| 34 | [パケット確認（tcpdump）](commands/Linux-34-tcpdump.md) | tcpdump　pcap |
| 35 | [ファイアウォール（firewalld・nftables）](commands/Linux-35-firewall.md) | firewall-cmd　nft |
| 36 | [SELinux](commands/Linux-36-selinux.md) | getenforce　ausearch　restorecon |
| 37 | [TLS証明書（OpenSSL）](commands/Linux-37-tls.md) | openssl s_client　openssl x509 |
| 38 | [Bonding・VLAN・NIC](commands/Linux-38-nic.md) | nmcli　ip　ethtool |
| 39 | [Active Directory連携・SSSD](commands/Linux-39-sssd.md) | realm　sssctl　klist |
| 40 | [性能分析・プロセス調査](commands/Linux-40-performance.md) | sar　iostat　pidstat　strace　lsof |

<a name="linux-tools"></a>

## 追加コマンド

| 回 | テーマ | 主なコマンド |
| --- | --- | --- |
| 41 | [curlでHTTP・APIを確認](commands/Linux-41-curl.md) | curl　HTTP　API　応答時間 |
| 42 | [jqでJSONを抽出・集計](commands/Linux-42-jq.md) | jq　JSONの抽出・集計 |
| 43 | [wget・プロキシ](commands/Linux-43-wget.md) | wget　curl　プロキシ |
| 44 | [ソケット・ポート確認（ss・lsof）](commands/Linux-44-sockets.md) | ss　lsof　TCP・UDP |
| 45 | [Bash・終了コード・パイプ](commands/Linux-45-bash.md) | bash　終了コード　pipefail |
| 46 | [sudo・実行権限](commands/Linux-46-sudo.md) | sudo　sudoedit　visudo |
| 47 | [ログの配送・ローテーション](commands/Linux-47-logging.md) | logger　rsyslogd　logrotate |
| 48 | [リソース上限・カーネルパラメーター](commands/Linux-48-limits.md) | ulimit　prlimit　sysctl |
| 49 | [コンテナ管理（Podman）](commands/Linux-49-podman.md) | podman　コンテナ |
| 50 | [SSH作業の継続（tmux）](commands/Linux-50-tmux.md) | tmux　セッション管理 |

<a name="linux-troubleshooting"></a>

## 障害対応

各ページで、確認コマンド、結果の読み方、復旧の確認方法を順に説明します。「関連する回」の数字はコマンドの解説、`T` で始まる番号は別の障害事例へのリンクです。

| 番号 | 症状 | 関連する回 |
| --- | --- | --- |
| T01 | [pingは通るがSSHできない](trouble/Trouble-01-ssh-connect.md) | [04](commands/Linux-04-connectivity.md) · [44](commands/Linux-44-sockets.md) · [35](commands/Linux-35-firewall.md) · [34](commands/Linux-34-tcpdump.md) · [T02](trouble/Trouble-02-ssh-key.md) |
| T02 | [SSH公開鍵が拒否される](trouble/Trouble-02-ssh-key.md) | [31](commands/Linux-31-ssh.md) · [23](commands/Linux-23-permissions.md) · [36](commands/Linux-36-selinux.md) · [T20](trouble/Trouble-20-sssd.md) |
| T03 | [IPでは接続できるが名前で失敗する](trouble/Trouble-03-dns.md) | [01](commands/Linux-01-hostname.md) · [03](commands/Linux-03-nmcli.md) · [33](commands/Linux-33-dns.md) · [38](commands/Linux-38-nic.md) |
| T04 | [想定外のNIC・送信元IPから通信する](trouble/Trouble-04-route.md) | [02](commands/Linux-02-ip.md) · [03](commands/Linux-03-nmcli.md) · [38](commands/Linux-38-nic.md) · [34](commands/Linux-34-tcpdump.md) · [44](commands/Linux-44-sockets.md) |
| T05 | [通信が断続的に切れる](trouble/Trouble-05-link.md) | [02](commands/Linux-02-ip.md) · [38](commands/Linux-38-nic.md) · [40](commands/Linux-40-performance.md) |
| T06 | [curlで証明書エラーになる](trouble/Trouble-06-tls.md) | [37](commands/Linux-37-tls.md) · [41](commands/Linux-41-curl.md) · [43](commands/Linux-43-wget.md) |
| T07 | [Webの応答が遅い](trouble/Trouble-07-http-delay.md) | [41](commands/Linux-41-curl.md) · [33](commands/Linux-33-dns.md) · [T08](trouble/Trouble-08-gateway.md) |
| T08 | [HTTP 502・503・504が返る](trouble/Trouble-08-gateway.md) | [41](commands/Linux-41-curl.md) · [44](commands/Linux-44-sockets.md) · [T07](trouble/Trouble-07-http-delay.md) |
| T09 | [空き容量があるのに書き込めない](trouble/Trouble-09-space.md) | [07](commands/Linux-07-storage.md) · [30](commands/Linux-30-mount.md) · [23](commands/Linux-23-permissions.md) · [T10](trouble/Trouble-10-deleted.md) · [T11](trouble/Trouble-11-permissions.md) |
| T10 | [ファイル削除後もディスクが空かない](trouble/Trouble-10-deleted.md) | [07](commands/Linux-07-storage.md) · [40](commands/Linux-40-performance.md) · [47](commands/Linux-47-logging.md) · [T09](trouble/Trouble-09-space.md) |
| T11 | [Permission deniedで読み書きできない](trouble/Trouble-11-permissions.md) | [23](commands/Linux-23-permissions.md) · [36](commands/Linux-36-selinux.md) · [46](commands/Linux-46-sudo.md) |
| T12 | [NFSへのアクセスで処理が固まる](trouble/Trouble-12-nfs.md) | [30](commands/Linux-30-mount.md) · [40](commands/Linux-40-performance.md) · [T05](trouble/Trouble-05-link.md) |
| T13 | [CPU使用率が低いのに遅い](trouble/Trouble-13-low-cpu.md) | [06](commands/Linux-06-cpu-memory.md) · [40](commands/Linux-40-performance.md) · [44](commands/Linux-44-sockets.md) · [T12](trouble/Trouble-12-nfs.md) · [T15](trouble/Trouble-15-oom.md) |
| T14 | [CPU使用率が下がらない](trouble/Trouble-14-high-cpu.md) | [06](commands/Linux-06-cpu-memory.md) · [08](commands/Linux-08-process.md) · [40](commands/Linux-40-performance.md) · [26](commands/Linux-26-schedule.md) · [38](commands/Linux-38-nic.md) |
| T15 | [メモリ不足でプロセスが突然終了する](trouble/Trouble-15-oom.md) | [06](commands/Linux-06-cpu-memory.md) · [08](commands/Linux-08-process.md) · [40](commands/Linux-40-performance.md) · [48](commands/Linux-48-limits.md) · [49](commands/Linux-49-podman.md) |
| T16 | [サーバーが突然再起動した](trouble/Trouble-16-reboot.md) | [05](commands/Linux-05-os-kernel.md) · [10](commands/Linux-10-logs.md) · [28](commands/Linux-28-boot.md) · [47](commands/Linux-47-logging.md) |
| T17 | [systemdのサービスが起動しない](trouble/Trouble-17-systemd.md) | [09](commands/Linux-09-systemctl.md) · [10](commands/Linux-10-logs.md) · [23](commands/Linux-23-permissions.md) · [44](commands/Linux-44-sockets.md) · [36](commands/Linux-36-selinux.md) |
| T18 | [手動では動くのにcronでは失敗する](trouble/Trouble-18-cron.md) | [26](commands/Linux-26-schedule.md) · [27](commands/Linux-27-shell.md) · [45](commands/Linux-45-bash.md) |
| T19 | [時刻がずれる・chronyが同期しない](trouble/Trouble-19-chrony.md) | [25](commands/Linux-25-time.md) · [33](commands/Linux-33-dns.md) · [34](commands/Linux-34-tcpdump.md) |
| T20 | [SSSDがオフラインになりADログインできない](trouble/Trouble-20-sssd.md) | [39](commands/Linux-39-sssd.md) · [33](commands/Linux-33-dns.md) · [25](commands/Linux-25-time.md) |

## ライセンス

この資料は [クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja) で提供しています。
再配布するときは著作者と出典を示し、ライセンスへのリンクを添えてください。改変した場合はその旨も明記してください。詳しい条件は [LICENSE](LICENSE) を参照してください。
