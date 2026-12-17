# 41｜curlでHTTP・APIを確認

## まず応答を確認

| コマンド | 用途 |
| --- | --- |
| `url='https://example.com/'` | この表で使うURLを設定。同じシェルで実行 |
| `curl -sS "$url"` | GETで本文を表示。進捗を隠し、エラーは表示 |
| `curl -sSI "$url"` | HEADでヘッダーを取得。GETと異なる応答になる場合あり |
| `curl -v -o /dev/null --max-time 10 "$url"` | 接続先・TLS・送受信ヘッダーを確認。共有時は認証情報やCookieを除く |
| `curl -4 -sSI "$url"` | IPv4に限定。IPv6での比較には `-6` を使う |
| `curl -sS -D - -o /dev/null "$url"` | GETで取得し、ヘッダーだけ表示 |
| `curl -sSL -o /dev/null -w '%{http_code} %{url_effective}\n' "$url"` | リダイレクトを追い、最終ステータスとURLを表示 |
| `curl -fsS --connect-timeout 3 --max-time 10 -o page.html "$url"` | 接続は3秒、全体は10秒まで。保存先の既存ファイルに注意 |
| `echo "$?"` | 直前のコマンドの終了コード |

## APIと接続先指定

| コマンド | 用途 |
| --- | --- |
| `curl -sS -G --data-urlencode 'q=Linux tips' "$url"` | 検索語をURLエンコードしてGET |
| `curl -sS -H 'Accept: application/json' "$url"` | JSON形式の応答を要求 |
| `curl -sS -H 'Content-Type: application/json' --data-binary @body.json https://api.example.com/test` | JSONをPOST。検証用APIと送信内容を確認 |
| `curl -sSI --resolve web01.example.com:443:192.168.1.20 https://web01.example.com/` | 直接接続時にホスト名とSNIを保ち、宛先IPだけを指定 |
| `curl -sS -o /dev/null -w 'HTTP=%{http_code} TTFB=%{time_starttransfer}s total=%{time_total}s\n' "$url"` | 最初の応答までと完了までの秒数 |

## 終了コードの見方

| 値 | 意味 |
| --- | --- |
| `0` | 転送成功。標準設定ではHTTP 404や500でも0になり得る |
| `6 / 7` | 接続先の名前解決失敗／接続失敗 |
| `22` | `-f` などを使った際のHTTPエラー |
| `28` | タイムアウト |
| `35 / 60` | TLS接続処理の失敗／相手の証明書の検証失敗 |

[目次](../README.md) · [T06 curlで証明書エラーになる](../trouble/Trouble-06-tls.md) · [T07 Webの応答が遅い](../trouble/Trouble-07-http-delay.md) · [T08 HTTP 502・503・504が返る](../trouble/Trouble-08-gateway.md)
