# blood 本体(コンパイラ)の修正:引き継ぎ

2026-12-25 時点。対象は `mizchi/blood`(`anomalyco/blood` の fork)のコンパイラ修正2件です。

## 現在の状態

- ブランチは `claude/practical-cray-mg79ze`、ベースは `dev` の `625e8c7`。`compiler/` の最後の変更は `caeed47`。
- 2件とも実装、テスト、プッシュまで済んでいます。[PR #1](https://github.com/mizchi/blood/pull/1) は未マージです。
- 作業途中の変更はありません。ただし、このブランチはそのままではビルドできず、PR に入れていないパッチが要ります(「手元で動かす」を参照)。
- PR #1 には `apps/blood-mutate` と `tools/slow-fuzz` も入っています。どちらも `compiler/` には触れていません。

| コミット | 内容 | `blood check` の効果 |
|---|---|---|
| `d005641` | クロージャごとに関数全体をコピーするのをやめた | 1関数にクロージャ800個:9.8 秒 → 1.1 秒 |
| `caeed47` | 2回目以降のチェックでもコンパイル済み std を使う | 関数を1つ追加:741 ms → 79 ms |

ユーザーが決めたこと:

- 本家 `anomalyco/blood` にはまだ何も送らない。送るかどうかは後で決める。
- Issue の下書きは [`tools/slow-fuzz/issues/`](issues/) にファイルとして置く。fork の Issues 機能はオフのままにする。
- 大きな関数が拒否される 16 MiB 制限は、メモだけ残して直さない。

## 修正1:クロージャの多い関数(`d005641`)

- **原因:** `build_callee_oracle_in_caps`(`compiler/own/sig/oracle.blood`)が、クロージャ表を `let` で受けていました。これで外側の関数の `Cfg` 全体が、クロージャ1つにつき1回コピーされます。
- **修正:** `let` を使わず、分岐ごとに `build_callee_oracle_with_tbl` へ直接渡します。この関数に引数 `cap_formal` を足したので、`compiler/own/crossing.blood` の呼び出しも変わっています。
- **テスト:** `compiler/own/crossing_tests.blood` の "build_callee_oracle_in does not copy the function around a closure"。ヒープ確保の回数を数え、修正前のコードでは `625 != 55` で失敗します。
- **残り:** クロージャが約1,165個を超えると、今も `inconsistent access input` で拒否されます。原因は別です(`tools/slow-fuzz/issues/answer-size-limit.md`)。

## 修正2:関数追加や定数変更のあとの再チェック(`caeed47`)

**原因:** 再チェックは次の順に試されます。

1. `checkout_edit`:関数本体だけの編集を扱う。
2. `QueryStd.overlay`:自分のファイルだけを、コンパイル済み std の名前に対して処理する。
3. 完全な取り込み:std も含めて全部読み直す。

2 は、ストアが空(generation 0)のときしか働きませんでした。そのため、関数の追加や定数の変更は毎回 3 まで落ちていました。

**修正:** 2 を、中身のあるストアでも使えるようにしました。ストア内の std の行が、コンパイル済み std と完全に同じだと確かめられた場合だけです。確かめられなければ `.None` を返し、従来どおり 3 に進みます。

| 場所 | 役割 |
|---|---|
| `Forest.rows_beside`(`compiler/store_v2/source.blood`) | std 以外の行を返す。std の行が1つでも変わっていれば `.None` |
| `Session.backing_genesis_rows`(`compiler/store_v2/std_genesis.blood`) | ストアの std が元のままかを検証する |
| `QueryStd.held`、`QueryStd.overlay`(`compiler/drive/std_sysroot/model.blood`) | 検証が通れば overlay を使う |
| `StdOverlay.held` / `added()` / `mounts()`(同上) | 「std が既にある」と「今回 std を載せる」を区別する |
| `import_query_batch` の引数 `mounted`(`compiler/drive/qv2/import.blood`) | std の行は計画にも削除にも含めない |

`sites.library.catalog is .Some` は、もう「今回 std を載せた」という意味ではありません。その判定には `mounts()` を使ってください。

**速くならない場合:**

- 未定義の名前、名前の重複、構文エラーが残る編集。エラーを報告するのは 3 なので、約 0.35 秒かかる。
- `blood check FILE` で、std に同名のファイルがあるとき(例:`lib.blood`)。
- std 自体を含むワークスペース。このリポジトリ自身も該当する。

## 手元で動かす

コンパイル済みの v0.0.22 を使い、必要な部分だけを別フォルダーに写して作業します。16 GB のマシンでは、リポジトリ全体を読み込むとメモリ不足になりました。下の手順は Linux x86_64 で、新しい clone から実行して確かめたものです。どのブロックも、最初に clone したのと同じフォルダーから実行します。

取得と準備:

```bash
git clone -b claude/practical-cray-mg79ze https://github.com/mizchi/blood.git blood-src
mkdir seed && curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.22/blood-0.0.22-linux-x86_64.tar.gz | tar xz -C seed
mkdir -p stage/pkg stage/docs
cp -r blood-src/std blood-src/compiler blood-src/package.blood stage/
cp -r blood-src/pkg/binfmt blood-src/pkg/core blood-src/pkg/diff blood-src/pkg/verify stage/pkg/
cp -r blood-src/docs/features stage/docs/
echo 'Workspace { members: ["std", "compiler", "pkg/*"] }' > stage/workspace.blood
```

ビルドを通すパッチです。`625e8c7` の `compiler/runner/selected_test_exec.blood` は、引数の数が合わずコンパイルできません。本家の `4d71b37` は、このパッチなしでビルドできました。PR には入れていません。

```bash
cd stage && patch -p1 <<'EOF'
--- a/compiler/runner/selected_test_exec.blood
+++ b/compiler/runner/selected_test_exec.blood
@@ -761,9 +761,9 @@
         tier, limit_ms, case_label, guard, sanitizer, cwd, mut batch_dir, mut host_env,
     ) ?? return .None
     let gib = test_jobserver_gib_per_worker(guard, sanitizer)
-    let rows = run_native_capture([cmd], 1, gib) ?? return .None
+    let rows = run_native_capture([cmd], 1, gib, cwd, mut batch_dir) ?? return .None
     if rows.len() != 1 { return .None }
-    let row = rows[0].clone()
+    let row = rows[0].output.clone()
     let slot = read_prop_slot(slot_path, nonce, seed, target_accepted, max_attempts, zero_probe)
     std.os.unlink_quiet(slot_path)
     .Some((row, slot))
@@ -841,7 +841,7 @@
             tier, t.limit_ms, "prop-$seq", guard, sanitizer, cwd, mut batch_dir, mut host_env,
         ) ?? return TestObservation { stop: .Gap, ran: total_trial, detail: "cannot run native property test", ..out }
         let (row, slot) = child
-        let res = c3_exit_outcome(row, "${row.stdout}${row.stderr}", row.elapsed_ms, t.limit_ms)
+        let res = c3_exit_outcome(row, "${row.stdout}${row.stderr}", row.elapsed_ms, t.limit_ms, .Returned)
         if res is .Refused {
             return TestObservation { stop: .Gap, ran: total_trial, detail: "native test did not start", ..out }
         }
@@ -929,7 +929,7 @@
                     )
                     if iso is .Some(pair) {
                         let (irow, islot) = pair
-                        let ires = c3_exit_outcome(irow, "${irow.stdout}${irow.stderr}", irow.elapsed_ms, t.limit_ms)
+                        let ires = c3_exit_outcome(irow, "${irow.stdout}${irow.stderr}", irow.elapsed_ms, t.limit_ms, .Returned)
                         if ires is .Pass && islot is .Some(ds) && ds.kind is .Done {
                             if res is .Timeout {
                                 total_trial += s.trial + ds.trial
EOF
```

コンパイラのビルドと、それに対応する std の作成です。std は、同じビルドのコンパイラで作り直す必要があります。4 コアで約8分かかりました。

```bash
cd stage && ../seed/blood build --db ../stage-db blood.drive.main -o ../out/blood && ../out/blood build --std-store ../out/std-store
```

修正2の主なテスト:

```bash
cd stage && BLOOD_JOBS=3 ../seed/blood test --db ../stage-db -k 'grown store' -k 'without reading the mounted library again' -k 'backing_genesis_rows' -k 'qv2_b2976' compiler/drive/std_sysroot/std_sysroot_tests.blood compiler/store_v2/std_genesis_tests.blood compiler/drive/qv2/staged_tests.blood
```

調べるときに使う環境変数:

- `BLOOD_QUERY_PROFILE=1`:どの経路を通ったかを `path=checkout_edit|overlay|full` で表示する。
- `BLOOD_STD_SNAPSHOT=0`:overlay を止め、完全な取り込みを使う。結果を比べる基準になる。

末尾の「付録:比較スクリプト」は、27種類の編集で両方の経路の結果を比べます。付録のブロックで `compare-routes.sh` を作り、次のように実行します。全部一致すると、最後に `bad=0` と出ます(約40秒)。

```bash
bash compare-routes.sh "$PWD/out/blood"
```

## 検証の状況

- **結果の一致:** 27種類の編集で、終了コード、メッセージ、結果の head、保存されるカタログが完全な取り込みと同じでした。うち19種類が新しい経路を通ります。
- **修正1:** `blood test compiler/own/` は 1,183 件すべて成功しました。
- **修正2:** `compiler/store_v2/` と、`compiler/drive/` の `std_sysroot`、`session`、`lsp`、`qv2`、`profile`、`build`、`test_run`、`admit`、`query_v2_tests.blood`、それに `compiler/eval/vm_native_tear_tests.blood` を実行しました。23 件が失敗し、修正前のコードでも同じ 23 件が失敗します。
- 触ったディレクトリの `blood check` は通り、変更した行への lint の指摘はありません。`tools/kaizen-check --strict` も通ります。

失敗する 23 件の内訳:

| 件数 | 場所 | 原因 |
|---|---|---|
| 14 | `build/multi_target_tests.blood` | 未調査。テストを動かしている v0.0.22 を子プロセスとして起動するもの |
| 4 | `profile`、`build`、`test_run`(2) | 30 秒の時間切れ |
| 2 | `test_run/verdicts_tests.blood`(名前が `K2-03` で始まる) | 未調査 |
| 1 | `build/product_tests.blood` | clang 18 が `#embed` に対応していない |
| 1 | `session/stat_cache_tests.blood` | root で実行したため、読めないはずのファイルが読める |
| 1 | `query_v2_tests.blood` | 写したワークスペースに `pkg/walk` がない |

**確かめていないこと:**

- リポジトリ全体での `blood check` と全テスト
- macOS と Windows
- 上に挙げた以外の `compiler/` のテストを、修正2のあとで実行すること
- 人によるコードレビュー

## 注意点

- **メモリ:** `compiler/drive/` のテストをまとめて実行すると、16 GB ではメモリ不足で落ちます。ディレクトリごとに分け、`BLOOD_JOBS=3` を付けてください。1回あたり 3〜5 分です。
- **ディスク:** `stage-db` は増え続け、この作業では 23 GB になりました。
- **既存テストの書き換え:** 修正2で、完全な取り込みを前提にしていた4件を変えました。うち2件(`lsp_tests.blood`、`staged_tests.blood`)は両方の経路を確かめます。

## 次に考えられること

1. **PR #1 をどうするか:** コンパイラの2件は、ツールとは別の PR に分けられます。
2. **本家の新しい版への追従:** 本家の `4d71b37` に試しに合わせると、修正2は3か所で衝突しました。`import.blood`、`execute.blood`、`model.blood` で、どれも本家が `overlay` と `import_query_batch` に引数 `test_paths` を足したためです。両方の変更を残せばよさそうですが、合わせた版のビルドとテストはしていません。
3. **未修正の遅さとエラー:** `tools/slow-fuzz/issues/` に再現手順があります。
   - `constant-chain.md`:定数の連鎖で、時間が長さの2乗になる
   - `loops-stack-overflow.md`:`for` が多く並ぶ関数でスタックがあふれる
   - `answer-size-limit.md`:大きな関数が拒否される(直さないと決めたもの)

## 付録:比較スクリプト

新しい `.sh` を足さないというリポジトリのルールに合わせて、ここに載せています。

```bash
cat > compare-routes.sh <<'SCRIPT'
#!/bin/bash
# cmp.sh BLOOD: after each kind of edit, compare a re-check on the grown store (overlay route)
# with (a) the same store re-checked by the complete importer (BLOOD_STD_SNAPSHOT=0) and
# (b) a first check of the same files in an empty store: exit code, messages, head, saved catalog.
# An empty store saves no catalog when the check fails, so (b) then leaves the catalog out.
B=$1; W=$(mktemp -d); bad=0
base(){ rm -rf $W/p; mkdir -p $W/p; printf 'Package { name: "app", version: "0.1.0" }\n' > $W/p/package.blood
cat > $W/p/lib.blood <<'END'
namespace app;
pub const SEED: u64 = 5
pub struct Pt { x: u64, y: u64 }
@derive(Copy, Eq)
pub enum Kind { A, B }
pub trait Shape { fn area(s: Self) -> u64 }
pub fn Pt.sum(p: Pt) -> u64 { p.x + p.y }
pub fn one() -> u64 { SEED }
priv fn hidden(k: Kind) -> bool { k == Kind.A }
pub fn main() -> i64 { let v: Vec<u64> = []; v.push(one()); if hidden(Kind.A) { v.push(Pt { x: 1, y: 2 }.sum()) }; v.len().to_i64() }
END
printf 'namespace app;\npub fn far() -> u64 { app.one() + SEED }\npub fn len_of(s: str) -> u64 { s.len }\n' > $W/p/far.blood; }
run(){ ( cd $W/p; env $3 BLOOD_QUERY_PROFILE=1 $B check --format json --db $1 >$W/$2.out 2>$W/$2.err; echo $? > $W/$2.rc; env $3 $B check --db $1 >$W/$2.txt 2>&1; ); }
facts(){ python3 -I - $W/$1.out $W/$1.txt $W/$1.rc <<'P'
import json,sys
o=open(sys.argv[1]).read()
try: j=json.loads(o)
except Exception as e: j={'raw':o}
keep={k:j.get(k) for k in ('ok','diagnostics','evaluated','defs','raw') if k in j}
print(json.dumps(keep,sort_keys=True)); print(open(sys.argv[2]).read()); print(open(sys.argv[3]).read())
P
}
F=$W/p/lib.blood
edit(){ case $1 in
 fn) printf 'pub fn two() -> u64 { one() + 1 }\n' >> $F;;
 fn_used) printf 'pub fn two() -> u64 { 2 }\n' >> $F; sed -i 's/app.one() + SEED/app.two() + SEED/' $W/p/far.blood;;
 method) printf 'pub fn Pt.twice(p: Pt) -> u64 { p.sum() * 2 }\n' >> $F;;
 const) sed -i 's/= 5$/= 6/' $F;;
 newconst) printf 'pub const TWO: u64 = 2\n' >> $F;;
 struct) printf 'pub struct Two { a: u64 }\n' >> $F;;
 field) sed -i 's/pub struct Pt { x: u64, y: u64 }/pub struct Pt { x: u64, y: u64, z: u64 = 0 }/' $F;;
 enum) sed -i 's/{ A, B }/{ A, B, C }/' $F;;
 derive) sed -i 's/@derive(Copy, Eq)/@derive(Copy, Eq, Ord)/' $F;;
 impl) printf 'impl Shape for Pt { fn area(s: Pt) -> u64 { s.x * s.y } }\npub fn total(p: Pt) -> u64 { p.area() }\n' >> $F;;
 generic) printf 'pub fn pick<T>(move a: T, move b: T, k: bool) -> T { if k { a } else { b } }\npub fn use_pick() -> u64 { pick<u64>(1, 2, true) }\n' >> $F;;
 remove) sed -i '/len_of/d' $W/p/far.blood;;
 rename) sed -i 's/len_of/size_of/' $W/p/far.blood;;
 move) sed -i '/len_of/d' $W/p/far.blood; printf 'pub fn len_of(s: str) -> u64 { s.len }\n' >> $F;;
 sig) sed -i 's/pub fn len_of(s: str) -> u64 { s.len }/pub fn len_of(s: str, n: u64) -> u64 { s.len + n }/' $W/p/far.blood;;
 vis) sed -i 's/pub fn len_of/priv fn len_of/' $W/p/far.blood;;
 newns) printf 'namespace app.deep;\npub fn d() -> u64 { app.one() }\n' > $W/p/deep.blood;;
 rmfile) rm $W/p/far.blood;;
 err_type) printf 'pub fn bad() -> u64 { "x" }\n' >> $F;;
 err_name) printf 'pub fn bad() -> u64 { nope() }\n' >> $F;;
 err_parse) printf 'pub fn bad( -> u64 { 1 }\n' >> $F;;
 err_dup) printf 'pub fn one() -> u64 { 2 }\n' >> $F;;
 err_gone) sed -i '/pub fn one/d' $F;;
 err_std) printf 'pub fn bad() -> u64 { std.text.no_such("x") }\n' >> $F;;
 err_move) printf 'pub fn eat(move v: Vec<u64>) -> u64 { v.len() }\npub fn bad(move v: Vec<u64>) -> u64 { let a = eat(move v); a + v.len() }\n' >> $F;;
 shadow) printf 'pub fn len(s: str) -> u64 { 7 }\npub fn min(a: u64, b: u64) -> u64 { a }\n' >> $F;;
 stdns) printf 'namespace std.app_extra;\npub fn q() -> u64 { 1 }\n' > $W/p/q.blood;;
esac; }
for k in ${2:-fn fn_used method const newconst struct field enum derive impl generic remove rename move sig vis newns rmfile err_type err_name err_parse err_dup err_gone err_std err_move shadow stdns}; do
 rm -rf $W/a $W/b $W/c; base; run $W/a seed; cp -r $W/a $W/b; edit $k
 run $W/a warm; run $W/b full BLOOD_STD_SNAPSHOT=0; run $W/c cold
 p=$(grep -o 'path=[a-z_]*' $W/warm.err|head -1); q=$(grep -o 'path=[a-z_]*' $W/full.err|head -1)
 e=$(grep -o 'edits=[0-9]*' $W/warm.err|head -1); f=$(grep -o 'edits=[0-9]*' $W/full.err|head -1)
 pw=$(cat $W/a/k2-cache/checkout.pack 2>/dev/null | sha256sum); pf=$(cat $W/b/k2-cache/checkout.pack 2>/dev/null | sha256sum); pc=$(cat $W/c/k2-cache/checkout.pack 2>/dev/null | sha256sum)
 facts warm >$W/fw; facts full >$W/ff; facts cold | sed 's/"evaluated": "[0-9a-f]*"/X/' >$W/fc
 r=same; cmp -s $W/fw $W/ff || r=DIFF-full; [ "$pw" = "$pf" ] || r="$r pack-full"; [ "$(cat $W/cold.rc)" != 0 ] || [ "$pw" = "$pc" ] || r="$r pack-cold"
 sed 's/"evaluated": "[0-9a-f]*"/X/' $W/fw | cmp -s - $W/fc || r="$r DIFF-cold"
 echo "$k rc=$(cat $W/warm.rc)/$(cat $W/full.rc)/$(cat $W/cold.rc) $p $e | $q $f | $r"
 [ "$r" = same ] || { bad=1; mkdir -p $W/keep/$k; cp $W/fw $W/ff $W/fc $W/*.err $W/keep/$k/; }
done
echo "bad=$bad work=$W"; [ $bad = 0 ] && rm -rf $W
SCRIPT
```
