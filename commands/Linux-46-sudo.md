# 46｜sudo・実行権限

## 誰として何ができるか

| コマンド | 用途 |
| --- | --- |
| `id` | 現在のユーザー・所属グループ |
| `sudo -l` | 自分に許可された操作と実行ユーザー |
| `sudo -ll` | ポリシーを詳細表示 |
| `sudo -l /usr/bin/systemctl status httpd` | 指定コマンドと引数の実行可否を確認 |
| `sudo -u ops id` | 許可があればopsとしてIDを表示 |
| `sudo -u ops test -r /srv/app/app.conf` | opsとして読み取り可否を判定。直後に `echo "$?"` で確認 |

## 認証と編集

| コマンド | 用途 |
| --- | --- |
| `sudo -v` | 認証情報の有効期限を更新。必要なら再認証 |
| `sudo -k` | キャッシュしたsudo認証を無効化 |
| `sudoedit /etc/example.conf` | 許可されたファイルを自分のエディターで編集 |

## ポリシーの確認

| コマンド | 用途 |
| --- | --- |
| `sudo visudo -c` | sudoersと読み込み先の構文などを検査 |
| `sudo visudo -cf /etc/sudoers.d/ops` | 指定ファイル単体の構文を検査 |
| `sudo visudo -f /etc/sudoers.d/ops` | 変更権限がある場合に、構文検査付きで編集 |

> 変更時は管理用セッションを残し、全体の `visudo -c` と別セッションでの `sudo -l` を確認。

[目次](../README.md)
