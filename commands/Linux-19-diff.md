# 19｜ファイル比較・整合性

## 内容を比較

| コマンド | 用途 |
| --- | --- |
| `diff -u before.conf after.conf` | 差分を前後の行と一緒に表示 |
| `diff -q before.conf after.conf` | 内容が異なるかだけを確認 |
| `diff -ru old/ new/` | ディレクトリ以下を再帰的に比較 |
| `cmp a.bin b.bin` | 最初に異なるバイト位置を表示 |
| `cmp -s a.bin b.bin` | 表示せずに終了コードで判定 |

## SHA-256を確認

| コマンド | 用途 |
| --- | --- |
| `sha256sum image.iso` | ダイジェスト値を表示 |
| `sha256sum image.iso > image.sha256` | 照合用ファイルを作成 |
| `sha256sum -c image.sha256` | 記録した値と照合。成功時は `OK` |
| `stat image.iso` | サイズ・更新日時・inodeなどを確認 |

## diff と cmp の終了コード

| 値 | 意味 |
| --- | --- |
| `0` | 一致 |
| `1` | 差分あり |
| `2` | 読み取り失敗などのエラー |

[目次](../README.md)
