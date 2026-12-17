# 障害対応 02｜SSH公開鍵が拒否される

## 接続元

| コマンド | 確認ポイント |
| --- | --- |
| `ssh -G web01 \| grep -E '^(user\|hostname\|port\|identityfile) '` | 対象ユーザー・宛先・鍵候補 |
| `ssh-keygen -lf ~/.ssh/id_lab.pub` | 登録したい公開鍵のフィンガープリント |
| `ssh -v -o IdentitiesOnly=yes -i ~/.ssh/id_lab ops@web01` | 指定した鍵が提示され、受け入れられたか |

## 接続先の管理コンソール

| コマンド | 確認ポイント |
| --- | --- |
| `getent passwd ops` | アカウントと実際のホームディレクトリ |
| `sudo ssh-keygen -lf /home/ops/.ssh/authorized_keys` | 登録済み公開鍵の指紋と照合 |
| `sudo namei -l /home/ops/.ssh/authorized_keys` | 親ディレクトリを含む所有者と書き込み権限 |
| `sudo ls -ldZ /home/ops/.ssh /home/ops/.ssh/authorized_keys` | SELinuxラベル |
| `sudo journalctl -u sshd --since '10 min ago'` | ログに出た拒否理由 |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| 鍵が提示されない | 接続元の鍵パス・読み取り権限・ssh設定を確認 |
| 指紋が異なる | ユーザーと鍵の登録先を照合。秘密鍵は転送しない |
| `bad ownership or modes` | 対象ユーザーの所有・権限を確認。標準的な目安は `.ssh` が700、`authorized_keys` が600 |
| 鍵の受理後に拒否 | 追加認証、アカウント期限、PAM・SSSDのアクセス方針を確認 |

**復旧確認**　既存セッションを残し、別の端末から指定鍵で新しく接続する。

[目次](../README.md) · [31 SSH接続・鍵管理](../commands/Linux-31-ssh.md) · [23 権限・所有者・ACL](../commands/Linux-23-permissions.md) · [36 SELinux](../commands/Linux-36-selinux.md) · [T20 SSSDがオフラインになりADログインできない](Trouble-20-sssd.md)
