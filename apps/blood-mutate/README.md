# blood-mutate

Mutation testing for Blood. It changes the code one spot at a time, runs the tests that reach the
change, and names every change no test noticed: a line that runs under test but isn't checked by it.

```sh
blood build blood_mutate.main -o blood-mutate
blood-mutate --since main          # only the lines this branch changed
blood-mutate src/parse.blood       # one file or directory
blood-mutate --limit 50 src        # 50 mutants spread evenly over src
```

```text
calc.blood:5:35: replace `>=` with `>`
  - pub fn is_big(x: u64) -> bool { x >= 100 && x != 500 }
  + pub fn is_big(x: u64) -> bool { x > 100 && x != 500 }
  still passing: m.big
12 of 20 mutants noticed (60%), 8 missed
```

Here no test calls `is_big(100)`. The exit status is `0` when every mutant was noticed, `1` when
some were not, and `2` when the run could not start, as when the unchanged tests fail.

## What it changes

| Kind | Change |
|---|---|
| `Comparison` | `<` and `<=`, `>` and `>=`, `==` and `!=` trade places |
| `Arithmetic`, `Bitwise` | `+` and `-`, `*` and `/`, `&` and `\|`, `<<` and `>>`, `+=` and `-=`; `%` becomes `*` |
| `Logic`, `Boolean` | `&&` and `\|\|`, `true` and `false`; `!` is dropped |
| `Integer` | `0` and `1` trade places; any other `n` becomes `n + 1` |
| `Condition` | `if ready(x) {` becomes `if !(ready(x)) {` when nothing sharper applies |
| `Call` | a line that is one whole call, such as `out.push(x)`, is removed |

It leaves alone strings, comments, tests, attributes, `assert`, `requires`, `ensures` and rows of
number tables. Changes are made to the source text, so a binary operator needs a space on each side.

## What it reports

| Outcome | Meaning |
|---|---|
| `Killed`, `TimedOut` | a test failed, crashed or ran past `--timeout`: noticed |
| `Survived` | tests ran the changed code and passed: missed |
| `Unreached` | no test reaches the changed code: missed |
| `Rejected` | the compiler refused the change; counted in neither |

`--json` writes every mutant with its outcome and tests. Some survivors change nothing a test could
see (`a < b` where `a == b` was already handled), so read the list instead of chasing 100%.

## How it runs

The workspace is copied to `.blood/mutate/`, which keeps its own store (rebuilt when the compiler
changes), and mutants are written only there. Your files are never modified, and an interrupted run repairs its copy the next time. Each
mutant first meets the tests beside its file, then, if they all pass, every test that reaches it.
`blood test` reports a digest of what each test depends on, and that digest changes only when the
mutant is among it. This is how a survivor is told from code no test reaches.

Mutants run one after another. A noticed one costs about what `blood test` costs after a one-line
edit; a missed one costs more, because every test that reaches it is asked. Start with `--since` or
`--limit` in a large workspace. The copy takes as much disk as the sources
and a second store.
