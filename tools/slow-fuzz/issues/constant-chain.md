# [compiler] `blood check` time grows with the square of the length of a chain of constants

> Draft of an issue for `anomalyco/blood`. Not sent.

**Version**
- `blood 0.0.22 (#22a8a91f, store vintage #97d9c993)` (release)
- also a compiler built from `4d71b37700aabdc30673095a60d5ac6c04e6a92e`
- and from `d1e1043b8e17b0bd73c61774de9de064403b990e`

**Platform**
Linux x86_64, 4 vCPU, 16 GB

**Minimal reproduction**
```sh
mkdir -p repro && cd repro
echo 'Package { name: "repro" }' > package.blood
for n in 100 200 400 800; do
    { echo 'namespace repro'; echo 'pub const C0: u64 = 1'
      for i in $(seq 1 $n); do echo "pub const C$i: u64 = C$((i - 1)) + 1"; done; } > lib.blood
    echo "n=$n"; time blood --db "db-$n" check
done
```

**Command**
`blood check`, as above.

**Expected vs actual**
- Expected: time grows with the number of constants. When each constant reads `C0` instead of the one before it, 800 of them take 0.33 s.
- Actual:

| Constants in the chain | `d1e1043b` (median of 3) | `4d71b37` (median of 3) | v0.0.22 (one run) |
|---|---|---|---|
| 100 | 0.35 s | 0.34 s | 0.31 s |
| 200 | 0.68 s | 0.62 s | 0.52 s |
| 400 | 1.8 s | 2.0 s | 1.7 s |
| 800 | 6.7 s | 7.0 s | 6.5 s |

Chains like this turn up when offsets or ids are each defined from the previous one. I found only about 17 such constants in this repository, so it costs nothing there today.

**Likely cause**
`bake_walk` (`compiler/query/stage_inst.blood`) builds a cone for each constant that holds every constant it reads, directly or not. `bake_deps` then goes through that whole list. The n-th constant in a chain costs n steps, even though each earlier one is already baked. With 100 constants, callgrind on `6474290` (same code there) put 74% of all instructions under `stage_bake`; `bake_walk`, which it calls, had 50% of all.

Stopping the walk at a constant that is already baked should make it linear (not tried).

**Kind**
- Slow compile

Found with a generator that looks for programs the compiler is slow on, and written up with Claude Code.
