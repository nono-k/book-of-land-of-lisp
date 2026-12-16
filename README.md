# book-of-land-of-lisp

[Land of Lisp](http://landoflisp.com/) のコードを章ごとにまとめるリポジトリです。処理系は CLISP を使います。本のサンプルは `socket-server` や `ext:shell` など CLISP の `EXT` パッケージを修飾なしで呼ぶため、SBCL ではそのまま動きません。

ソースは `chapters/章番号/` に置きます。

```text
chapters/  
```

## CLISP

この環境では `/usr/local/bin/clisp`（GNU CLISP 2.49.92、Homebrew）を使います。未導入なら次で入ります。

```bash
brew install clisp
clisp --version
```

起動オプションの `-modern` は付けません。本のコードは大文字・小文字を区別しない伝統的な Common Lisp です。

日本語のコメントを UTF-8 で書く場合は、`~/.clisprc.lisp` に次を置きます。CLISP は起動時にこのファイルを読みます。

```lisp
(setf *default-file-encoding* charset:utf-8)
```

17章の Grand Theft Wumpus は `dot` を呼びます。その章に進むときに Graphviz を入れます。

```bash
brew install graphviz
```

## Cursor で書いて評価する

式はエディタに書き、カーソル位置から CLISP に送って評価します。拡張機能 [moro](https://marketplace.visualstudio.com/items?itemName=juliojimenez.moro)（`juliojimenez.moro`）が CLISP を自動検出します。Alive は SBCL 専用なので使いません。

1. 拡張機能ビューで `moro` を入れる。
2. このリポジトリをフォルダとして開く。
3. `.lisp` ファイルを開いて **Control+Option+R** を押す。統合ターミナルで CLISP が起動する。

キー表の Ctrl / Alt は、macOS では Control / Option です。

| 操作 | キー |
| --- | --- |
| REPL を起動 | Control+Option+R |
| カーソルがあるトップレベル式を評価 | Control+Enter |
| 選択範囲、または直前の式を評価 | Shift+Enter |
| ファイルを読み込む | Control+Option+L |

定義は起動中の CLISP に残ります。関数を直したあと同じキーを押せば、その関数だけ差し替わります。

ウィザードゲームのように `(read-line)` で入力を待つ式は、評価結果をエディタ側で受け取ると入力先がターミナルになりません。ワークスペース設定（`.vscode/settings.json`）で、評価を統合ターミナルの REPL に送ります。

```json
{
  "moro.repl.command": "clisp",
  "moro.repl.evaluateIn": "terminal"
}
```

ゲームの入力は、そのターミナルに文字を打って Enter です。章がひとつのファイルにまとまっているときは Control+Option+L でファイル全体を読み込めます。

### 拡張機能を使わない場合

統合ターミナルで `clisp` を起動し、選択範囲をそのターミナルへ送る組み込みコマンドを使います。`Preferences: Open Keyboard Shortcuts (JSON)` に次を足します。選択がなければ現在行が送られます。閉じた式を選んでから送ってください。

```json
{
  "key": "ctrl+enter",
  "command": "workbench.action.terminal.runSelectedText",
  "when": "editorTextFocus && editorLangId == lisp"
}
```

## グラフを作る

```
<!-- 実行と保存 -->
dot -Tpng chapters/07/test.dot -o chapters/07/img/test.png

<!-- 画像を開く -->
open chapters/07/img/test.png
```