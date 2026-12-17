# 43｜wget・プロキシ

## ダウンロード

| コマンド | 用途 |
| --- | --- |
| `url='https://example.com/index.html'` | 同じシェルで使うURLを設定 |
| `wget --spider -S "$url"` | ファイルを保存せず、応答ヘッダーを確認 |
| `wget -P downloads "$url"` | 保存先ディレクトリを指定 |
| `wget -nc "$url"` | 同名ファイルがあればダウンロードを省略 |
| `wget -c "$url"` | 同じファイルの中断箇所から再開を試行 |
| `wget -T 10 -t 2 "$url"` | タイムアウト値を10秒、試行回数を最大2回に設定 |
| `wget --limit-rate=1m "$url"` | 転送速度を約1MiB/秒に制限 |

## プロキシの指定

| コマンド | 用途 |
| --- | --- |
| `compgen -e \| grep -iE '^(http\|https\|all\|no)_proxy$'` | 設定されている環境変数名だけ確認 |
| `https_proxy=http://proxy.example.com:8080 wget --spider "$url"` | この1回だけプロキシを指定 |
| `curl -sSI --proxy http://proxy.example.com:8080 "$url"` | curlでプロキシ経由の応答を確認 |
| `curl -sSI --noproxy web01.example.com https://web01.example.com/` | 直接接続が許可された宛先をプロキシ対象外に指定 |

## 保存後の確認

| コマンド | 用途 |
| --- | --- |
| `file downloads/index.html` | 保存した内容の種類を判定 |
| `sha256sum downloads/index.html` | 配布元の信頼できる値と照合するためのダイジェストを表示 |

[目次](../README.md) · [41 curlでHTTP・APIを確認](Linux-41-curl.md) · [19 ファイル比較・整合性](Linux-19-diff.md)
