# BIR to JavaScript (experiment)

Writes a linked BIR module as one JavaScript file, with no LLVM. Nothing in `blood build` uses it.

```sh
BLOOD_EMIT_BIR=$PWD/app.bir blood build app.main --emit ir -o ir   # the linked BIR
blood build blood.js.main -o bir-js
bir-js app.bir > app.js && node app.js
```

`BLOOD_EMIT_BIR=PREFIX blood test --engine native FILE` also writes each test batch as
`PREFIX-*.bir` with a `.tests` list; `bir-js X.bir --tests X.tests` makes a program that runs them.

## How values map

| Blood | JavaScript |
|---|---|
| integers up to 32 bits, floats | number |
| `u64`, `i64` | number up to 2^53 - 1, BigInt beyond |
| `str` | string holding one UTF-8 byte per character |
| struct, tuple | object, changed in place: BIR says where a copy is needed |
| enum | its tag when no variant has fields, else `{ $: tag, .. }` |
| array, `buf` | array; a slice is `{ a, o, n }` |
| `simd<T, N>` | array nothing changes in place |
| `mut` parameter | changed in place, or written back through `o0`, `o1`, .. |
| trap | thrown `Trap` |

An operation with no JavaScript is listed on stderr and throws `Gap` when reached. The target is
pruned as `wasm32-wasip1`. `std.perf.steps()` answers 1, which picks std's paths without raw memory.

## How the text stays small

BIR has one instruction per step. Printing each as a statement made the Markdown example 2.6 MB, so
the emitter puts the source's shape back:

- `fold.blood`, `plan.blood`: a value read once waits as text and is written inside its reader,
  unless something in between could change it.
- `slots.blood`: a slot stored once is a `const`, or only another name for its value.
- `shape.blood`: `if`, `switch`, `while`, `&&`, `||` and `? :` from the block graph. A labelled block
  is left only where the graph does not nest.
- `known.blood`: an enum variant nobody makes, or a field or parameter that is always one constant,
  decides branches for the whole program. A program that only asks for HTML loses the ANSI renderer.
- `pack.blood`: functions with equal text are written once, and so is only the runtime that is used.
- A table of numbers is written as a string where that is shorter: the bytes, the steps between
  numbers, or the runs of one number.

The Markdown example is then 410 KB, or 228 KB after terser. Of that, 30 KB is the document it renders.

## Limits

- 64-bit arithmetic beyond 2^53 goes through BigInt, so hashing (and so `Map`) is slow.
- NaN keeps neither its sign nor its payload. Capacities and allocation counts are not modelled.
- Missing: `f16`, unions, raw `rt_*` memory (so `Shared`, `Mutex` boxes), threads, tasks, files, C calls.
- `js_body` replaces a few std functions by name; each must match its std contract.
