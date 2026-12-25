# [compiler] `blood check` takes 0.5 to 0.7 s after adding a function or changing a constant, about 10 ms after a body edit

> Draft of an issue for `anomalyco/blood`. Not sent. Fixed on this fork, except where noted at the end.

**Version**
- `blood 0.0.22 (#22a8a91f, store vintage #97d9c993)` (release)
- also a compiler built from `4d71b37700aabdc30673095a60d5ac6c04e6a92e`

**Platform**
Linux x86_64, 4 vCPU, 16 GB

**Minimal reproduction**
```sh
mkdir -p repro && cd repro
echo 'Package { name: "repro" }' > package.blood
cat > lib.blood <<'END'
namespace repro

pub const SEED: u64 = 5
pub fn step(x: u64) -> u64 { x ^ SEED }
pub fn main() -> () { }
END
blood check --self-profile                                    # empty store
sed -i 's/x ^ SEED }/x ^ SEED ^ 1 }/' lib.blood
blood check --self-profile                                    # function body
sed -i 's/= 5$/= 6/' lib.blood
blood check --self-profile                                    # constant
echo 'pub fn extra() -> u64 { 1 }' >> lib.blood
blood check --self-profile                                    # one more function
```

**Command**
`blood check --self-profile`, as above.

**Expected vs actual**
- Expected: in a project of five lines, adding a function or changing a constant costs about the same as changing a function body, or at most as much as a check from an empty store.
- Actual (`wall`, median of 3):

| Edit | `4d71b37` | v0.0.22 |
|---|---|---|
| none, empty store | 185 ms | 160 ms |
| function body | 12 ms | 11 ms |
| constant | 597 ms | 521 ms |
| one more function | 598 ms | 541 ms |

The last two print a `fallback_full_stage` row of about 260 to 380 ms, which the first two don't have. Adding a struct field and adding a test do the same. On a package of about 1,700 lines (`6474290`), a body edit took 32 ms, a constant 981 ms and a new function 797 ms.

**Cause**
- `checkout_edit` (`compiler/drive/session/edit.blood`) only takes body edits of functions and tests. A new declaration sets `PendingDecl`, any other changed one sets `NonFnEdit`, and both return `.None`. The tests assert this, so I take the fallback itself to be intended. This issue is about what it costs.
- `QueryStd.overlay` (`compiler/drive/std_sysroot/model.blood`) returned `.None` as soon as the store's generation was not 0. So a store that already had content couldn't use the sealed standard library, and the fallback parsed and bound all of `std` again. That is why it was slower than starting from nothing.

**What this fork changed**
The overlay now also serves a store that already has content. It first compares the store with the sealed library it was built on. If every library row is untouched, only the project's own files are bound again, against the sealed names. If not, the complete import runs as before.

Same steps as above, on this fork (median of 3):

| Edit | Before | After |
|---|---|---|
| none, empty store | 178 ms | 185 ms |
| function body | 15 ms | 11 ms |
| constant | 632 ms | 74 ms |
| one more function | 741 ms | 79 ms |

In `tools/slow-fuzz` (about 1,700 lines), a constant went from 738 to 149 ms and a new function from 630 to 128 ms. Peak memory for these went from about 258 to 84 MiB.

I compared 27 kinds of edit with the complete import (`BLOOD_STD_SNAPSHOT=0`); 19 of them take the new route. The exit code, the messages, the resulting head and the saved catalog were the same for all 27.

Still on the slow path:
- An edit that leaves an unbound name, a duplicate name or a syntax error, because the complete import reports those (about 0.35 s here).
- `blood check FILE` when the standard library has a file of the same name, such as `lib.blood`. An empty store has the same limit.
- A workspace that contains `std` itself, such as this repository.

**Kind**
- Slow compile (incremental)

Found with a generator that looks for programs the compiler is slow on, and written up with Claude Code.
