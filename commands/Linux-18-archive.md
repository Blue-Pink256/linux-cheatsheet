# 18｜圧縮・展開

## 作成と一覧

| コマンド | 用途 |
| --- | --- |
| `tar -cf logs.tar logs/` | ディレクトリを1ファイルにまとめる |
| `tar -czf logs.tar.gz logs/` | gzipで圧縮してまとめる |
| `tar -cJf logs.tar.xz logs/` | xzで圧縮してまとめる |
| `tar -tf logs.tar.gz` | 展開せずに内容を確認 |
| `tar -tvf logs.tar.gz` | 権限・サイズ・更新時刻も表示 |

## 指定フォルダーに展開

| コマンド | 用途 |
| --- | --- |
| `mkdir unpack` | 空の展開先を作成 |
| `tar -xkf logs.tar.gz -C unpack` | 既存ファイルを上書きせず展開 |
| `unzip -l logs.zip` | ZIPの中身を一覧表示 |
| `unzip -n logs.zip -d zip-out` | 既存ファイルを上書きせず展開 |

## 単一ファイルとZIP

| コマンド | 用途 |
| --- | --- |
| `gzip -k app.log` | 元ファイルを残してgzip圧縮 |
| `gzip -t app.log.gz` | 圧縮データの整合性を検査 |
| `gzip -dc app.log.gz \| head` | 保存せず先頭10行を表示 |
| `zip -r logs.zip logs/` | 配下をまとめてZIP圧縮 |

[目次](../README.md)
