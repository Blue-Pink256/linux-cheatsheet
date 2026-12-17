# 障害対応 06｜curlで証明書エラーになる

## 接続元

| コマンド | 確認ポイント |
| --- | --- |
| `date -u` | 証明書の有効期間と比較するUTC時刻 |
| `curl -sSI --max-time 10 https://web01.example.com/` | エラー番号と理由。60なら証明書検証を重点確認 |
| `openssl s_client -connect web01.example.com:443 -servername web01.example.com -showcerts </dev/null` | サーバーが提示した証明書と中間CA |
| `openssl s_client -connect web01.example.com:443 -servername web01.example.com </dev/null \| openssl x509 -noout -dates -issuer -ext subjectAltName` | 先頭の証明書の期間・発行者・SAN |
| `curl --cacert corp-root.pem -sSI https://web01.example.com/` | 管理元から入手した正規CAで再試験 |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| `certificate has expired` | 現在時刻、サーバー証明書と中間証明書それぞれの期限 |
| ホスト名不一致 | URLの名前・SAN・SNI・ロードバランサーの証明書選択 |
| `unable to get local issuer certificate` | 提示された中間CAの不足と、接続元の信頼ストア |
| 指定CAを使うと成功 | 既定の信頼ストア、アプリ独自のCA指定、プロキシによる証明書差し替え |

> 検証を有効にしたまま再試験する。ルート証明書がサーバーの提示一覧にないこと自体は正常。

**復旧確認**　通常のCA設定で元のURLに接続し、証明書エラーが消えたことを確認。

[目次](../README.md) · [37 TLS証明書（OpenSSL）](../commands/Linux-37-tls.md) · [41 curlでHTTP・APIを確認](../commands/Linux-41-curl.md) · [43 wget・プロキシ](../commands/Linux-43-wget.md)
