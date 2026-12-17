# 36｜SELinux

## 動作モードとラベル

| コマンド | 用途 |
| --- | --- |
| `getenforce` | Enforcing・Permissive・Disabledを確認 |
| `sestatus` | ポリシーと現在のモード、設定ファイルのモード |
| `ls -ldZ /var/www/html` | ディレクトリのSELinuxコンテキスト |
| `ps -eZ \| grep httpd` | httpdプロセスのコンテキスト |
| `matchpathcon /var/www/html/index.html` | ポリシー上の既定ラベル |
| `getsebool httpd_can_network_connect` | httpdの外向きネットワーク接続に関する設定 |

## 拒否ログと差分

| コマンド | 用途 |
| --- | --- |
| `sudo ausearch -m AVC,USER_AVC -ts recent -i` | 最近の拒否記録を読みやすい形式で表示 |
| `sudo restorecon -nRv /srv/www` | 既定ラベルとの差分を変更せずに表示 |
| `sudo semanage fcontext -l -C` | ローカルで追加・変更したラベル規則 |

## 独自の公開ディレクトリに読み取り用ラベルを設定する例

| コマンド | 用途 |
| --- | --- |
| `sudo semanage fcontext -a -t httpd_sys_content_t '/srv/www(/.*)?'` | 新しいパス規則を登録。既存規則の変更は `-m` |
| `sudo restorecon -nRv /srv/www` | 適用予定の差分を確認 |
| `sudo restorecon -Rv /srv/www` | 確認した規則をファイルに反映 |
| `ls -ldZ /srv/www` | 反映後のタイプを確認 |

[目次](../README.md)
