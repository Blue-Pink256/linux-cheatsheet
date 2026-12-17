# 35｜ファイアウォール（firewalld・nftables）

## 適用ゾーンとルール

| コマンド | 用途 |
| --- | --- |
| `sudo firewall-cmd --state` | firewalldの稼働状態 |
| `sudo firewall-cmd --get-active-zones` | 使用中のゾーンとNIC・送信元 |
| `sudo firewall-cmd --get-zone-of-interface=enp0s3` | 指定NICの所属ゾーン |
| `sudo firewall-cmd --zone=public --list-all` | 現在のサービス・ポート・詳細ルール |
| `sudo firewall-cmd --permanent --zone=public --list-all` | 保存済みのルール |
| `sudo firewall-cmd --zone=public --query-service=https` | HTTPSサービスの登録有無 |
| `sudo firewall-cmd --info-service=https` | サービスに定義されたポート |

## 設定変更の例

> `public` は例。対象ゾーンと公開範囲を確認。以下の各行は目的別に選ぶ。

| コマンド | 用途 |
| --- | --- |
| `sudo firewall-cmd --zone=public --add-service=https --timeout=5m` | 5分間だけHTTPSを許可 |
| `sudo firewall-cmd --zone=public --add-service=https` | 現在の設定でHTTPSを許可 |
| `sudo firewall-cmd --permanent --zone=public --add-service=https` | 永続設定に追加。これだけでは現在の設定は変わらない |
| `sudo firewall-cmd --check-config` | 永続設定の整合性を検査 |
| `sudo firewall-cmd --reload` | 永続設定を反映。一時的な変更は失われる |

## nftablesの確認

| コマンド | 用途 |
| --- | --- |
| `sudo nft list tables` | テーブル一覧 |
| `sudo nft -a list ruleset` | カーネルに登録されたルールとハンドル番号 |

[目次](../README.md)
