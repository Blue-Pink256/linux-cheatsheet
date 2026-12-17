# 障害対応 19｜時刻がずれる・chronyが同期しない

## 現在の同期状態

| コマンド | 確認ポイント |
| --- | --- |
| `date -u` | UTC時刻。タイムゾーンの表示差と区別 |
| `timedatectl` | タイムゾーンと同期状態 |
| `systemctl status chronyd` | 稼働状態と起動時エラー |
| `chronyc tracking` | Reference ID・System time・Leap status |
| `chronyc sources -v` | 選択中の `*`、Reach、LastRx、直近の差 |
| `chronyc activity` | オンライン・オフライン・名前解決待ちの数 |
| `sudo journalctl -u chronyd --since '1 hour ago'` | ソース切り替え・同期喪失・名前解決失敗 |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| UTCは合うが現地時刻が違う | タイムゾーンの設定を確認 |
| 継続して `Reach 0` | 名前解決、同期元、UDP 123番とその戻り通信を確認 |
| Reachは増えるが `?` が続く | 起動直後のサンプル不足、上位NTPの同期状態、選択条件を確認 |
| `*` があるのに時刻差が大きい | System timeの推移と仮想基盤・他の同期サービスによる時刻補正を確認 |

> 稼働中の急な時刻変更はジョブや認証に影響する。補正前に影響範囲を確認。

**復旧確認**　`chronyc sources -v` の選択元と `tracking` の時刻差が安定したか確認。

[目次](../README.md) · [25 時刻同期（chrony・PTP）](../commands/Linux-25-time.md) · [33 DNS・名前解決](../commands/Linux-33-dns.md) · [34 パケット確認（tcpdump）](../commands/Linux-34-tcpdump.md)
