# 16｜ソート・重複除去・集計

## 並べ替え

| コマンド | 用途 |
| --- | --- |
| `sort names.txt` | 文字列順 |
| `sort -n numbers.txt` | 数値の昇順 |
| `sort -nr numbers.txt` | 数値の降順 |
| `sort -k2,2nr usage.txt` | 2列目の数値が大きい順 |
| `du -h --max-depth=1 . \| sort -hr` | 容量の大きい順。K・M・Gを考慮 |

## 重複と件数

| コマンド | 用途 |
| --- | --- |
| `sort -u names.txt` | 並べ替えて重複を除去 |
| `sort names.txt \| uniq -c` | 同じ行をまとめて件数を表示 |
| `sort names.txt \| uniq -d` | 複数回出た行だけを表示 |
| `wc -l app.log` | 改行数を表示 |
| `wc -c app.log` | バイト数を表示 |

## アクセスログの上位集計

| コマンド | 用途 |
| --- | --- |
| `awk '{print $1}' access.log \| sort \| uniq -c \| sort -nr \| head` | 先頭列がアクセス元IPなら、アクセス回数の上位10件 |
| `awk '{print $9}' access.log \| sort \| uniq -c` | 一般的なCombined形式でHTTPステータス別に集計 |

[目次](../README.md)
