# Kryon Roadmap

The public plan for **Kryon** in 2027: the CLI, language features, tooling, and everything around them.

> Kryon is an original programming language (`.kry` files). It is currently **pre-alpha (v0.0.1)**. The first prototype was a tree-walking interpreter written in Python. Starting on Day 2 of this roadmap, the implementation moves to **C**.

This repository holds plans, not code. It shows where Kryon is going, what ships next, and how you can help.

## 2027 at a glance

| Quarter | Focus | Target |
|---------|-------|--------|
| **Q1** | CLI foundation | `v0.1` |
| **Q2** | Language features | `v0.2` |
| **Q3** | Tooling | `v0.3` |
| **Q4** | Stabilization | `v0.5` |

### Q1: CLI foundation
- Port the implementation from Python to C, with a C build system and parity tests
- `kryon run`, `kryon repl`, `kryon --version`, `kryon --help`
- Clear error messages with line and column
- `kryon new` (project template) and `kryon check` (validate without running)

### Q2: Language features
- Modules and `import`
- `enum` and `match`
- `Result` / `Option` for error handling
- Standard library v1: `io`, `fs`, `string`, `math`, `collections`
- `kryon fmt` and `kryon test`

### Q3: Tooling
- Bytecode VM (in C) to replace the tree-walking interpreter
- Language server (LSP) and a published VS Code extension
- Linguist submission for GitHub syntax highlighting
- `kryon pkg` package manager prototype

### Q4: Stabilization
- Documentation site and `kryon doc`
- Online playground
- Benchmarks
- Draft language specification
- Road to 1.0

### Beyond the code
- Community: contributing guide, `good first issue` labels, RFC process
- Distribution: install script, `kryon self-update`, Homebrew / apt packages
- Quality: CI with GitHub Actions, test coverage, automated releases

> Dates and scope are plans, not promises. They will change as Kryon grows.

## What's in this repo

```
roadmap/
├── README.md          # this file
├── ROADMAP.md         # quarterly plan and day log
├── CHANGELOG.md       # what changed in the plan
├── cli/
│   └── commands.md    # CLI commands and their status
├── features/
│   └── language.md    # language features and their status
└── rfcs/              # proposals for larger changes
```

## How to follow along

- **[ROADMAP.md](ROADMAP.md)**: the plan and the daily progress log
- **Milestones** (`v0.1` to `v0.5`): what belongs to each release
- **Projects board**: current status of every item
- **Labels**: `cli`, `lang`, `stdlib`, `tooling`, `docs`

## How to contribute

1. Browse the open issues, or start with `good first issue`.
2. Have an idea for a feature or a CLI command? Open an issue.
3. Larger changes go through an RFC: add a file to `rfcs/` and open a pull request.

## License

MIT (see `LICENSE`).
