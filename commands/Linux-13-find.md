# 13｜ファイルとコマンドの検索

## 場所・種類・名前

| コマンド | 用途 |
| --- | --- |
| `find . -type f -name '*.log'` | 配下から拡張子が `.log` のファイルを検索 |
| `find . -type d -iname 'backup'` | 大文字・小文字を区別せずディレクトリを検索 |
| `find . -maxdepth 1 -type f` | 直下の通常ファイルだけを表示 |
| `find /var -xdev -type f -size +100M` | 同じファイルシステム内で100MiB超を検索 |
| `find . -type l` | シンボリックリンクを検索 |

## 日時・属性

| コマンド | 用途 |
| --- | --- |
| `find . -type f -mmin -30` | 直近30分に更新 |
| `find . -type f -newer app.log` | `app.log` より新しく更新 |
| `find . -type f -empty` | サイズが0のファイル |
| `find . -user ops` | 所有者が `ops` の項目 |
| `find . -type f -name '*.conf' -exec ls -l {} +` | 検索結果をまとめて詳細表示 |

## 索引と実行ファイル

| コマンド | 用途 |
| --- | --- |
| `locate -b 'sshd_config'` | ファイル名の索引から検索。更新前の情報を含む場合あり |
| `which curl` | PATH上の実行ファイルを確認 |
| `command -v cd` | シェルが使うコマンドを確認。組み込みにも対応 |
| `type -a ls` | エイリアスや実行ファイルの候補を列挙 |

[目次](../README.md)
