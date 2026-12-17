# 15｜文字列加工（sed・awk・cut・tr）

## sed で行を選ぶ・置換する

| コマンド | 用途 |
| --- | --- |
| `sed -n '5p' app.log` | 5行目だけ表示 |
| `sed -n '/ERROR/p' app.log` | ERRORを含む行を表示 |
| `sed 's/old/new/' app.conf` | 各行で最初の一致を置換して表示 |
| `sed 's/old/new/g' app.conf` | 各行のすべての一致を置換して表示 |
| `sed '/^#/d' app.conf` | 行頭が `#` の行を除いて表示 |

## awk で列を選ぶ・集計する

| コマンド | 用途 |
| --- | --- |
| `awk '{print $1, $NF}' app.log` | 先頭列と最終列を表示 |
| `awk -F: '{print $1, $7}' /etc/passwd` | コロン区切りでユーザー名とシェルを表示 |
| `awk '$3 == "ERROR" {print $0}' app.log` | 3列目がERRORの行 |
| `awk '{s += $2} END {print s}' usage.txt` | 2列目の数値を合計 |
| `awk 'NR >= 5 && NR <= 10' app.log` | 5～10行目を表示 |

## cut と tr で切り出し・変換

| コマンド | 用途 |
| --- | --- |
| `cut -d: -f1,3 /etc/passwd` | 1列目と3列目を抽出 |
| `tr '[:lower:]' '[:upper:]' < names.txt` | 英小文字を大文字に変換 |
| `tr -d '\r' < windows.txt` | 復帰文字（CR）を除いて表示 |
| `tr -s ' ' < names.txt` | 連続したスペースを1個にまとめる |

[目次](../README.md)
