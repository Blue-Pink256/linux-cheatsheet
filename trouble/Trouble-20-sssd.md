# 障害対応 20｜SSSDがオフラインになりADログインできない

## SSSDとユーザーの状態

| コマンド | 確認ポイント |
| --- | --- |
| `systemctl status sssd` | サービス起動失敗か、起動中のドメイン障害か |
| `sudo sssctl config-check` | 設定ファイルの検査 |
| `sudo sssctl domain-list` | 調査するドメイン名 |
| `sudo sssctl domain-status example.com` | Online status・Active servers |
| `id 'ops@example.com'` | UID・グループ取得。キャッシュで成功する場合あり |
| `sudo sssctl user-checks -a acct -s sshd 'ops@example.com'` | SSHのPAMアカウント段階での許可・拒否 |

## AD・DNS・時刻

| コマンド | 確認ポイント |
| --- | --- |
| `dig +short SRV _ldap._tcp.dc._msdcs.example.com` | ADドメインコントローラー候補をDNSから取得 |
| `chronyc tracking` | Kerberosに影響する時刻差と同期状態 |
| `sudo adcli testjoin` | マシンアカウントとローカルの鍵の整合性 |
| `sudo tail -n 60 /var/log/sssd/sssd_example.com.log` | 対象ドメインのDNS・LDAP・Kerberosエラー |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| SRVが空、または名前解決エラー | AD用DNSへの問い合わせ経路とドメイン名を確認 |
| DCは引けるがオフライン | 選択されたDCへの経路、必要な通信、時刻差、同時刻のドメインログを照合 |
| オンラインでid成功、acct拒否 | アクセスプロバイダー・GPO・PAM・対象ユーザーの制限を確認 |
| testjoin失敗 | DNS・DC到達性・時刻を確認した上で、AD側のコンピューターアカウントとkeytabを照合 |

> 調査前にキャッシュを削除すると、オフライン認証に必要な情報を失うおそれがある。

**復旧確認**　ドメインがOnlineに戻った状態で、対象ユーザーの新規ログインを確認。

[目次](../README.md) · [39 Active Directory連携・SSSD](../commands/Linux-39-sssd.md) · [33 DNS・名前解決](../commands/Linux-33-dns.md) · [25 時刻同期（chrony・PTP）](../commands/Linux-25-time.md)
