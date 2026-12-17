# 障害対応 07｜Webの応答が遅い

## curlで1回のGETを測定

```bash
url='https://example.com/'
fmt='%{time_namelookup} %{time_connect} %{time_appconnect} '
fmt+='%{time_starttransfer} %{time_total}\n'
fmt+='IP=%{remote_ip} HTTP=%{http_code}\n'
curl -sS -m 15 -o /dev/null -w "$fmt" "$url"
```

1行目はDNS・TCP・TLS・最初の応答・転送完了までの累積秒数。2行目は接続先IPとHTTPステータス。

## 差分で遅い区間を特定

| 区間 | 計算と確認先 |
| --- | --- |
| `DNS` | 1列目。参照先DNS・キャッシュ |
| `TCP` | 2列目 − 1列目。経路・遅延・再送 |
| `TLS` | 3列目 − 2列目。TLSハンドシェイクや接続先装置 |
| `最初の応答待ち` | 4列目 − 3列目。要求送信・往復遅延・アプリ・DB待ちを含む |
| `本文転送` | 5列目 − 4列目。応答サイズ・帯域・再送 |

## 比較の例

| 結果 | 次に確認 |
| --- | --- |
| `0.01 0.03 0.08 2.10 2.15` | 最初の応答待ちが約2.02秒。同じ時刻のWeb・アプリ・DBログを突き合わせる |
| 接続先IPで差が出る | 同じURL・時刻帯で複数回比較し、特定のバックエンドに偏るか確認 |

> 区間計算は新規の直接HTTPS接続（TCP）を想定。プロキシ経由では接続先IPや各区間の意味が変わる。

**復旧確認**　同じURLを再測定し、遅かった区間と全体時間を比較。

[目次](../README.md) · [41 curlでHTTP・APIを確認](../commands/Linux-41-curl.md) · [33 DNS・名前解決](../commands/Linux-33-dns.md) · [T08 HTTP 502・503・504が返る](Trouble-08-gateway.md)
