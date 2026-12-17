# 14｜文字列検索と正規表現

## ログを絞る

| コマンド | 用途 |
| --- | --- |
| `grep 'ERROR' app.log` | 一致する行を表示 |
| `grep -in 'error' app.log` | 大文字・小文字を無視して行番号も表示 |
| `grep -F '192.168.1.10' access.log` | ドットを含めて固定文字列として検索 |
| `grep -v 'DEBUG' app.log` | 一致する行を除外 |
| `grep -c 'ERROR' app.log` | 一致した行数を表示 |
| `grep -C 3 'timeout' app.log` | 前後3行も表示 |
| `grep -rIn --include='*.conf' 'Listen' /etc/httpd` | 設定ファイルに絞って再帰検索 |

## よく使う正規表現

| コマンド | 用途 |
| --- | --- |
| `grep '^ERROR' app.log` | 行頭が `ERROR` |
| `grep 'failed$' app.log` | 行末が `failed` |
| `grep -E 'WARN\|ERROR' app.log` | いずれかに一致 |
| `grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}' app.log` | 日付形式で始まる行 |
| `grep -Ev '^[[:space:]]*(#\|$)' app.conf` | 空行・空白だけの行・コメント行を除外 |

## grep の終了コード

| 値 | 意味 |
| --- | --- |
| `0` | 一致あり |
| `1` | 一致なし |
| `2` | GNU grepでエラー。ファイル名や読み取り権限を確認 |

[目次](../README.md)
