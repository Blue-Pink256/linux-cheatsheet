# 24｜パッケージ管理（dnf・rpm）

## 検索・確認

| コマンド | 用途 |
| --- | --- |
| `dnf repolist` | 有効なリポジトリ |
| `dnf search chrony` | 名前・概要から検索 |
| `dnf info chrony` | バージョンと提供元 |
| `dnf provides '*/dig'` | 指定ファイルを提供するパッケージを検索 |
| `rpm -q chrony` | インストール済みのバージョン |
| `rpm -qf /usr/bin/chronyc` | 指定ファイルを所有するパッケージ |
| `rpm -ql chrony` | パッケージに含まれるファイル |
| `rpm -V chrony` | インストール済みファイルとRPMの記録との差分 |

## 更新・導入

| コマンド | 用途 |
| --- | --- |
| `dnf check-update` | 更新候補を確認。終了コード100は更新あり、0は更新なし |
| `sudo dnf install bind-utils` | digやnslookupを導入 |
| `sudo dnf upgrade chrony` | chronyを依存関係とともに更新 |
| `sudo dnf remove --assumeno bind-utils` | 削除候補と依存関係を表示して中止 |

## 操作履歴

| コマンド | 用途 |
| --- | --- |
| `dnf history list` | トランザクション一覧 |
| `dnf history info last` | 直近の変更内容 |

[目次](../README.md)
