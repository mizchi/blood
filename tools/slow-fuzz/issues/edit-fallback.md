# [compiler] `blood check` takes about 0.5 s after adding a type or a method, about 10 ms after a body edit

> Draft of an issue for `anomalyco/blood`. Not sent. Fixed on this fork, except where noted at the end.

**Version**
- `blood 0.0.23 (#304e45c1, store vintage #ce5d0f30)` (release)
- also a compiler built from `d1e1043b8e17b0bd73c61774de9de064403b990e`

**Platform**
Linux x86_64, 4 vCPU, 16 GB

**Minimal reproduction**
```sh
mkdir -p repro && cd repro
echo 'Package { name: "repro" }' > package.blood
cat > lib.blood <<'END'
namespace repro

pub const SEED: u64 = 5
pub struct Pt { x: u64 }
pub fn step(x: u64) -> u64 { x ^ SEED }
END
printf 'namespace repro\n\npub fn far(x: u64) -> u64 { x }\n' > far.blood
blood check --self-profile                                    # empty store
sed -i 's/x ^ SEED }/x ^ SEED ^ 1 }/' lib.blood
blood check --self-profile                                    # function body
sed -i 's/= 5$/= 6/' lib.blood
blood check --self-profile                                    # constant
echo 'pub fn extra() -> u64 { 1 }' >> lib.blood
blood check --self-profile                                    # one more function
echo 'pub struct Two { a: u64 }' >> lib.blood
blood check --self-profile                                    # one more struct
echo 'pub fn Pt.twice(p: Pt) -> u64 { p.x * 2 }' >> lib.blood
blood check --self-profile                                    # one more method
rm far.blood
blood check --self-profile                                    # one file less
```

**Command**
`blood check --self-profile`, as above.

**Expected vs actual**
- Expected: in a project of two tiny files, adding a declaration costs at most as much as a check from an empty store.
- Actual (`wall`, median of 3):

| Edit | v0.0.23 | `d1e1043b` | `d1e1043b` with the change below |
|---|---|---|---|
| none, empty store | 206 ms | 178 ms | 182 ms |
| function body | 9 ms | 9 ms | 10 ms |
| constant | 564 ms | 11 ms | 10 ms |
| one more function | 494 ms | 571 ms | 87 ms |
| one more struct | 484 ms | 550 ms | 73 ms |
| one more method | 493 ms | 543 ms | 75 ms |
| one file less | 478 ms | 540 ms | 69 ms |

The slow ones print a `fallback_full_stage` row, which the others don't have. On a package of about 1,700 lines, a new function took 593 ms on `d1e1043b` and a body edit 26 ms.

**Cause**
- `checkout_edit` (`compiler/drive/session/edit.blood`) takes edits in place. On `d1e1043b` that covers bodies, constants, struct fields, and adding or removing a plain function. Anything else falls back. So does a new function when an unedited file declares into the same namespace, which `qv2_born_fresh` refuses. The tests assert these refusals, so I take them to be intended. This issue is about what the fallback costs.
- `QueryStd.overlay` (`compiler/drive/std_sysroot/model.blood`) returns `.None` as soon as the store's generation is not 0. So a store that already has content can't use the sealed standard library, and the fallback parses and binds all of `std` again. That is why it is slower than starting from nothing.

**What this fork changed**
The overlay now also serves a store that already has content. It first compares the store with the sealed library it was built on. If every library row is untouched, only the project's own files are bound again, against the sealed names. If not, the complete import runs as before. The last column above is `d1e1043b` with this change.

On the package of about 1,700 lines, a new function went from 593 to 137 ms, and peak memory for it from 269 to 95 MiB.

I compared 27 kinds of edit with the complete import (`BLOOD_STD_SNAPSHOT=0`); 15 of them take the new route. The exit code, the messages, the resulting head and the saved catalog were the same for all 27.

Still on the slow path:
- An edit that leaves an unbound name, a duplicate name or a syntax error, because the complete import reports those (about 0.3 s here).
- `blood check FILE` when the standard library has a file of the same name, such as `lib.blood`. An empty store has the same limit.
- A workspace that contains `std` itself, such as this repository.

**Kind**
- Slow compile (incremental)

Found with a generator that looks for programs the compiler is slow on, and written up with Claude Code.
