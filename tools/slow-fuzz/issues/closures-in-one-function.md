# [compiler] `blood check` time grows about cubically with the closures in one function

> Draft of an issue for `anomalyco/blood`. Not sent. This fork has the fix for the slowdown, not for the
> error under "Also seen".

**Version**
- `blood 0.0.22 (#22a8a91f, store vintage #97d9c993)` (release)
- also a compiler built from `4d71b37700aabdc30673095a60d5ac6c04e6a92e`

**Platform**
Linux x86_64, 4 vCPU, 16 GB

**Minimal reproduction**
```sh
mkdir -p repro && cd repro
echo 'Package { name: "repro" }' > package.blood
for n in 200 400 800; do
    { echo 'namespace repro'
      echo 'pub fn apply(x: u64, f: (u64) -> u64) -> u64 { f(x) }'
      echo 'pub fn f(x: u64) -> u64 {'; echo '    let acc: u64 = x'
      for i in $(seq $n); do echo "    acc = apply(acc) { v => v ^ $i }"; done
      echo '    acc'; echo '}'; } > lib.blood
    echo "n=$n"; time blood --db "db-$n" check
done
```

**Command**
`blood check`, as above.

**Expected vs actual**
- Expected: time grows roughly with the number of closures. The same 800 closures spread over 80 functions take 0.25 s.
- Actual (median of 3):

| Closures in one function | `4d71b37` | `4d71b37` with the change below | v0.0.22 (one run) |
|---|---|---|---|
| 200 | 0.37 s | 0.28 s | 0.40 s |
| 400 | 1.19 s | 0.49 s | 1.21 s |
| 800 | 10.9 s | 1.12 s | 8.8 s |

I only expect these sizes in generated code. The most closures I found in one function of this repository is about 44.

**Cause**
`build_callee_oracle_in_caps` (`compiler/own/sig/oracle.blood`) runs once per closure and starts with:

```blood
let cl_tbl = if g.closures.rows.len() != 0 { g } else { owner }
```

This copies the enclosing function's whole `Cfg` each time. With 200 closures, callgrind on `6474290` (same code there) counted 200 copies and 200 drops of `Cfg`, 63% of all instructions.

Passing `g` or `owner` straight to `build_callee_oracle_rec` in the two branches, with no `let`, gives the middle column. With it, the 1,190 tests that `blood test compiler/own/` picks pass. I ran no other tests.

**Also seen**
From about 1,165 closures in one function, the same program is refused with no source location, on both compilers:

```text
error: inconsistent access input for 7:2
```

The function's stored answer outgrows the 16 MiB that `blood_core.unpacked` (`pkg/core/identity.blood`)
reads. With `decode_answer` (`compiler/query/schema.blood`) allowed 512 MiB, 1,500 closures pass. The
answer seems to grow with the square of the closures: reading it took 14 times the instructions for 400
as for 100. A smaller answer would be the better fix (not tried).

**Kind**
- Slow compile
- Rejected code that should be accepted, or a misleading diagnostic

Found with a generator that looks for programs the compiler is slow on, and written up with Claude Code.
