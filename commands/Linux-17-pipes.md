# 17｜パイプ・リダイレクト・xargs

## 出力と入力

| コマンド | 用途 |
| --- | --- |
| `ls /etc \| head -n 5` | 前のコマンドの標準出力を次に渡す |
| `date > result.txt` | 標準出力でファイルを新規作成・上書き |
| `date >> result.txt` | 末尾に追記 |
| `ls /missing 2> error.log` | 標準エラーだけを保存 |
| `ls /etc /missing > all.log 2>&1` | 標準出力と標準エラーを同じファイルに保存 |
| `wc -l < app.log` | ファイルを標準入力から読み込む |

## 画面表示と保存

| コマンド | 用途 |
| --- | --- |
| `df -h \| tee disk.txt` | 画面に表示しながら上書き保存 |
| `date \| tee -a run.log` | 画面に表示しながら追記 |
| `ls /missing 2>&1 \| tee check.log` | エラーもパイプに渡して保存 |

## 検索結果を引数として渡す

| コマンド | 用途 |
| --- | --- |
| `find . -name '*.log' -type f -print0 \| xargs -0 -r wc -l` | 空白や改行を含むファイル名にも対応。該当なしなら実行しない |
| `printf '%s\n' a b c \| xargs -n 1 echo` | 引数を1個ずつ渡して実行 |

> `>` はコマンド実行前に出力先を空にする。入力と出力に同じファイルを指定しない。

[目次](../README.md)
