# RFC 0001: if / else and while

- **Status:** Draft
- **Date:** 31.12.2026
- **Target:** `v0.2`

## Summary

Add conditionals, loops, and `{ }` blocks with their own scope. Replace the
"free all strings at exit" approach with reference counting first.

## Syntax

```
let mut x = 0;
while x < 3 {
    if x == 0 {
        "start";
    } else if x == 1 {
        "middle";
    } else {
        "end";
    }
    x = x + 1;
}
```

```
statement := "let" ... | assignment | expr ";" | if | while
if        := "if" expr block ["else" (if | block)]
while     := "while" expr block
block     := "{" statement* "}"
```

- No parentheses are needed around a condition. `(x < 3)` still works,
  because it is an ordinary expression.
- Braces are required, so there is no "dangling else" problem.
- No `;` after a closing brace.

## Semantics

- A condition must be a `bool`. `if 1 { }` is a runtime error.
- `if` and `while` are statements. They do not produce a value.
- Each block has its own scope. A `let` inside it disappears at `}`.
- A block can read and assign outer variables. Assigning needs `mut`.
- Expression statements print their value inside blocks too, so a loop
  prints once per pass.
- `break` and `continue` are not part of this RFC.

## String memory

Today every string lives until the program ends. In a loop, memory would grow
without limit.

Proposal: reference counting.

- A string is `{ refcount, length, bytes }`.
- Storing it in a variable adds a reference.
- Overwriting a variable or leaving a scope drops a reference.
- Temporary results are released after each statement, also on errors.

Kryon strings cannot point to other values, so reference cycles cannot occur.
If lists or structs are added later, this decision must be reviewed.

## Changes

1. Reference-counted strings (separate pull request, no new syntax).
2. Parser: blocks, `if`, `while`. Nesting depth is limited, as for
   expressions.
3. Evaluator: scopes (remember the variable count, pop back to it at `}`).
4. REPL: braces already continue an entry. An `else` typed on a new line
   after `}` would arrive too late, so it must be written as `} else {`.
5. `reference/interpreter.py`, `docs/language.md`, and tests.

## Tests

- Both branches of `if`, and `else if` chains
- A loop that runs zero times, and one that runs many times
- Variables that leave scope
- Non-bool conditions
- A long string-building loop under AddressSanitizer

## Open questions

1. Should a new `let` inside a block be allowed to hide an outer variable?
   Proposed: yes, as in the rest of the language.
2. Should the reference interpreter be kept, not that the C version is the
   main one?
