# 21｜ユーザー管理

## 登録情報・ログイン状況

| コマンド | 用途 |
| --- | --- |
| `whoami` | コマンドを実行しているユーザー名 |
| `id ops` | UID・主グループ・補助グループ |
| `getent passwd ops` | OSが参照できるユーザー情報。SSSD経由の情報も対象 |
| `who` | ログイン中のユーザー |
| `last -n 5 ops` | 直近5件のログイン履歴 |
| `sudo passwd -S ops` | パスワードの状態 |
| `sudo chage -l ops` | パスワードとアカウントの有効期限 |

## ローカルユーザーの作成・変更

| コマンド | 用途 |
| --- | --- |
| `sudo useradd -m -s /bin/bash ops` | ホームディレクトリ付きで作成 |
| `sudo passwd ops` | 対話形式でパスワードを設定 |
| `sudo usermod -c 'Operations' ops` | コメント欄を更新 |
| `sudo usermod -s /bin/bash ops` | ログインシェルを変更 |

## パスワードのロック

| コマンド | 用途 |
| --- | --- |
| `sudo passwd -l ops` | パスワードをロック。SSH公開鍵など別の認証手段は残り得る |
| `sudo passwd -u ops` | パスワードのロックを解除 |

[目次](../README.md)
