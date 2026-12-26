# UmeLisp

English | [日本語](README.ja.md)

A Lisp designed so that the language itself catches mistakes in AI-written code. It is statically typed and compiles to JavaScript. The implementation is written in Scala 3.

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

## Features

- **No way around the types**: function signatures are required, and there is no `any`, cast or `eval`
- **Visible side effects**: effectful functions are defined with `defn!` and called with a trailing `!`
- **Missing cases are errors**: `match` must cover every case
- **Tests live with the code**: `example` checks concrete cases and `prop` checks random inputs
- **Errors an AI can act on**: diagnostics are JSON with suggested fixes

## Running it

You need JDK 21 or later and sbt 2.x, plus Node.js to run the generated JavaScript.

```sh
git clone https://github.com/sh-sunfaded/ume-lisp
cd ume-lisp
sbt "cli/run check tests/fixtures/money.ume"
sbt "cli/run run tests/fixtures/fact.ume"
```

| Command | What it does |
|---|---|
| `check` | Check types and more |
| `run` | Run a program |
| `compile` | Compile to JavaScript |
| `test` | Run `example` and `prop` tests |
| `fmt` | Format code |
| `repl` | Interactive mode that speaks JSON |

Options and JSON formats are in the [CLI reference](docs/cli.md).

## Development

```sh
sbt test
```

- [Language specification](docs/spec-v0.3.md)
- [Backends (JavaScript / interpreter)](docs/backends.md)

## License

[Apache-2.0](LICENSE)
