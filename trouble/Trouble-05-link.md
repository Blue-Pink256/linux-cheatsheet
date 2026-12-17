# 障害対応 05｜通信が断続的に切れる

## 発生時刻とカウンター

| コマンド | 確認ポイント |
| --- | --- |
| `ip -s link show dev enp0s3` | RX・TXのerrorsとdroppedを障害前後で比較 |
| `ethtool enp0s3` | Link detected・Speed・Duplex |
| `sudo ethtool -S enp0s3 \| grep -Ei 'crc\|drop\|error\|miss'` | ドライバー固有のエラー増加 |
| `sudo journalctl -k --since '30 min ago'` | リンク断・NICリセット・ドライバーの記録 |
| `sudo journalctl -u NetworkManager --since '30 min ago'` | 再接続、プロファイル変更、DHCPイベント |

## Bonding・VLAN使用時

| コマンド | 確認ポイント |
| --- | --- |
| `cat /proc/net/bonding/bond0` | 各NICのMII Status・Link Failure Count・Aggregator ID |
| `ip -d link show type vlan` | VLAN IDと親デバイスの対応 |
| `ip monitor link` | 状態の変化を継続表示。終了は `Ctrl+C` |

## 結果から切り分ける

| 結果 | 次に確認 |
| --- | --- |
| CRCが増える | 物理NICならケーブル・光モジュール・対向ポートのエラーを照合 |
| リンク断と同時刻に切れる | スイッチ側のリンク履歴、仮想環境ならホストと仮想NICの履歴を確認 |
| LACPで一部だけ不安定 | 集約に参加したNICとスイッチ側のポートチャネル・VLAN許可設定を照合 |
| リンクは安定、dropだけ増える | NICキュー、CPU負荷、受信処理の詰まりを確認 |

**復旧確認**　同じ負荷をかけた時間帯にリンク断の再発とエラーカウンターの増加がないか確認。

[目次](../README.md) · [02 ネットワーク確認（ip）](../commands/Linux-02-ip.md) · [38 Bonding・VLAN・NIC](../commands/Linux-38-nic.md) · [40 性能分析・プロセス調査](../commands/Linux-40-performance.md)
