# 障害対応 08｜HTTP 502・503・504が返る

## クライアントと中継サーバー

| コマンド | 確認ポイント |
| --- | --- |
| `curl -sS -m 10 -D - -o /dev/null https://web01.example.com/health` | 外部からGETし、時刻・HTTPステータス・要求IDを記録 |
| `curl -sS -m 5 -D - -o /dev/null http://127.0.0.1:8080/health` | 中継サーバーから上流を直接確認。例は同一ホストのアプリ |
| `sudo ss -lntp 'sport = :8080'` | アプリ側の待ち受けIPとポート |
| `sudo journalctl -u app.service --since '10 min ago'` | 上流の起動・停止・エラー |
| `sudo tail -n 50 /var/log/nginx/error.log` | Nginx利用時の上流接続拒否・タイムアウト |
| `sudo ausearch -m AVC -ts recent -i` | SELinuxの接続拒否が同時刻にあるか |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| 502 Bad Gateway | 上流の応答不正、接続拒否、HTTPとHTTPSの指定違いを確認 |
| 503 Service Unavailable | ヘルスチェックの対象・正常台数・過負荷・メンテナンス状態を確認 |
| 504 Gateway Timeout | 上流への接続時間と応答待ち時間を分け、アプリ・DB側の記録と照合 |
| 直接は成功、中継経由は失敗 | 中継設定のHost・パス・ポート、経由先、実行ユーザーの権限を比較 |

**復旧確認**　利用者と同じ経路で要求を再送し、想定するHTTPステータスと本文を確認。

[目次](../README.md) · [41 curlでHTTP・APIを確認](../commands/Linux-41-curl.md) · [44 ソケット・ポート確認（ss・lsof）](../commands/Linux-44-sockets.md) · [T07 Webの応答が遅い](Trouble-07-http-delay.md)
