# 01｜ホスト名

## 現在のホスト名と保存済みの設定

| コマンド | 表示内容 |
| --- | --- |
| `hostname` | 現在のホスト名 |
| `cat /proc/sys/kernel/hostname` | カーネルが現在使っているホスト名。通常は `hostname` と同じ値 |
| `cat /etc/hostname` | 起動時に使う保存済みのホスト名 |
| `hostnamectl status --static` | 設定済みの静的ホスト名 |
| `hostnamectl` | ホスト名・OS・カーネル情報 |

## 名前の形式とIPアドレス

| コマンド | 表示内容 | 出力例 |
| --- | --- | --- |
| `hostname -s` | 短いホスト名 | `web01` |
| `hostname -f` | 完全修飾ドメイン名（FQDN） | `web01.example.com` |
| `hostname -d` | ドメイン名 | `example.com` |
| `hostname -i` | 名前解決で得たIPアドレス | `192.168.1.10` |
| `hostname -I` | サーバーに設定されたIPアドレス一覧 | `192.168.1.10 10.0.0.10` |
| `cat /etc/hosts` | IPアドレスとホスト名の対応表 | `192.168.1.10 web01.example.com web01` |

## ホスト名の変更

| コマンド | 効果 |
| --- | --- |
| `sudo hostname web02` | 一時変更（再起動まで） |
| `sudo hostnamectl set-hostname web02` | 永続変更（再起動後も維持） |

[目次](../README.md) · [T03 IPでは接続できるが名前で失敗する](../trouble/Trouble-03-dns.md)
