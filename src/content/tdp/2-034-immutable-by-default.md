---
major: 2
number: 34
title: Immutable by default
description: "A local declared with no keyword, `limit: int = 10;`, is immutable; `mut` marks the ones that change, and `immut` stays valid with the same meaning."
status: draft
date: 2026-11-29
authors:
  - Turf Team
discussion: https://github.com/turf-lang/turf-lang/discussions/380
---

## Summary

A local variable is declared with one of four keywords today: `mut`, `mutable`, `immut` or `immutable`. This proposal adds a fifth form with no keyword. `limit: int = 10;` declares an immutable local, just as `immut limit: int = 10;` does. `mut` stays the one word that marks a variable that changes. `immut` and `immutable` keep compiling with exactly the meaning they have now, so nothing breaks and the change can ship in a 2.x minor. A new allow-by-default warning, "this `mut` is never changed", points to the declarations that could drop their `mut`.

## Motivation

Most locals are given a value once and never changed. Turf makes the author choose a keyword for every one of them, and the two choices cost the same to type. So nothing nudges a beginner toward the safer one, and `mut` ends up being written everywhere "just in case". The explicit pair was never chosen for its own sake. It replaced the C-style `<type> <name>` form, which was ambiguous to parse, and it gave every declaration a keyword the parser and the diagnostics could anchor on.

With immutable as the default, the exceptions are the declarations that need a word. Changing state becomes the visible case. A reader scanning a function sees `mut` only where something actually changes. A beginner who forgets `mut` gets E060, which already names the fix.

The compiler gains no speed from this, and this proposal does not claim it. Codegen does not read whether a local is `mut` or `immut`. Every local becomes SSA values in LLVM either way, and LLVM sees on its own that a value is never reassigned. What `immut` buys is checks: E060 (assigning to it), E141 and E144 (an immutable array passed to a function that changes it, or given a mutable view) and E190 (a write through a pointer into one). Those checks stay exactly as they are. The proposal only makes them the default.

## Design

```turf
fn main(): int {
    limit: int = 10;            // immutable, the same as `immut limit: int = 10;`
    ratio: guess = 0.5;         // immutable, type from the initializer
    mut total: int = 0;         // changes, so it says `mut`
    for i in 0..limit {
        total = total + i;
    }
    immut scale: int = 2;       // still valid, still immutable
    return total * scale;
}
```

### The keyword-less declaration

```text
<name> : <Type> = <expr> ;
```

- A statement that starts with an identifier followed by a single `:` (not `::`) is a declaration. Today such a statement is a syntax error (E102, "I expected a `;`"), so no program that compiles now changes meaning.
- The variable is immutable, with every rule `immut` has. It must have an initializer (E128). Assigning to it is E060. An array declared this way is covered by E141, E144 and E190.
- The type may be `guess`, as for any local. The type cannot simply be left out: `limit = 10;` is an assignment, and it stays one.
- It declares locals only. Parameters, struct fields, `for` variables, pattern bindings and module constants keep their current rules (see Unresolved questions).

### `mut`, `immut` and the new warning

- `mut` and `mutable` are unchanged.
- `immut` and `immutable` are unchanged. They are valid in every release, and no warning fires on them by default.
- **New warning: this `mut` is never changed.** A `mut` local that is never assigned after its declaration, never passed where it could be changed, and never borrowed mutably gets a warning. Its `Fix:` deletes `mut `. Following the contract (TDP-2-003), it starts at `allow` and is moved to `warn` only after field time with no reported false positive.

### Diagnostics

- **E060 on a keyword-less local.** The `Fix:` inserts `mut ` before the name, where today it replaces `immut` with `mut`. The label reads "declared here (immutable by default)".
- **A keyword-less declaration of a name already in scope.** For example, `total: int = 5;` written where `total = 5;` was meant. The shadowing warning E152 fires as it does today, and its hint adds: "To change `total`, write `total = 5;`."
- **An assignment to an undeclared name.** The hint offers `x: int = 5;` alongside `mut x: int = 5;`.

## Constitution check

