# 37｜TLS証明書（OpenSSL）

## ローカルの証明書

| コマンド | 用途 |
| --- | --- |
| `openssl x509 -in server.pem -noout -subject -issuer` | サブジェクトと発行者 |
| `openssl x509 -in server.pem -noout -dates` | 開始日時・有効期限 |
| `openssl x509 -in server.pem -noout -ext subjectAltName` | SANに含まれるDNS名とIP |
| `openssl x509 -in server.pem -noout -fingerprint -sha256` | SHA-256フィンガープリント |
| `openssl x509 -in server.pem -noout -checkend 604800` | 7日以内に有効期限を迎える場合は非0 |

## 接続先が提示する証明書

| コマンド | 用途 |
| --- | --- |
| `openssl s_client -connect web01.example.com:443 -servername web01.example.com -showcerts </dev/null` | SNIを指定して、実際に送られた証明書列を確認 |
| `openssl s_client -connect web01.example.com:443 -servername web01.example.com -verify_hostname web01.example.com -verify_return_error </dev/null` | ホスト名と信頼チェーンを検証。失敗時に中断 |

## 手元のチェーンとホスト名を検証

| コマンド | 用途 |
| --- | --- |
| `openssl verify -CAfile root.pem -untrusted intermediate.pem server.pem` | 指定したルートを信頼し、中間証明書を使って検証 |
| `openssl x509 -in server.pem -noout -checkhost web01.example.com` | 指定したホスト名と証明書が一致するか確認 |

> `-showcerts` はサーバーが送った証明書の一覧。ルートCAは通常、接続元の信頼ストアにある。

[目次](../README.md)
