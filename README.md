# Pirbaba Calculator

A complex scientific + graphing calculator written in
[Pirbaba](https://github.com/turjaun985123/pirbaba-lang), using the
[pirbaba-gui](https://github.com/turjaun985123/pirbaba-gui) library.
It is a dogfood project: real-world use that surfaces Pirbaba and
pirbaba-gui problems, logged in `docs/PIRBABA_PROBLEMS.md`.

## Features

- Scientific evaluator: `+ - * / % ^ !`, parentheses, implicit
  multiplication (`2pi`, `3sin(1)`), `ans`, DEG/RAD modes
- Functions: `sin cos tan asin acos atan ln log sqrt exp abs`,
  constants `pi` and `e` (math implemented in-app — Pirbaba std has no
  math module yet, problem C1)
- Graphing: plots `y = expr(x)` (default `sin(x)`)
- History persisted in SQLite (`calculator-history.db`) via Pirbaba
  std `sqlite`
- Trilingual UI surfaces: English / Bangla / Banglish
  (`--lang en|bn|banglish`)

## Modes

```text
pirbaba-calculator                 window (X11 today)
pirbaba-calculator --check         headless proof, exit 42
pirbaba-calculator --eval "2+3*4"  print result
pirbaba-calculator --snap out.png  headless render
pirbaba-calculator --tree          element tree dump
pirbaba-calculator --backend       platform backend probe
pirbaba-calculator --frames N      window, exit 42 after N polls
--lang bn|banglish|en              UI language
```

## Cross-platform status (honest)

The same Pirbaba source is the cross-platform intent. Today the window
backend is **X11 (Linux) only**; Wayland/Windows/macOS windows wait on
pirbaba-gui backends (problem G1) and are not faked here. Headless and
CLI modes (`--check`, `--eval`, `--snap`, `--tree`, `--backend`) run
anywhere the Pirbaba compiler runs.

## Build

Needs a Pirbaba compiler built from `pirbaba-lang` **main** (the
SQLite std module is not in the v0.11.0 release yet) and `pirbaba-gui`
as a sibling checkout:

```bash
git clone https://github.com/turjaun985123/pirbaba-lang
git clone https://github.com/turjaun985123/pirbaba-gui
git clone https://github.com/turjaun985123/pirbaba-calculator
make -C pirbaba-lang compiler        # seed asm -> self-hosted pirbaba
cd pirbaba-calculator
../pirbaba-lang/pirbaba build        # reads pirbaba.toml
./pirbaba-calculator --check         # exit 42 = proof ok
./pirbaba-calculator --eval "sin(90)"
```

CI (`.github/workflows/ci.yml`) does exactly this on every push:
builds Pirbaba from main, builds the calculator, runs `--check`
(exit 42), `--eval` assertions, `--backend`, and an Xvfb window run
(`--frames 5`, exit 42).

## License

MIT
