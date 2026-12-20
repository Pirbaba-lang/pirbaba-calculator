# Pirbaba / pirbaba-gui problems found by pirbaba-calculator

Dogfood log, 2026-12-20. Calculator problems (C) go to the Pirbaba
creator; GUI problems (G) go to pirbaba-gui.

## C1 — No math module in Pirbaba std

`std` has no `sin/cos/exp/ln/pow/sqrt` for `f64`. The calculator
implements its own math in `src/main.prr` (`m_sin`, `m_cos`, `m_exp`,
`m_ln`, `m_pow`, `m_sqrt`, `m_atan`, `m_asin`, `m_fact`). A std math
module would delete ~150 lines here and in every future consumer.

## C2 — No string pop

Deleting the last character (DEL button) has no `string_pop`-style
std helper; the app works around it by rebuilding/truncating manually.

## C3 — f64 miscompile (creator fixing)

An `f64` miscompile was hit while building the evaluator. Reported to
the Pirbaba creator chat with the calculator as the repro; fix in
progress there. The calculator's `--check` near-equality assertions
are the regression net.

## G1 — GUI window backend is X11 only

pirbaba-gui windows run on X11 (Linux) today. Wayland, Windows and
macOS backends do not exist yet, so the calculator window is
Linux/X11-only. Headless/CLI modes are platform-independent. The
cross-platform target stays open until those backends land — not
faked in the app.

## G2 — DISPLAY parsing

pirbaba-gui reads the X auth cookie only from `~/.Xauthority` and
ignores the `$XAUTHORITY` environment variable. Proven in CI run
50622456334: under `xvfb-run -a` (which sets `XAUTHORITY` to a temp
file) the window failed to open, exit 4 "no X11 display", while a
manual auth-less `Xvfb :99` + `DISPLAY=:99` works. Reported to the
pirbaba-gui chat; fix is to honour `$XAUTHORITY` before falling back
to `~/.Xauthority`.
