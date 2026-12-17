# 31｜SSH接続・鍵管理

## 接続と確認

| コマンド | 用途 |
| --- | --- |
| `ssh ops@web01` | 指定ユーザーで接続 |
| `ssh -p 2222 ops@web01` | TCPポートを指定 |
| `ssh -G web01` | 実際に適用されるクライアント設定を表示。接続はしない |
| `ssh -v ops@web01` | 接続処理・認証方式を詳しく表示 |
| `ssh ops@web01 'hostname; uptime'` | 接続先で2コマンドを実行 |

## 鍵の作成と登録

| コマンド | 用途 |
| --- | --- |
| `ssh-keygen -t ed25519 -f ~/.ssh/id_lab` | 新規の鍵ペアを作成。既存鍵は上書きしない |
| `ssh-keygen -lf ~/.ssh/id_lab.pub` | 公開鍵のフィンガープリントを表示 |
| `ssh-copy-id -i ~/.ssh/id_lab.pub ops@web01` | 接続先の自分のアカウントへ公開鍵を登録 |
| `ssh -o IdentitiesOnly=yes -i ~/.ssh/id_lab ops@web01` | 指定した鍵で接続を確認 |

> 接続先に渡すのは `.pub` の公開鍵だけ。FIPSモードではEd25519を使えない。

## ホスト鍵とサーバー設定

| コマンド | 用途 |
| --- | --- |
| `ssh-keygen -F web01` | known_hostsの登録内容を検索 |
| `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | 接続先のコンソールでホスト鍵を照合 |
| `sudo sshd -t` | sshdの設定と鍵の整合性を検査 |
| `sudo sshd -T` | sshdの有効設定を表示 |

[目次](../README.md)