- **I. Safe by default, unsafe by declaration.** Strengthened. Mutation becomes the declared case, and the default is the one that cannot change by accident.
- **II. Native performance, with costs you can read.** Not affected. The generated code is the same, and the proposal claims no speed-up.
- **III. The compiler is the authority.** Not affected. The same checks decide what may change. The new warning and its `Fix:` come from the compiler.
- **IV. Nothing crosses a boundary implicitly.** Not affected. Locals cross no boundary, and module constants are unchanged.
- **V. A few general mechanisms, not many special cases.** One immutability rule, now with a shorter spelling. The new form adds no new rules, only a fifth spelling of an existing declaration. See Drawbacks.
- **VI. It works when you install it.** Not affected.
- **VII. Stability is a promise.** Additive. The new form is an error today, `immut` is never removed, and the new warning starts at `allow`.
- **VIII. A claim is not true until it is demonstrated.** See Verification. The proposal makes no performance claim, so there is no benchmark to run.

The Non-Goals hold: no borrow checker, no no-runtime targets, no AI in the compilation path.

## Migration

Nothing breaks. Existing code keeps compiling unchanged. A project that wants the shorter style enables the new warning and applies its fixes. `turf migrate` can also offer an opt-in rewrite of `immut x` to `x`, but it never runs that rewrite by default.

## Verification

- **Parser.** A keyword-less declaration parses for every primitive type, for arrays, generics, `guess`, `!T` and function types. Every statement form that starts with an identifier (an assignment, a call, `m::f()`, a method call, an index) still parses as before. The 2.0 compatibility corpus (`tests/compat/2.0/`) passes unchanged.
- **Equivalence.** For each test that uses `immut`, the keyword-less spelling gives the same diagnostics and the same output.
- **Diagnostics.** E060, E128, E141, E144, E152 and E190 fire on the keyword-less form, with the new `Fix:` lines, and each fix is checked by the `Fix:` checker.
- **The new warning.** Run it over the standard library, the tests, the showcase and the examples, and review every hit for false positives before it moves from `allow` to `warn`.
- **Tooling.** Run the same parser tests over the LSP (hover, rename, go to definition) and over the tree-sitter grammar.

## Drawbacks

- **Five spellings of a declaration.** A reader meets `x: int`, `immut x`, `immutable x`, `mut x` and `mutable x`. Formatter and style guidance can steer projects to one style, but the language keeps all five.
- **A declaration without a keyword is easier to miss.** `x: int = 5;` sits one character away from `x = 5;`. E152 and the new hints cover the common confusion, but a reader no longer gets a keyword at the start of every declaration.
- **The documentation changes its teaching order.** Tutorials and the variables page lead with the keyword-less form and introduce `mut` second. Every example program is reviewed.

## Alternatives

- **Do nothing.** Keep the explicit pair. It is clear and costs nothing, but it leaves mutable-everywhere as the path of least resistance.
- **Make bare `immut` the default by removing `immut`.** Rejected. It would be a 3.0 breaking-register entry with churn in nearly every file, for no safety gain over this proposal.
- **A new keyword, such as `let x = 5;` with `let mut`.** Rejected. It adds a reserved word, which TDP-2-020 expects to stay empty in 3.0. It also gives Turf a sixth spelling instead of a fifth.
- **Let the project configure the default mutability.** Rejected. The same source file would mean different things in different projects, so neither a reader nor a code snippet could tell what a declaration does without the manifest.
- **Make parameters immutable too.** Deferred. Parameters are mutable copies today, and assigning to one compiles. Changing that rejects existing programs, so it would need its own entry in the 3.0 breaking register (see Unresolved questions).

## Unresolved questions

- **A form without a type.** Is there a short form like `limit := 10;`, or is `limit: guess = 10;` enough? `:=` would be a new token.
- **Parameters.** Should a later proposal make them immutable, with `mut` to opt in, as a 3.0 register entry? The new warning could measure how often parameters are reassigned in real code first.
- **Module constants.** Should `pub LIMIT: int = 10;` mean `pub immut LIMIT: int = 10;`? TDP-2-025 only just settled `pub immut`, and top-level `mut` stays an error, so the keyword carries no information there.
- **`for` variables.** Pattern bindings are already immutable, but a `for` variable can be assigned in the loop body today (`for i in 0..3 { i = 5; }` compiles). Making it immutable rejects such programs, so it is a 3.0 register entry, like parameters. Until then the rule reads "every local is immutable unless it says `mut`" only for declarations.
- **The release line.** Which 2.x minor carries this proposal.
