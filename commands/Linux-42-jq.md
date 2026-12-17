# 42｜jqでJSONを抽出・集計

## 練習用のJSON

| コマンド | 用途 |
| --- | --- |
| `printf '%s\n' '[{"name":"web01","cpu":15},{"name":"db01","cpu":82}]' > hosts.json` | 作業用ディレクトリでサンプルを作成。既存ファイルは上書き |
| `jq . hosts.json` | JSONを整形して表示 |
| `jq '.[0]' hosts.json` | 配列の先頭要素 |
| `jq '.[0] \| keys' hosts.json` | 先頭要素のキー一覧 |

## 抽出と集計

| コマンド | サンプルの結果 |
| --- | --- |
| `jq 'length' hosts.json` | `2` |
| `jq -r '.[].name' hosts.json` | `web01` と `db01` を1行ずつ表示 |
| `jq -r '.[] \| select(.cpu >= 80) \| .name' hosts.json` | `db01` |
| `jq -r 'max_by(.cpu).name' hosts.json` | CPU値が最大の `db01` |
| `jq 'map(.cpu) \| add' hosts.json` | `97` |
| `jq -r '.[] \| [.name, .cpu] \| @tsv' hosts.json` | 名前とCPU値をタブ区切りで表示 |

## シェルと連携

| コマンド | 用途 |
| --- | --- |
| `jq --arg host web01 '.[] \| select(.name == $host)' hosts.json` | 文字列を変数として渡す |
| `jq -e 'any(.[]; .cpu >= 80)' hosts.json` | 該当ありなら `true` と終了コード0、なしなら `false` と1 |
| `curl -fsS https://api.example.com/hosts \| jq -r '.[].name'` | 同じ配列形式のAPIから名前を抽出 |

[目次](../README.md) · [41 curlでHTTP・APIを確認](Linux-41-curl.md) · [45 Bash・終了コード・パイプ](Linux-45-bash.md)
