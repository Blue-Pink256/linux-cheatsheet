# 05｜OS・カーネル情報

## OSとカーネル

| コマンド | 表示内容 | 出力例（抜粋） |
| --- | --- | --- |
| `cat /etc/redhat-release` | RHELのバージョン | `Red Hat Enterprise Linux release 9.5 (Plow)` |
| `cat /etc/os-release` | OSの識別子・バージョン | `VERSION_ID="9.5"` |
| `uname -r` | 稼働中のカーネル | `5.14.0-503.11.1.el9_5.x86_64` |
| `uname -m` | CPUアーキテクチャ | `x86_64` |
| `rpm -q kernel-core` | インストール済みのカーネル本体 | `kernel-core-5.14.0-503.11.1.el9_5.x86_64` |

## 起動情報と仮想化

| コマンド | 表示内容 |
| --- | --- |
| `hostnamectl` | ホスト名・OS・カーネル・仮想化環境 |
| `systemd-detect-virt` | 仮想化方式。VirtualBoxなら通常は `oracle` |
| `cat /proc/cmdline` | 起動時にカーネルに渡された引数 |
| `uptime -s` | 今回の起動日時 |
| `uptime -p` | 起動からの経過時間 |
| `last -n 5 reboot` | 記録されている直近5件の起動履歴 |

## 日時

| コマンド | 表示内容 |
| --- | --- |
| `date` | 現在の日時とタイムゾーン |
| `timedatectl` | タイムゾーン・時刻同期の状態 |

[目次](../README.md) · [T16 サーバーが突然再起動した](../trouble/Trouble-16-reboot.md)
