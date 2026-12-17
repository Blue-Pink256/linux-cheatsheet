# 障害対応 09｜空き容量があるのに書き込めない

## 失敗したパスを基準に確認

| コマンド | 確認ポイント |
| --- | --- |
| `findmnt -T /srv/app` | 対象のデバイス・種類・ro/rwオプション |
| `df -hT /srv/app` | 対象が載っているファイルシステムの空き |
| `df -i /srv/app` | inode残数とIUse% |
| `sudo quota -s -u ops` | クォータ利用時にopsの使用量と上限 |
| `namei -l /srv/app` | 親ディレクトリを含む権限 |
| `sudo journalctl -k --since '30 min ago'` | I/Oエラーやファイルシステム異常 |

## エラーから切り分ける

| 結果 | 次に確認 |
| --- | --- |
| `No space left on device` | 容量に余裕があればinode残数を確認。小ファイルを大量生成する処理を調査 |
| `Disk quota exceeded` | ユーザー・グループ・プロジェクトの個別上限を照合 |
| `Read-only file system` | 読み取り専用設定とカーネルのI/Oエラーを確認してから復旧方法を判断 |
| `Permission denied` | T11で所有者・ACL・SELinuxを確認 |

**復旧確認**　元の実行ユーザーが対象パスでファイルを作成・更新できるか確認。

[目次](../README.md) · [07 ディスク・ファイルシステム](../commands/Linux-07-storage.md) · [30 マウント・NFS](../commands/Linux-30-mount.md) · [23 権限・所有者・ACL](../commands/Linux-23-permissions.md) · [T10 ファイル削除後もディスクが空かない](Trouble-10-deleted.md) · [T11 Permission deniedで読み書きできない](Trouble-11-permissions.md)
