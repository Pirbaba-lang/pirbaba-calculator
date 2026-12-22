# Pirbaba / pirbaba-gui problems found by pirbaba-calculator

Dogfood log, 2026-12-20. Calculator problems (C) go to the Pirbaba
creator; GUI problems (G) go to pirbaba-gui.

## C1 — No math module in Pirbaba std — FIXED 2026-12-20

Fixed in pirbaba-lang `4e5ef867`: std `math.prr` landed (suite 1445/1445). The calculator still carries its in-app math; switching to std math is a follow-up cleanup.

`std` has no `sin/cos/exp/ln/pow/sqrt` for `f64`. The calculator
implements its own math in `src/main.prr` (`m_sin`, `m_cos`, `m_exp`,
`m_ln`, `m_pow`, `m_sqrt`, `m_atan`, `m_asin`, `m_fact`). A std math
module would delete ~150 lines here and in every future consumer.

## C2 — No string pop — FIXED 2026-12-20

Fixed in pirbaba-lang `4e5ef867`: string pop/truncate landed trilingually.

Deleting the last character (DEL button) has no `string_pop`-style
std helper; the app works around it by rebuilding/truncating manually.

## C3 — f64 miscompile — FIXED 2026-12-20

An `f64` cast-clobber miscompile was hit while building the
evaluator. Fixed in pirbaba-lang `4e5ef867` (suite 1445/1445,
stage2==stage3), unreleased at time of writing. The calculator's
`--check` near-equality assertions are the regression net.

## G1 — Cross-platform windows: Wayland+X11 landed, real-machine runs open

Update 2026-12-21: gui 0.14.2 (hosted registry) provides Wayland +
X11 windows on Linux, and `gui_win32`/`gui_cocoa` packages exist for
Windows/macOS targets (host-stub proof). The calculator now consumes
`gui = "0.14.2"` from the hosted registry instead of a sibling path
dependency. Still open: real-machine Windows/macOS/desktop runs of
the calculator — not proven, not faked.

## G2 — $XAUTHORITY ignored — FIXED 2026-12-20

pirbaba-gui read the X auth cookie only from `~/.Xauthority` and
ignored the `$XAUTHORITY` environment variable. Proven in CI run
50622456334: under `xvfb-run -a` (which sets `XAUTHORITY` to a temp
file) the window failed to open, exit 4 "no X11 display".
Fixed in pirbaba-gui `a96c6fe`: `$XAUTHORITY` wins when set and
non-empty, `~/.Xauthority` is the fallback. Proof: pirbaba-gui
tests 40/40, calculator under `xvfb-run -a --frames 5` exits 42,
and calculator CI runs the window step under `xvfb-run` again as
the regression net.

## C4 — cast::<i64> does not truncate a call-derived f64 — FIXED 2026-12-20

Found 2026-12-20 when calculator CI went red at `--check` exit 12
(`10%3` evaluated to 0) after pirbaba-lang `4e5ef867`. Minimal repro
against pirbaba-lang main:

```pirbaba
use std;
fn parse_num(x: f64) -> f64 { return x; }
fn main() -> i64 {
  let mut v: f64 = parse_num(10.0);
  let d: f64 = parse_num(3.0);
  let q: f64 = cast::<f64>(cast::<i64>(v / d));
  println_i64(cast::<i64>(q * 1000.0));  // prints 3333, want 3000
  v = v - q * d;
  println_i64(cast::<i64>(v * 1000.0));  // prints 0, want 1000
  return 42;
}
```

With literal operands the cast truncates correctly; with operands
returned from function calls it does not. `math_floor` (cast inside a
function on its parameter) works, so the calculator's `%` temporarily
truncated via `math_floor`/`math_ceil`. Fixed in pirbaba-lang
`a902831e` (suite 1459/1459: sticky fdest-done flag cleared after
each wrapper consumes it); the workaround was removed 2026-12-21 and
`10%3 = 1` is a CI assertion.

## C5 — path-dependency lock checksum hashes local artifacts (open, minor)

`pirbaba fetch` checksums the whole sibling checkout directory,
including untracked build artifacts (example binaries, `vendor/`
copies). A lock generated locally then fails in CI against a clean
clone of the same commit: "checksum mismatch for gui" (CI run
50624198246). Workaround: `pirbaba.lock` is gitignored for this
path-dependency project and CI fetches fresh. Compiler-side fix
would hash only tracked/package files.

