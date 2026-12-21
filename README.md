# Pirbaba Calculator

A complex scientific + graphing calculator written in
[Pirbaba](https://github.com/Pirbaba-lang/pirbaba-lang), using the
[pirbaba-gui](https://github.com/Pirbaba-lang/pirbaba-gui) library.
It is a dogfood project: real-world use that surfaces Pirbaba and
pirbaba-gui problems, logged in `docs/PIRBABA_PROBLEMS.md`.

## Features

- Scientific evaluator: `+ - * / % ^ !`, parentheses, implicit
  multiplication (`2pi`, `3sin(1)`), `ans`, DEG/RAD modes
- Functions: `sin cos tan asin acos atan ln log sqrt exp abs`,
  constants `pi` and `e` (Pirbaba std `math_*`; domain errors report
  as calculator errors, not NaN)
- Graphing: plots `y = expr(x)` (default `sin(x)`)
- History persisted in SQLite (`calculator-history.db`) via Pirbaba
  std `sqlite`
- Trilingual UI surfaces: English / Bangla / Banglish
  (`--lang en|bn|banglish`)

## Modes

```text
pirbaba-calculator                 window (Wayland/X11)
pirbaba-calculator --check         headless proof, exit 42
pirbaba-calculator --eval "2+3*4"  print result
pirbaba-calculator --snap out.png  headless render
pirbaba-calculator --tree          element tree dump
pirbaba-calculator --backend       platform backend probe
pirbaba-calculator --frames N      window, exit 42 after N polls
--lang bn|banglish|en              UI language
```

## Cross-platform status (honest)

The same Pirbaba source is the cross-platform intent. The `gui`
0.14.2 package from the hosted registry provides **Wayland + X11**
windows on Linux; `gui_win32` / `gui_cocoa` are separate registry
packages for Windows/macOS targets. Real-machine Windows/macOS runs
are not yet proven (problem G1) and are not faked here. Headless and
CLI modes (`--check`, `--eval`, `--snap`, `--tree`, `--backend`) run
anywhere the Pirbaba compiler runs.

## Build

Needs a Pirbaba compiler built from `pirbaba-lang` **main** (the
SQLite and math std modules are not in the v0.11.0 release yet). The
`gui = "0.14.2"` dependency is fetched from the hosted registry:

```bash
git clone https://github.com/Pirbaba-lang/pirbaba-lang
git clone https://github.com/Pirbaba-lang/pirbaba-calculator
make -C pirbaba-lang compiler        # seed asm -> self-hosted pirbaba
cd pirbaba-calculator
export PIRBABA_REGISTRY=https://pirbaba-lang.github.io/pirbaba-registry
../pirbaba-lang/pirbaba fetch        # gui 0.14.2 from hosted registry
# NOTE (C6): client HTTPS cert verification currently fails against
# GitHub Pages; until fixed, clone Pirbaba-lang/pirbaba-registry and
# point PIRBABA_REGISTRY at that directory instead.
../pirbaba-lang/pirbaba build        # reads pirbaba.toml
./pirbaba-calculator --check         # exit 42 = proof ok
./pirbaba-calculator --eval "sin(90)"
```

CI (`.github/workflows/ci.yml`) does exactly this on every push:
builds Pirbaba from main, fetches `gui` 0.14.2 from a cloned
registry tree (hosted HTTPS blocked by C6), builds the calculator,
runs `--check`
(exit 42), `--eval` assertions, `--backend`, and an Xvfb window run
(`--frames 5`, exit 42).

## License

MIT
