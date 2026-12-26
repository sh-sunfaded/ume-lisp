# UmeLisp CLI reference

English | [日本語](cli.ja.md)

See the [README](../README.md) for an overview.

## Usage

Subcommands are `check` / `compile` / `run` / `test` / `fmt` / `repl`. Because of deep recursion, the JVM runs with `-Xss512m` (preconfigured for `sbt run`; `Main` also executes its logic on a thread with a 512 MiB stack). To launch directly: `java -Xss512m -cp <classpath> lists.cli.Main ...`.

```bash
sbt "cli/run check tests/fixtures/money.ume"
sbt "cli/run compile tests/fixtures/money.ume tests/fixtures/cart.ume --out out"
sbt "cli/run run --backend mock tests/fixtures/fact.ume"
sbt "cli/run run --backend js tests/fixtures/fact.ume"
sbt "cli/run fmt tests/fixtures/money.ume"
sbt "cli/run repl --host mock --seed 0x2A"
```

### check: diagnostics only

`check <files…>` type-checks the given files and prints diagnostics as JSON to stdout. No files are written. The exit code is 0 when no error-severity diagnostic exists, 1 otherwise.

### compile: checks + backend output (§10.5)

`compile <files…> [--out dir] [--backend js|mock] [--seed <hex>]`

- Defaults: `--backend js`; `--out` defaults to the directory of the first input file.
- Diagnostics are printed to stdout as one-line JSON `Diagnostic[]` (`[]` when empty). Exit codes: 0 (no diagnostics) / 1 (diagnostics present) / 2 (bad arguments: unknown `--backend`, invalid `--seed`).
- Writes `<file>.js` and `<file>.js.map` (source map v3) per file, plus `runtime.js`. The generated JS runs as-is on Node (it evaluates the examples and prints the results).

```bash
node --enable-source-maps out/cart.js
```

- `--seed` is embedded in the generated JS as the prop seed. Use `0x` followed by 1-16 hexadecimal digits.

### test: run examples and props (§10.5)

`test <file.ume> [--seed <hex>]` evaluates all examples and props on the interpreter and prints one JSON response per line. It exits with code 1 if any test fails.

### run: compile and execute

`run [--backend js|mock] <files…>` (default: `js`). Compiles the files together with their imports into a temporary directory and executes them: on the interpreter for `mock`, on Node for `js`. The program's stdout is printed.

### Diagnostic JSON format (§9)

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

- `kind` (kebab-case): `parse-error`, `type-mismatch`, `unbound-symbol`, `non-exhaustive`, `redundant-arm`, `effect-violation`, `name-convention`, `module-cycle`, `import-not-found`, etc.
- `span`: `start`/`end` are UTF-8 byte positions; `line`/`col` are 1-based
- `data`: per-kind details (`expected`/`actual`, `missing` patterns for exhaustiveness checking, AST paths, etc.)
- `fix`: auto-fix patch. `op` is `replace` / `insert` / `delete`, `path` is the §10.2 AST path

### fmt: deterministic formatting (in-place, §10.3)

`fmt <files…> [--check]`. Two-space indent, comments preserved, idempotent. Files with diagnostics are left unchanged; diagnostics are printed as JSON and the exit code is 1. `--check` leaves files unchanged and reports unformatted files.

### repl: JSON Lines REPL (§10.1)

`repl [--host none|mock] [--seed <hex>]` (defaults: `--host none`, fixed default seed). Receives one JSON request per line on stdin and answers one JSON per line on stdout (`quit` exits without a response).

```json
{"id": 1, "op": "eval", "src": "(defn add (a : number) (b : number) : number (+ a b))"}
{"id": 2, "op": "test"}
{"id": 3, "op": "prop", "name": "add-money commutative", "seed": "0x2A"}
{"id": 4, "op": "reload", "file": "./tests/fixtures/cart.ume"}
{"id": 5, "op": "type-of", "src": "add"}
{"id": 6, "op": "host-log"}
{"id": 7, "op": "quit"}
```

- `eval`: adds definitions and returns definition names and types (if there are diagnostics, `ok: false` and `errors`)
- `test`: evaluates all loaded `example`s
- `prop`: evaluates a prop and returns counterexamples, shrink results, and seed
- `reload`: reloads a file
- `type-of`: returns the type of an expression
- `host-log`: returns effect calls recorded with `--host mock`
