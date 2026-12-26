# [cli] Name the changes to a package that none of its tests notice

> Draft of a feature request for `anomalyco/blood`. Not sent.

**Problem**

`blood test` says whether the tests pass. It doesn't say which lines run under test without being checked by one.

`pkg/semver` at `3f3f5c79` shows the gap. I made 40 one-token changes to it, one at a time, and ran its tests on each with v0.0.23. The tests noticed 25, missed 14, and one didn't compile. Some of the 14 change nothing a test could see. These five do, and all 13 of the package's tests still pass with each of them:

| Change | What goes wrong |
|---|---|
| `req.blood:742` `false` to `true` | `>=1.2.3, <2.0.0, <1.9.0` equals `>=1.2.3, <2.0.0, <1.8.0` |
| `ident.blood:247` `false` to `true` | `1.0.0-a10 < 1.0.0-a9` no longer holds |
| `req.blood:202` `<` to `<=` | parsing `1.2.` crashes with an index out of bounds instead of returning an error |
| `req.blood:291` `&&` to `\|\|` | parsing `>=1.0.0, <2.0.0,` crashes in the same way |
| `error.blood:75` the call is removed | the error text starts with ` in ` and doesn't say what is wrong |

One short test catches each. `pkg/semver` itself is correct.

This has come up before:

- 39 commits on `dev` carry a "Mutation audit" made with a runner that isn't in the repository. The one in `e4e028f1` lists 73 changes to `pkg/semver` that the old and the new tests both missed, still to be sorted. (Its tests were reverted in #5358.)
- #2600 reports missed one-token changes in seven packages, found with an outside tool.

**Proposed behavior**

A command that changes the code one spot at a time, runs the tests that reach it, and names each change they all pass:

```text
$ blood-mutate
calc.blood:3:35: replace `>=` with `>`
  - pub fn is_big(x: u64) -> bool { x >= 100 && x != 500 }
  + pub fn is_big(x: u64) -> bool { x > 100 && x != 500 }
  still passing: m.big
...
2 of 5 mutants noticed (40%), 3 missed
```

- `--since REF` looks only at changed lines, so it fits a pull request. `--limit N` samples a larger package.
- It tells "tests ran this and passed" from "no test reaches this".
- It works on a copy and never edits the sources.
- It reports and adds no tests. The aim is a few missing assertions, not larger suites or a score of 100%.

Blood suits this because `blood test` re-runs only what a change reaches. The 40 changes above took 153 s on 4 vCPUs, about 4 s each.

A working version is a separate app that needs no compiler change: [`apps/blood-mutate`](https://github.com/mizchi/blood/tree/claude/practical-cray-mg79ze/apps/blood-mutate). Whether this belongs in `apps/`, in `blood-dev` or behind a `blood test` flag is your call.

**Alternatives**

- `verify.breaks` checks that a spec fails on a broken model. Someone has to write each broken model, so it doesn't find the lines nobody thought of.
- `--fuzz` and seeded tests vary the input. They don't show that a wrong result would be noticed.
- An outside tool works, but has to be told about Blood's syntax and store.

Found and written up with Claude Code.
