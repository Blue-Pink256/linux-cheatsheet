# 50｜SSH作業の継続（tmux）

## 作業セッション

| コマンド | 用途 |
| --- | --- |
| `tmux new-session -s work` | workという名前で新規作成 |
| `tmux list-sessions` | セッション一覧 |
| `tmux attach-session -t work` | 既存のworkに接続 |
| `tmux new-session -A -s work` | workがあれば再接続、なければ新規作成 |
| `tmux list-windows -t work` | work内のウィンドウ一覧 |

## tmux内の操作

| Ctrl+b を押して離した後のキー | 動作 |
| --- | --- |
| `d` | 処理を残してセッションから離れる |
| `c` | 新しいウィンドウ |
| `n / p` | 次／前のウィンドウ |
| `,` | ウィンドウ名を変更 |
| `%` | 左右に分割 |
| `"` | 上下に分割 |
| `矢印キー` | 隣のペインへ移動 |
| `[` | コピーモードで履歴を確認。`q` で戻る |

## 再接続の流れ

| 操作 | 結果 |
| --- | --- |
| `Ctrl+b → d` | 接続を外して元のシェルへ |
| `ssh ops@web01` | 同じサーバー・同じユーザーで再ログイン |
| `tmux attach-session -t work` | 残っている作業画面に戻る |

> サーバー再起動やtmuxサーバーの終了でセッションは失われる。

[目次](../README.md) · [31 SSH接続・鍵管理](Linux-31-ssh.md)
