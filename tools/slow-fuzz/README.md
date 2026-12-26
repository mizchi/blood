# slow-fuzz

Searches for programs the Blood compiler is slow on. It builds random programs from about 80 parts
(statements, expressions, types, ways for functions to call each other), grows them, and keeps the
ones whose time grows faster than their source. Each is then cut down to the parts that matter.

[`diff-fuzz`](../diff-fuzz/) looks for wrong answers; this looks for slow ones.

```sh
cd tools/slow-fuzz
blood build slow_fuzz.main -o /tmp/slow-fuzz
/tmp/slow-fuzz --time 300                     # time `blood check` from an empty store
/tmp/slow-fuzz --op const --time 300          # ... after a constant was edited
/tmp/slow-fuzz --replay .blood/slow-fuzz/check-1/recipe.json   # time a finding again
```

```text
Consts*n
  time grows as size^2.02, mostly in `check/bake`
  n=1  1 KiB  191 ms  116 MiB
  n=208  7 KiB  783 ms  122 MiB
  n=440  15 KiB  2981 ms  138 MiB
  n=912  31 KiB  over 10 s
```

The first line is the recipe: `Alone { Owned*n Return*n }` is one function with `n` owned values and
`n` early returns, `If^n` is `n` levels deep. The directory printed with a finding holds the program
as a package, so `cd` there and run `blood check --self-profile`, and `recipe.json` for `--replay`.
The exit status is `0` when nothing was found, `1` when something was, and `2` when it could not start.

## What it times

| `--op` | Timed command |
|---|---|
| `check` | `blood check` from an empty store |
| `body` | `blood check` after another function body |
| `const` | `blood check` after another value for a constant that the program reads |
| `add` | `blood check` after one more function |
| `error` | `blood check` after a function that the program calls gets a type error |
| `build` | `blood build --dev` after a finished check |

## What counts as slow

Each recipe runs at `n = 1`, at a quarter of `--kib` and at `--kib`. The `n = 1` time is taken off, so
start-up and library loading don't count. A recipe is slow when the rest grows at least as
`size^1.35` and takes 0.25 s or more. Size is bytes of source, not `n`, so nested repeats are judged
fairly. A slow recipe is timed again on its own before it is believed.

That hides what a command costs however small the program is, so the report also lists every `--op`
on the smallest one, and marks an edit that takes longer than a check from an empty store.

Running past `--timeout`, running out of `--memory` and crashing are findings too. A program that is
fine when small and refused when large is listed as a limit.

## How it searches

It starts with every part alone, then tries random mixes; half are changes to the costliest recipes
so far. Anything that contains the parts of an earlier finding is skipped, so a search moves on to the
next cause. Several findings can still share one cause: compare their stages.

Runs use one worker (`BLOOD_JOBS=1`) so that time is work done. The same `--seed` starts the same
search, but what follows depends on timings, so keep `recipe.json` rather than the seed.

## What it has found

Drafts of issues for `anomalyco/blood`, none sent yet. Each has a script that reproduces it and says
which compiler versions it was run on.

- [`blood check` takes about 0.5 s after adding a type or a method, about 10 ms after a body edit](issues/edit-fallback.md)
  (fixed on this fork for edits that bind)
- [`blood check` time grows about cubically with the closures in one function](issues/closures-in-one-function.md)
  (fixed on this fork)
- [`blood check` overflows its stack on a function with many consecutive `for` loops](issues/loops-stack-overflow.md)
- [`blood check` time grows with the square of the length of a chain of constants](issues/constant-chain.md)
- [a large function is refused with `inconsistent access input` and no source location](issues/answer-size-limit.md)
  (fixed upstream after v0.0.22)

[handoff.md](handoff.md) (in Japanese) explains the two compiler fixes made on this fork and how to
continue them on another machine.

## Adding a part

Add it to `Part`, `all_parts` and `place` in `src/recipe.blood` and give it text in `src/render.blood`.
Then `slow-fuzz --parts` compiles every part alone and names any the compiler refuses; run it when the
language changes too.
