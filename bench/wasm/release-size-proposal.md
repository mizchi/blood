# [link] Release builds keep code behind an enum variant the program never makes

> Draft of a feature request for `anomalyco/blood`. Not sent.

**Problem**

A Release build keeps every arm of a `match`, even the arm for a variant that no part of the program makes, along with everything only that arm calls. For Wasm that is a large part of the download.

This program only ever makes `Format.Text`, but it ships the JSON decoder and encoder:

```blood
namespace mini

enum Format { Text, Json }

struct Printer { format: Format, out: str }

struct Node { name: str, kids: Vec<Node> }

fn Printer.node(mut p: Printer, n: Node, depth: u64) {
    match p.format {
        .Text => {
            for _ in 0..depth { p.out.push("  ") }
            p.out.push("${n.name}\n")
        },
        .Json => p.out.push(canonical(n.name)),
    }
    for k in n.kids { p.node(k, depth + 1) }
}

/// The same JSON with its spaces and escapes made regular.
fn canonical(raw: str) -> str {
    try { std.json.encode(std.json.decode<std.json.Value>(raw)?) } catch { _ => raw.clone() }
}

pub fn main() needs { std.sys.Host } fails { std.sys.IoError } {
    let tree = Node { name: "root", kids: [Node { name: "a", kids: [] }, Node { name: "b", kids: [] }] }
    let p = Printer { format: .Text, out: "" }
    p.node(tree, 0)
    std.sys.Stdio.write_out(p.out)?
}
```

Built with v0.0.23 and clang 18. In the last column the `.Json` arm is replaced by hand with `.Json => {}`:

| `blood build` | Bytes | `.Json` arm emptied |
|---|---:|---:|
| `--target wasm32-wasip1 mini.main` | 116,044 | 18,298 |
| `mini.main` (Linux x86_64) | 227,504 | 132,648 |

The struct and the recursion aren't the cause. Passing `format` as a plain parameter gives 116,078 bytes, and removing the recursion gives 116,268. LLVM does drop the arm when it can inline the whole path: a program with one small function called once came out at 5 KB.

The existing options make everything smaller but keep the arm. The first Wasm build above is 109,226 bytes with `--lto=full`, 71,999 with `--opt=z` and 67,472 with both (`dev` at `940b4d7e`).

`pkg/md` has this shape. `md.to_html` and `md.to_ansi` share one renderer that holds its output kind in a field, so a program that calls only `md.to_html` also ships the terminal renderer and `pkg/ansi`.

**Proposed behavior**

A Wasm Release build leaves out the branches that no run can reach, and the functions only they call. The compiler sees the whole program before it emits, so it can tell which variants are ever made and which parameters and fields only ever hold one constant.

I tried this as a pass over the closed program, just before emit. On `dev` at `940b4d7e`:

| Wasm Release build | Now | With the pass | gzip now | gzip with |
|---|---:|---:|---:|---:|
| the program above | 115,007 | 18,051 | 40,666 | 7,418 |
| `md.to_html("# hello")` | 632,443 | 402,381 | 209,838 | 139,493 |
| `md` rendering 30 KB of Markdown, plain and GFM | 663,458 | 468,019 | 224,526 | 163,614 |
| `bench/wasm/blood` | 251,912 | 199,005 | 81,985 | 67,925 |

It adds to the existing options. With `--opt=z --lto=full`:

| | Now | With the pass |
|---|---:|---:|
| the program above | 67,472 | 9,944 |
| `md` rendering 30 KB of Markdown | 319,960 | 246,222 |

Output is the same in each case, and `bench/wasm/run.mjs` accepts its checksums. A program that uses most of its code gains little: `bench/wasm/resolver-probe` went from 2.42 MB to 2.38 MB (at `d1e1043b`).

Two things to settle:

- **Incremental builds.** Making a new variant in one place can change functions elsewhere, so I limited it to Wasm Release and left Dev alone. A one-line edit to the 30 KB Markdown program rebuilt in about 2.3 s with and without it.
- **Proofs.** A removed branch can be the proof that a divisor isn't zero or an index is in range. Those branches have to stay, or the proof has to be carried over.

The prototype and its tests are at https://github.com/mizchi/blood/tree/claude/wasm-dce, for reference only.

**Alternatives**

- Split the packages so that each output has its own type. This fixes one package at a time, and every author has to know about it.
- Empty the arms by hand, as in the table above. This works only in code you own.

Found and written up with Claude Code.
