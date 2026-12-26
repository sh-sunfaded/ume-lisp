# UmeLisp

[English](README.md) | 日本語

AIに書かせるコードの間違いを、言語の仕組みで減らすためのLispです。静的型付けで、JavaScriptに変換して実行できます。処理系はScala 3で書いています。

```lisp
(type Money (obj (amount : number) (currency : string)))

(defn add-money (a : Money) (b : Money) : (Result Money string)
  (if (= a.currency b.currency)
    (ok (obj (amount (+ a.amount b.amount)) (currency a.currency)))
    (err (str-concat "currency mismatch: " a.currency " vs " b.currency))))

(example (add-money (obj (amount 1) (currency "JPY"))
                    (obj (amount 2) (currency "JPY")))
  => (ok (obj (amount 3) (currency "JPY"))))
```

## 特徴

- **型の抜け道がない**: 関数の型は必ず書きます。`any`、キャスト、`eval` はありません
- **副作用が見える**: 副作用のある関数は `defn!` で定義し、呼び出しにも `!` を付けます
- **場合分けの漏れを検出**: `match` に足りないケースがあるとエラーになります
- **テストを一緒に書ける**: 具体例の `example` と、ランダムな入力で確かめる `prop` があります
- **AIが直しやすいエラー**: エラーは修正案つきのJSONで出ます

## 動かし方

JDK 21以上とsbt 2.x、生成したJavaScriptの実行にNode.jsが必要です。

```sh
git clone https://github.com/sh-sunfaded/ume-lisp
cd ume-lisp
sbt "cli/run check tests/fixtures/money.ume"
sbt "cli/run run tests/fixtures/fact.ume"
```

| コマンド | 内容 |
|---|---|
| `check` | 型などを検査する |
| `run` | 実行する |
| `compile` | JavaScriptに変換する |
| `test` | `example` と `prop` を実行する |
| `fmt` | コードを整形する |
| `repl` | JSONでやり取りする対話モード |

オプションとJSONの形式は[CLIリファレンス](docs/cli.ja.md)にあります。

## 開発

```sh
sbt test
```

- [言語仕様](docs/spec-v0.3.md)
- [実行方式(JavaScript / インタプリタ)](docs/backends.md)

## ライセンス

[Apache-2.0](LICENSE)
