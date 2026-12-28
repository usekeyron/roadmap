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

- [x] Lexer, parser, and evaluator in C
- [x] `kryon run`
- [x] `kryon check` (syntax only)
- [x] `kryon --version` and `kryon --help`
- [x] Errors with line and column
- [x] Srting literals
- [x] `kryon repl`
- [x] `kryon new`
- [x] CI on Windows (Linux and macOS workflow is written)
- [ ] Output parity with the Python prototype

## Q2: Language features (`v0.2`)

- [ ] Modules and `import`
- [ ] `enum` and `match`
- [ ] `Result` / `Option` for error handling
- [ ] Standard library v1: `io`, `fs`, `string`, `math`, `collections`
- [ ] `kryon fmt` and `kryon test`

## Q3: Tooling (`v0.3`)

- [ ] Bytecode VM in C
- [ ] Language server (LSP) and VS Code extension release
- [ ] Linguist submission
- [ ] `kryon pkg` prototype

## Q4: Stabilization (`v0.5`)

- [ ] Documentation site and `kryon doc`
- [ ] Online playground
- [ ] Benchmarks
- [ ] Draft language specification
- [ ] Road to 1.0

## Day log

### Day 10 — 28.12.2026
- [ ] C port pushed and pull request opened
- [ ] CI green on Linux, macOS, Windows
- [ ] Compared output with the Python prototype
- [ ] README.md and ROADMAP.md pushed
- Next: close Q1 issues, plan `v0.1` release