## C6 — hosted registry HTTPS fetch fails certificate verification — FIXED in 0.13.0

CI run 50728317485 (2026-12-21): `pirbaba fetch` with
`PIRBABA_REGISTRY=https://pirbaba-lang.github.io/pirbaba-registry`
on a GitHub runner (real network, no proxy) fails:
`error: https certificate verification failed (untrusted CA or wrong
host; set PIRBABA_REGISTRY_CA for a private CA)`. GitHub Pages serves
a publicly trusted chain, so the client's default trust store /
chain verification does not handle it out of the box. Sent to the
Pirbaba creator chat. `PIRBABA_REGISTRY_CA=/etc/ssl/certs/ca-certificates.crt`
did not fix it (run 50728410606, same error). CI workaround until
fixed: clone `Pirbaba-lang/pirbaba-registry` and fetch from that
identical tree via a directory `PIRBABA_REGISTRY`.

## C7 — hosted registry package fetch fails after C6 fix (open)

Retry on released Pirbaba 0.13.0, calculator CI runs 51040698009 and
51041048121 (2026-12-22): the certificate error is gone and hosted
`pirbaba search gui` / `pirbaba info gui` over HTTPS succeed (index
fetch proven), but `pirbaba fetch` of the gui package still fails
fast with the generic `error: fetch failed for gui (registry
unreachable or checksum mismatch)`. Endpoints verified by curl:
`index/gui`, `packages/gui/0.14.3/meta`, `.../files` (79-byte list)
and `.../files/src/lib.prr` (584,453 bytes, Content-Length present)
all 200. Suspect the large-file TLS download path or the tree
checksum over downloaded files; the generic error does not say
which. Sent to the Pirbaba creator chat. CI workaround: fetch from
a cloned registry tree; compiler re-pin to 0.13.0 stays.

## C8 — 0.13.0-compiled calculator segfaults in view/tree path — FIXED in 0.13.1

Calculator CI run 51041209263 (2026-12-22, released Pirbaba 0.13.0,
gui 0.14.3 from cloned registry): fetch+build succeed, then
`--check` segfaults (exit 139). Reproduced locally with the
released 0.13.0 install: every `--eval` assertion passes
(2^10, sin(90), sqrt(144), log(1000), ln(e), 5!, 2pi, asin(1),
10%3, 1/3 formatting), but `--tree` and `--snap` segfault with no
output -- the `view()` + `runtime_frame()` + `view_tree()` path.
The same calculator+gui built with pirbaba-lang main on 2026-12-21
(pre-0.13) passed `--check` exit 42 locally and in CI run
50728496610, so this is a 0.13.0 compiler (or gui-under-0.13)
regression, not a calculator change. Sent to the Pirbaba creator
chat. CI stays pinned to 0.13.0 and red at `--check` as the
regression proof until fixed.

Fixed on pirbaba-lang main `0f8d1cf2` (2026-12-22, creator report):
idir arg records g420-425 collided with field-parse scratch g425;
a 3-arg inline call with field arg1 / bare-var arg3 zeroed arg3
(gui_set children pointer), exposed by the CL48 demotion. Records
moved to g700-705; regression trilingual exit 42 on both
compilers, stage2==stage3, calculator `--check` 139 -> 42 with the
fixed compiler in scratch. Released 0.13.0 still has the bug;
fixed in released 0.13.1 (2026-12-22, fresh-install gate passed,
calculator `--check` exit 42 verified by creator); calculator CI
re-pinned to 0.13.1.
C7 note: fetch/checksum logic proven good locally (full gui HTTP
fetch ok); hosted failure suspect is slow AEAD decrypt + 10s recv
timeout on the 584K file and/or the same C8 miscompile inside the
shipped 0.13.0 binary -- retest hosted fetch after 0.13.1 before
deeper TLS work. Retest done 2026-12-22 on released 0.13.1:
hosted fetch still fails with the same generic error (calculator
CI run 51078336186), so C7 is not the C8 miscompile alone; deeper
TLS/large-file work is the creator seat. CI fetches from a cloned
registry tree until fixed.
