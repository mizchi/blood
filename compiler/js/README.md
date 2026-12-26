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

## Limits

- 64-bit arithmetic beyond 2^53 goes through BigInt, so hashing (and so `Map`) is slow.
- NaN keeps neither its sign nor its payload. Capacities and allocation counts are not modelled.
- Missing: `f16`, unions, raw `rt_*` memory (so `Shared`, `Mutex` boxes), threads, tasks, files, C calls.
- `js_body` replaces a few std functions by name; each must match its std contract.
