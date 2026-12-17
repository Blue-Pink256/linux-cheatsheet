# 09｜サービス管理（systemctl）

## 稼働状態と自動起動（例はApache HTTP Server）

| コマンド | 表示内容 |
| --- | --- |
| `systemctl status httpd` | 現在の状態・メインPID・直近のログ |
| `systemctl is-active httpd` | 今動いているか（`active` など） |
| `systemctl is-enabled httpd` | 自動起動が有効か（`enabled` など） |
| `systemctl list-units --type=service --state=running` | 稼働中のサービス一覧 |
| `systemctl --failed --type=service` | 失敗状態のサービス一覧 |
| `systemctl list-unit-files --type=service` | サービスのユニットファイルと有効化状態 |
| `systemctl cat httpd` | ユニットファイルと追加設定の内容 |

## 起動・停止・再読み込み

| コマンド | 操作 |
| --- | --- |
| `sudo systemctl start httpd` | 今すぐ起動 |
| `sudo systemctl stop httpd` | 今すぐ停止 |
| `sudo systemctl restart httpd` | 停止してから起動。停止中なら起動 |
| `sudo systemctl reload httpd` | サービスの設定を再読み込み（対応サービスのみ） |
| `sudo systemctl daemon-reload` | ユニットファイル変更後にsystemdの設定を再読み込み |

## 自動起動の変更

| コマンド | 効果 |
| --- | --- |
| `sudo systemctl enable httpd` | 自動起動を有効化。現在の稼働状態は変わらない |
| `sudo systemctl disable httpd` | 自動起動を無効化。現在の稼働状態は変わらない |
| `sudo systemctl enable --now httpd` | 自動起動を有効化し、今すぐ起動 |

[目次](../README.md) · [T17 systemdのサービスが起動しない](../trouble/Trouble-17-systemd.md)
