# UmeLisp CLI リファレンス

[English](cli.md) | 日本語

概要は [README](../README.ja.md) にあります。

## 使い方

サブコマンドは `check` / `compile` / `run` / `test` / `fmt` / `repl` です。深い再帰のため JVM は `-Xss512m` で動かします（`sbt run` では設定済み。`Main` は 512 MiB スタックのスレッド上で処理を実行します）。直接起動する場合は `java -Xss512m -cp <クラスパス> lists.cli.Main ...`。

```bash
sbt "cli/run check tests/fixtures/money.ume"
sbt "cli/run compile tests/fixtures/money.ume tests/fixtures/cart.ume --out out"
sbt "cli/run run --backend mock tests/fixtures/fact.ume"
sbt "cli/run run --backend js tests/fixtures/fact.ume"
sbt "cli/run fmt tests/fixtures/money.ume"
sbt "cli/run repl --host mock --seed 0x2A"
```

### check: 診断のみ

`check <files…>` は指定ファイルを型検査し、診断を JSON で stdout に出力します。ファイルは書き出しません。終了コードは、重大度が `error` の診断がなければ 0、あれば 1 です。

### compile: 検査 + バックエンド出力（§10.5）

`compile <files…> [--out dir] [--backend js|mock] [--seed <hex>]`

- 既定値: `--backend js`。`--out` を省略した場合は最初の入力ファイルのあるディレクトリです。
- 診断は `Diagnostic[]` の JSON を stdout に 1 行で出力します（空は `[]`）。終了コードは 0（診断なし）/ 1（診断あり）/ 2（引数不正: 未知の `--backend`、不正な `--seed`）。
- ファイルごとに `<file>.js` と `<file>.js.map`（source map v3）、および `runtime.js` を出力します。生成 JS は Node でそのまま実行できます（example を評価して結果を表示）。

```bash
node --enable-source-maps out/cart.js
```

- `--seed` は prop のシードとして生成 JS に埋め込まれます。表記は `0x` に続く1〜16桁の16進数です。

### test: example / prop を実行 (§10.5)

`test <file.ume> [--seed <hex>]` は、example と全 prop をインタプリタで評価し、応答を1行1JSONで出します。失敗があれば終了コード1です。

### run: コンパイルして実行

`run [--backend js|mock] <files…>`（既定: `js`）。対象ファイルを import 先も含めて一時ディレクトリへコンパイルし実行します。`mock` はインタプリタ上、`js` は Node 上で実行し、プログラムの stdout を表示します。

### 診断の JSON 形式（§9）

```json
[
  {
    "kind": "type-mismatch",
    "severity": "error",
    "span": { "file": "test.ume", "start": 20, "end": 28, "line": 1, "col": 21 },
    "message": "型が一致しません: 期待 number、実際 (Result string ?2)",
    "data": { "expected": "number", "actual": "(Result string ?2)", "path": "(defn f).body" },
    "fix": { "op": "replace", "path": "(defn f).body", "template": "number" }
  }
]
```

- `kind`（kebab-case）: `parse-error`, `type-mismatch`, `unbound-symbol`, `non-exhaustive`, `redundant-arm`, `effect-violation`, `name-convention`, `module-cycle`, `import-not-found` など
- `span`: `start`/`end` は UTF-8 バイト位置、`line`/`col` は 1 始まり
- `data`: kind ごとの詳細（`expected`/`actual`、網羅性検査なら `missing` パターン、AST パスなど）
- `fix`: 自動修正パッチ。`op` は `replace` / `insert` / `delete`、`path` は §10.2 の AST パス

### fmt: 決定的フォーマット（in-place、§10.3）

`fmt <files…> [--check]`。インデントは 2 スペース、コメントは保持され、冪等です。診断のあるファイルは変更せず、診断を JSON で出力して終了コード 1 を返します。`--check` はファイルを書き換えず、未整形のファイルを報告します。

### repl: JSON Lines REPL（§10.1）

`repl [--host none|mock] [--seed <hex>]`（既定: `--host none`、固定の既定シード）。stdin から 1 行 1 JSON のリクエストを受け、stdout に 1 行 1 JSON で応答します（`quit` のみ応答なしで終了）。

```json
{"id": 1, "op": "eval", "src": "(defn add (a : number) (b : number) : number (+ a b))"}
{"id": 2, "op": "test"}
{"id": 3, "op": "prop", "name": "add-money commutative", "seed": "0x2A"}
{"id": 4, "op": "reload", "file": "./tests/fixtures/cart.ume"}
{"id": 5, "op": "type-of", "src": "add"}
{"id": 6, "op": "host-log"}
{"id": 7, "op": "quit"}
```

- `eval`: 定義を追加し、定義名と型を返します（診断があれば `ok: false` と `errors`）
- `test`: ロード済みの全 `example` を評価します
- `prop`: prop を評価し、反例と縮小結果・シードを返します
- `reload`: ファイルを再読み込みします
- `type-of`: 式の型を返します
- `host-log`: `--host mock` で記録されたエフェクト呼び出しを返します
