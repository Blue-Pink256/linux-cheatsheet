# 25｜時刻同期（chrony・PTP）

## OS時刻とNTP

| コマンド | 用途 |
| --- | --- |
| `date -Ins` | タイムゾーン付きの現在時刻をナノ秒桁まで表示 |
| `timedatectl` | タイムゾーン・RTC・同期状態 |
| `sudo hwclock --show` | ハードウェアクロックを読み取る |
| `systemctl status chronyd` | chronydの稼働状態 |
| `chronyc tracking` | 参照元・時刻差・最終更新・Leap status |
| `chronyc sources -v` | `*` は選択中、`+` は同期に併用、`?` は選択不可 |
| `chronyc sourcestats -v` | 同期元ごとのオフセット・ばらつき |
| `chronyc activity` | オンライン・オフライン・名前解決待ちの数 |

## 設定とログ

| コマンド | 用途 |
| --- | --- |
| `grep -E '^(server\|pool\|peer\|refclock\|sourcedir)' /etc/chrony.conf` | 主設定の時刻ソースを抽出 |
| `sudo journalctl -u chronyd -b -n 30` | 今回の起動後の直近30件 |

## PTPとNICの時計（linuxptp環境）

| コマンド | 用途 |
| --- | --- |
| `ethtool -T enp0s3` | ハードウェアタイムスタンプ対応とPHC番号 |
| `ls -l /dev/ptp*` | PTPハードウェアクロックのデバイス |
| `systemctl status ptp4l phc2sys` | PTP同期と時計間同期のサービス状態 |
| `sudo pmc -u -b 0 'GET TIME_STATUS_NP'` | ローカルのptp4lで時刻差とグランドマスター情報を確認 |

[目次](../README.md)
