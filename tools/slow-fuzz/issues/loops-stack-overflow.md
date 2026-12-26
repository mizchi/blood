# [compiler] `blood check` overflows its stack on a function with many consecutive `for` loops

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
{ echo 'namespace repro'; echo 'pub fn f(x: u64) -> u64 {'; echo '    let acc: u64 = x'
  for i in $(seq 800); do echo '    for i in 0..3 { acc = acc ^ i }'; done
  echo '    acc'; echo '}'; } > lib.blood
blood check
```

**Command**
```sh
blood check
```

**Expected vs actual**
- Expected: `ok: check`, or a diagnostic that names a limit.
- Actual: exit 139 (frame names are from a build with `--symbols`).

```text
blood crash: SIGSEGV (signal 11) addr=0x7fff8a3c4fd0 (possible stack overflow)
backtrace:
  #0 blood_blood.prove.vb_check_op
  #1 blood_blood.prove.vb_check_or_upgrade
  #2 blood_blood.prove.vb_walk_block
  #3 blood_blood.prove.vb_walk_block
  (the other frames are all vb_walk_block and vb_walk_joined)
```

The loops are side by side, not nested. With the default 8 MiB stack, the crash starts at:

| Compiler | Passes | Crashes |
|---|---|---|
| v0.0.22 | 518 | 525 |
| `6474290` | 625 | 631 |
| `4d71b37` | 731 | 737 |
| `fa723df8` | 696 | 700 |
| `d1e1043b` | 673 | 677 |

With `ulimit -s 65536`, `4d71b37` accepts the 737-loop program.

I only expect this in generated code. The most `for` loops I found in one function of this repository is 96.

**Likely cause**
`vb_walk_block` and `vb_walk_joined` (`compiler/prove/domain/walk.blood`) call each other down the dominator tree. Each loop's exit is dominated by the loop before it, so the depth grows with the number of loops. An explicit work list would remove the limit (not tried).

**Kind**
- Compiler crash or hang

Found with a generator that looks for programs the compiler is slow on, and written up with Claude Code.
