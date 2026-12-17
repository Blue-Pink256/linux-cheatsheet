# 49｜コンテナ管理（Podman）

## 一覧と状態

| コマンド | 用途 |
| --- | --- |
| `podman ps` | 現在のユーザーが実行中のコンテナ |
| `podman ps -a` | 停止済みも含む一覧 |
| `podman images` | ローカルイメージ |
| `podman pod ps` | Podの一覧 |
| `podman inspect --format '{{.State.Status}}' web` | webの状態だけを表示 |
| `podman port web` | コンテナの公開ポートとホスト側の対応 |

## ログと負荷

| コマンド | 用途 |
| --- | --- |
| `podman logs --tail 50 web` | 標準出力・標準エラーの直近50行 |
| `podman logs --since 10m -f web` | 直近10分から追跡。終了は `Ctrl+C` |
| `podman stats --no-stream` | CPUやメモリの使用量を1回表示 |
| `podman top web` | コンテナ内のプロセス |
| `podman exec web id` | 稼働中のコンテナ内でidを実行。idが入っている場合 |

## 起動・停止

| コマンド | 用途 |
| --- | --- |
| `podman start web` | 作成済みのコンテナを起動 |
| `podman stop -t 30 web` | 停止を要求。30秒後も動作していれば強制停止 |

> rootlessのコンテナは所有ユーザーで確認。`sudo podman ps` ではrootの管理対象が表示される。

[目次](../README.md)
