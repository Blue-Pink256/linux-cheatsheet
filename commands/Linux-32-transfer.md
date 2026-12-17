# 32｜ファイル転送（scp・sftp・rsync）

## scp でコピー

| コマンド | 用途 |
| --- | --- |
| `scp app.log ops@web01:/tmp/` | ローカルから送信 |
| `scp ops@web01:/tmp/app.log ./received.log` | リモートから別名で受信 |
| `scp -P 2222 app.log ops@web01:/tmp/` | ポート番号の指定は大文字の `-P` |
| `scp -pr config/ ops@web01:/tmp/` | モードと時刻を保ってディレクトリを転送 |

## SFTP接続

| コマンド | 用途 |
| --- | --- |
| `sftp ops@web01` | 対話モードを開始 |
| `sftp -P 2222 ops@web01` | ポートを指定して接続 |

## sftp プロンプトで入力

| 入力 | 操作 |
| --- | --- |
| `pwd / lpwd` | リモート／ローカルの現在地 |
| `ls / lls` | リモート／ローカルの一覧 |
| `cd /incoming` | リモート側のディレクトリを移動 |
| `put report.csv` | 送信 |
| `get report.csv received.csv` | 別名で受信 |
| `bye` | 終了 |

## rsync で差分転送

| コマンド | 用途 |
| --- | --- |
| `rsync -avni data/ ops@web01:/srv/data/` | 変更候補だけを表示。`-n` は試行 |
| `rsync -avi data/ ops@web01:/srv/data/` | 変更内容を表示して実際に同期 |
| `rsync -avn data ops@web01:/srv/` | 末尾の `/` なしならdataディレクトリごと転送する試行 |

[目次](../README.md)
