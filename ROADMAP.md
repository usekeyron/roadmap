# Kryon Roadmap 2027

Plans, not promises: dates and scope will change as Kryon grows.

## Quarters

| Quarter | Focus | Target |
|---------|-------|--------|
| Q1 (Jar-Mar) | CLI foundation and the C interpreter | `v0.1` |
| Q2 (Apr-Jun) | Language features | `v0.2` |
| Q3 (Jul-Sep) | Tooling | `v0.3` |
| Q4 (Oct-Dec) | Stabilization | `v0.5` |

## Q1: CLI foundation (`v0.1`)

Some of this work started early, in December 2026.

- [x] Lexer, parser, and evaluator in C ([#13](https://github.com/usekeyron/roadmap/issues/13)]
- [x] `kryon run` ([#5](https://github.com/usekeyron/roadmap/issues/5))
- [x] `kryon check`, syntax only ([#7](https://github.com/usekeyron/roadmap/issues/7))
- [x] `kryon --version` and `kryon --help`
- [x] Errors with line and column
- [x] Srting literals
- [x] `kryon repl` ([#6](https://github.com/usekeyron/roadmap/issues/6))
- [x] `kryon new` ([#8](https://github.com/usekeyron/roadmap/issues/8))
- [ ] CI green on Linux, macOS, and Windows, workflow written ([#14](https://github.com/usekeyron/roadmap/issues/14))
- [ ] Output parity with the Python prototype ([#15](https://github.com/usekeyron/roadmap/issues/15))

## Q2: Language features (`v0.2`)

- [ ] Modules and `import` ([#1](https://github.com/usekeyron/roadmap/issues/1))
- [ ] `enum` and `match`
- [ ] `Result` / `Option` for error handling
- [ ] Standard library v1: `io`, `fs`, `string`, `math`, `collections`
- [ ] `kryon fmt` and `kryon test`

## Q3: Tooling (`v0.3`)

- [ ] Bytecode VM in C ([#2](https://github.com/usekeyron/roadmap/issues/2))
- [ ] Language server (LSP) and VS Code extension release ([#3](https://github.com/usekeyron/roadmap/issues/3))
- [ ] Linguist submission
- [ ] `kryon pkg` prototype

## Q4: Stabilization (`v0.5`)

- [ ] Documentation site and `kryon doc` ([#4](https://github.com/usekeyron/roadmap/4))
- [ ] Online playground
- [ ] Benchmarks
- [ ] Draft language specification
- [ ] Road to 1.0

## Day log

### Day 10 — 28.12.2026
- [x] C port pushed and pull request opened
- [x] CI green on Linux, macOS, Windows
- [x] Compared output with the Python prototype
- [x] README.md and ROADMAP.md pushed
- Next: close Q1 issues, plan `v0.1` release
