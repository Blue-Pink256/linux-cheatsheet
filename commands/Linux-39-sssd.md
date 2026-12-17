# 39｜Active Directory連携・SSSD

## ドメインとサービス

| コマンド | 用途 |
| --- | --- |
| `realm list` | realmdが認識する参加済みドメインとログイン方針 |
| `systemctl status sssd` | SSSDの稼働状態 |
| `sudo sssctl config-check` | sssd.confと追加設定の検査 |
| `sudo sssctl domain-list` | SSSDで扱うドメイン名 |
| `sudo sssctl domain-status example.com` | Online statusと接続中のサーバー |

## ユーザー検索とアクセス判定

| コマンド | 用途 |
| --- | --- |
| `getent passwd 'ops@example.com'` | NSS経由のユーザー情報 |
| `id 'ops@example.com'` | UID・GID・グループ |
| `sudo sssctl user-show 'ops@example.com'` | SSSDキャッシュの作成・更新・有効期限 |
| `sudo sssctl user-checks -a acct -s sshd 'ops@example.com'` | sshdのPAMアカウント判定。パスワード検証は行わない |

## Kerberosとログ

| コマンド | 用途 |
| --- | --- |
| `klist` | 現在のユーザーのチケットと期限 |
| `sudo klist -k /etc/krb5.keytab` | ホストの登録プリンシパルと鍵バージョン |
| `sudo adcli testjoin` | ADのマシンアカウントと鍵の整合性を試験 |
| `sudo journalctl -u sssd -b -n 50` | SSSDサービスの直近のログ |
| `sudo ls -lt /var/log/sssd/` | ドメイン別ログなどの保存先と更新時刻 |

[目次](../README.md)
