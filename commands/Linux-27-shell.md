# 27｜環境変数・シェル

## 現在の環境

| コマンド | 用途 |
| --- | --- |
| `ps -p $$ -o comm=` | 今のシェルのプロセス名 |
| `printenv SHELL` | 環境変数SHELLの値。通常はログインシェル |
| `compgen -e \| sort` | 環境変数名だけを一覧表示（Bash） |
| `printf '%s\n' "$PATH" \| tr ':' '\n'` | コマンドの検索先を順番に表示 |
| `type -a python3` | 呼び出される候補を確認 |

## 変数と子プロセス

| コマンド | 用途 |
| --- | --- |
| `APP_ENV=dev` | シェル変数を設定 |
| `printf '%s\n' "$APP_ENV"` | 現在の値を表示 |
| `export APP_ENV` | 子プロセスにも値を渡す |
| `env APP_ENV=test printenv APP_ENV` | 今回のコマンドだけ値を変更 |
| `unset APP_ENV` | 変数を解除 |

## エイリアスと設定ファイル

| コマンド | 用途 |
| --- | --- |
| `alias ll='ls -lah'` | 現在のシェルで短縮名を定義 |
| `alias ll` | 定義を確認 |
| `unalias ll` | 短縮名を解除 |
| `bash -n ~/.bashrc` | Bashの構文を確認 |
| `source ~/.bashrc` | 設定ファイルの内容を現在のシェルで実行 |

[目次](../README.md)
