# [compiler] a large function is refused with `inconsistent access input` and no source location

> Draft of an issue for `anomalyco/blood`. Not sent, and no longer needed: `46cd1735` (#4616) raised the limit,
> and `fa723df8` checks 1,500 closures and builds 1,856 `try` blocks (with a larger stack, see
> [loops-stack-overflow.md](loops-stack-overflow.md)). Kept as a record of the released v0.0.22.

**Version**
- `blood 0.0.22 (#22a8a91f, store vintage #97d9c993)` (release)
- also a compiler built from `4d71b37700aabdc30673095a60d5ac6c04e6a92e`

**Platform**
Linux x86_64, 4 vCPU, 16 GB

**Minimal reproduction**
```sh
mkdir -p repro && cd repro
echo 'Package { name: "repro" }' > package.blood
for n in 1100 1200; do
    { echo 'namespace repro'
      echo 'pub fn apply(x: u64, f: (u64) -> u64) -> u64 { f(x) }'
      echo 'pub fn f(x: u64) -> u64 {'; echo '    let acc: u64 = x'
      for i in $(seq $n); do echo "    acc = apply(acc) { v => v ^ $i }"; done
      echo '    acc'; echo '}'; } > lib.blood
    echo "n=$n"; blood --db "db-$n" check
done
```

**Command**
`blood check`, as above.

**Expected vs actual**
- Expected: `ok: check` for both, or a diagnostic that names the function and the limit.
- Actual: 1,100 closures pass. 1,200 fail with exit 2, on both compilers:

```text
error: inconsistent access input for 7:2
```

The limit is between 1,162 and 1,168 closures for this program. `blood build --dev` does the same on `4d71b37`
for a function with 1,856 `try` blocks in a row (928 build), with `inconsistent instance input for 8:11`.

I only expect these sizes in generated code. The most closures I found in one function of this repository is
about 44.

**Cause**
The compiler stores what it knows about a function and reads it back with `decode_answer`
(`compiler/query/schema.blood`). That uses `blood_core.unpacked` (`pkg/core/identity.blood`), which refuses
anything over 16 MiB. The writer has no such limit, so the refusal looks like a damaged store.

With `decode_answer` allowed 512 MiB instead, 1,500 closures check and the 1,856 `try` blocks build.

The record seems to grow with the square of the closures: reading it took 14 times the instructions for 400
as for 100. I did not trace what each closure repeats.

Ways out, best first; only the last was tried, as an experiment:
1. Store less per closure.
2. Say which function is too large, and that this is a limit.
3. Raise the limit. It guards every record `decode_answer` reads, so this needs care.

**Kind**
- Rejected code that should be accepted, or a misleading diagnostic

Found with a generator that looks for programs the compiler is slow on, and written up with Claude Code.
