---
major: 3
number: 4
title: Turf as a first language
description: Let a first program contain only what it does, with statements that run without `main`, variables without a keyword, values inside strings, and lists without an import; and make "easy to learn" a principle of the Constitution.
status: draft
date: 2026-12-26
authors:
  - Turf Team
discussion: https://github.com/turf-lang/turf-lang/discussions/412
---

## What Turf 3 is for

**Programming should be easy to learn. And you shouldn't have to switch languages when you get good at it.**

1. **Approachable.** Made to be a child's first programming language.
2. **Capable.** Native speed, and control over memory when you need it.
3. **Clear and safe.** Mistakes are caught early and explained in plain words.

This proposal is about the first of the three. The other two are what it must not cost. Its rule for every choice below is one sentence: **make the easy things easy, and make mistakes difficult to make.**

## Summary

Turf should be a language a child can learn first, and keep using as an adult. This proposal removes what a beginner has to write before they know what it means. A small program needs no `main`. A variable needs no keyword and no type. A function that returns nothing does not have to say so. A value can be written inside a string. A `List` can be written as `[1, 2, 3]`, and the standard collections need no import. A range that counts the wrong way runs zero times. It also amends the Constitution, for the first time, with a ninth principle, "Easy to learn, all the way down", so that later proposals are held to the same test.

Everything here except the range rule accepts programs that are errors today. It ships in 3.0.0.

## Motivation

This is a first program that prints three scores, in Turf 2.4:

```turf
import list::List;

fn main(): int {
    immut scores: List<int> = List::from([90, 72, 85]);
    for i in 0..scores.length() {
        printline((scores[i] to string) + " points");
    }
    return 0;
}
```

And in Python:

```python
scores = [90, 72, 85]
for score in scores:
    print(f"{score} points")
```

Before the Turf version prints anything, its author has met modules, functions, return types, generics, static methods, indexes, casts and exit statuses. Each has a good reason to exist. None is a reason a ten-year-old can use on the first day, so a teacher has to say "ignore this for now", line after line.

Python became the usual first language in part because it never asks for that. Its price arrives later: many mistakes appear only when the line runs, and a fast program often means learning a second language. Turf already checks programs before they run and compiles them to native code. What it lacks is the easy beginning.

## Design

The same program under this proposal:

```turf
scores = [90, 72, 85];

for score in scores {
    printline(f"{score} points");
}
```

`scores` is an immutable `int[3]`: its type, its size and the fact that it never changes are known before the program runs, and none of them had to be written.

A learner meets `List` on the day the scores have to grow, and changes one line:

```turf
mut scores: List<int> = [90, 72, 85];
scores.push(60);
```

`for score in scores` works on an array today, and on a `List` with [TDP-2-011](/tdp/2-011/), which is not part of this proposal.

### 1. Programs without `main`

The file given to `turf run` or `turf build` may have statements at its top level. They run in order, from top to bottom, as the body of a `main` the author did not write. Reaching the end exits with status 0.

```turf
fn square(x: int): int {
    return x * x;
}

printline(square(7));
```

- **Declarations keep their meaning.** Functions, structs, enums and imports are declared as they are today, and a function can be called above the line that declares it.
- **Variables at the top level.** An `immut`, or a variable with no keyword, whose initializer is a constant is a module constant, and functions can use it. Any other is a local variable of the program's body. A function that names one is an error whose hint says to pass it as a parameter. Turf still has no mutable global variables.
- **One or the other.** A file with top-level statements and a `main` is an error that shows both places.
- **Only the program's own file.** An imported module with top-level statements is an error, so importing a module never runs code.
- **`return` and `try`** at the top level are errors. The hint for the first shows how to write `main`; the second follows the rule `main` has today, that an error is handled where it happens.

When a program outgrows this, its statements move inside `fn main() { }` unchanged.

### 2. A function that returns nothing

A function or method with a body may leave out its return type, which means `: void`:

```turf
fn greet(name: string) {
    printline(f"hello {name}");
}
```

- It never means "work it out". A `return` with a value in such a function is an error, and its `Fix:` writes the return type when the value's type is known.
- `main` follows the same rule, so `fn main() { ... }` is `fn main(): void { ... }`, which already compiles.
- An `extern fn` still writes its return type, since there is no body to check it against.
- A lambda keeps the rule of [TDP-2-009](/tdp/2-009/): its left-out type comes from where it is used.

### 3. Values inside strings

A string that starts with `f"` may contain expressions in braces:

```turf
printline(f"{name} scored {total / count} points");
```

- `f"{score} points"` means `(score to string) + " points"`. Whatever `to string` accepts can go in the braces, and whatever it rejects is an error that points inside the string.
- `{{` and `}}` write a brace. An ordinary `"..."` string never changes meaning.
- The braces hold one expression. There are no width or precision codes; a function call does that work.
- An `f"..."` allocates the string it makes, as `+` does.

### 4. Variables without a keyword

`scores = [90, 72, 85];` creates `scores` when nothing of that name exists. It is immutable, and its type comes from the value. `mut` marks the variables that change. The form is defined in [TDP-2-034](/tdp/2-034/), and this proposal depends on it.

It is easy to write, so it has to be hard to get wrong. Each of these is caught before the program runs:

| Mistake | What Turf does |
|---|---|
| `totl = total + 1;` for `total`, and `totl` is never used | An error: "Did you mean `total`?" |
| `total = total + score;` after `total = 0;` | An error whose `Fix:` adds `mut` to `total = 0;` |
| `total = "none";` after `mut total = 0;` | An error, because `total` is an `int` |
| Using a variable created inside an `if` after that `if` | An error that shows the line to write before the `if` |

### 5. Lists written as `[1, 2, 3]`

Where a type is expected and that type has a static `from` method taking an array, an array literal is accepted and passed to it:

```turf
scores: List<int> = [90, 72, 85];   // List<int>::from([90, 72, 85])
```

- The rule reads the type's declaration and never its name, so a user's own collection works the same way.
- It applies to a literal only. An array variable is never converted silently.
- Turf 3 stops filling in type arguments that a call leaves out: `List::default()` becomes `List<int>::default()`. That rule is about calls. Here there is no call to complete, and the type arguments are already written once, in the type.
- The written type is what makes it a list. `scores = [90, 72, 85];` is an `int[3]`, with no allocation.
- `push` on an array is an error today, and its hint does not mention `List`. It becomes: "`scores` has a fixed size. To add to it, write `mut scores: List<int> = [90, 72, 85];`."

### 6. Collections without an import

`List`, `Map`, `Set`, `Stack` and `Queue` join the prelude, so they can be named without an import, as `printline` can.

- The prelude is looked at last, as it is today. A program's own `List`, or one it imports, is the one it gets.
- A program that uses none of them has none of them in its executable.
- Only these five names join. Every other module is still imported.

### 7. A range that counts the wrong way

`for i in 5..1` runs zero times. Today it counts up from 5 and never reaches its end. The compiler already warns when it can see both bounds; it cannot see them in `for i in 0..n` when `n` turns out to be negative. A step that moves away from the end is treated the same way. Counting down stays explicit: `for i in 5..1 step i--`.

This is the one part that changes what an existing program does. It needs an entry in the 3.0 breaking register, and a warning in 2.x first.

### Teaching order

The documentation gains a path that introduces one idea at a time: print, variables, `if`, loops, functions, lists, structs. `main`, exit statuses, modules, references and `unsafe` come after a learner has written programs worth organizing. Error messages in the first chapters are part of the lesson and are reviewed as text for a beginner.

### Release

Parts 1 to 6 are additive, and [TDP-2-020](/tdp/2-020/) keeps additive features out of 3.0.0. This proposal is its one exception: all seven parts ship in 3.0.0, so that Turf 3 is easy to learn on the day it comes out. Parts 1 to 6 are finished before the first release candidate.

## Constitution amendment

With this proposal we, the maintainers of Turf, amend the Constitution for the first time since it was written in October 2026. It says its principles are "changed rarely and openly, with the reasoning published", and this is that reasoning: the eight principles protect a program's safety, speed and stability, and none of them protects the person learning to write one. A goal the Constitution does not name is a goal every other proposal can overlook.

The amendment takes effect when this proposal is accepted. It has three parts, and no existing principle is altered or renumbered.

**A ninth principle, after VIII:**

> ### IX. Easy to learn, all the way down
>
> Easy things are easy, and mistakes are difficult to make. A first program contains only what it does. Each further idea is learned when it is needed and not before, and what was learned first stays true. Turf prefers words to symbols, and one clear way to several. A beginner should be able to read a line aloud and be right about what it does. Making something easy never hides what it costs or how it can fail.

**The first paragraph of the Preamble:**

> Turf is a compiled, statically typed language that can be someone's first and need not be replaced by their second. It offers native speed and memory safety without having to learn an ownership calculus, to a child writing a first program and to an engineer writing a system. It is built on the belief that a language earns trust through guarantees it can demonstrate, not through features it can list.

**"Where Turf Sits", which today describes Turf through Rust, C and Go, becomes:**

> Turf is one language from the first program to the last. A beginner starts with a few words and is told about a mistake before the program runs, in a message written to teach. An engineer reaches references, memory layout and foreign code in the same language, each visible where it is used. The programmer's effort goes to the problem and not to the memory model. Where another language is the better tool, we say so.

## Constitution check

- **I. Safe by default, unsafe by declaration.** No new form skips a check. Top-level variables cannot become mutable globals.
- **II. Native performance, with costs you can read.** An array literal with no type written never becomes a `List`. An `f"..."` allocates and is marked by its `f`. A list literal allocates only where a list type is written. The rest is resolved at compile time.
- **III. The compiler is the authority.** Each form has one meaning, fixed by rules in the compiler. Types are checked as strictly as in the long form.
- **IV. Nothing crosses a boundary implicitly.** Importing a file never runs code. A function cannot see the program body's variables. The prelude is the one set of names a file gets without importing, and five are added to it. `try` at the top level is an error, so no failure disappears.
- **V. A few general mechanisms, not many special cases.** The return type rule covers every function and not only `main`. The list rule covers every type with a matching `from`. Programs without `main` are a special case, confined to one file per program.
- **VI. It works when you install it.** One file with one line runs. The first hour is spent on the program.
- **VII. Stability is a promise.** Parts 1 to 6 accept programs that are errors today. Part 7 goes through the breaking register with a warning first.
- **VIII. A claim is not true until it is demonstrated.** "Easy" is a claim. See Verification.

The Non-Goals hold: no borrow checker, no no-runtime targets, no AI in the compilation path.

## Migration

Parts 1 to 6 break nothing, and no program has to adopt them. For part 7, a loop that relies on running past its end is rewritten as `while true`. The 2.x warning finds loops with constant bounds; a loop with computed bounds that relied on it needs a debug check to be found.

## Verification

- **Same program.** Each new form compiles to the same checks and output as its long form: top-level statements against `main`, `f"..."` against `to string` and `+`, a literal against `from`.
- **Nothing else changes.** The 2.0 compatibility corpus passes unchanged under parts 1 to 6.
- **The prelude.** A program that declares or imports its own `List`, `Map`, `Set`, `Stack` or `Queue` compiles as before. The time to compile a one-line program and the size of its executable are measured before and after.
- **Errors.** Every error named above, and every row of the table in part 4, has a test for its code, its position and its hint, including one inside the braces of an `f"..."`.
- **Tools.** The formatter, the language server and the editor grammars handle every form before it ships.
- **The textbook test.** The exercises of the first chapters of an introductory Python course are written in Turf. For each, count the ideas a learner must be told to ignore. The target is none.
- **Real learners.** People who have never programmed, children among them with the consent of their parents and school, work through the first chapters while we record where they stop and which messages help. The results are published whatever they show. Until then, Turf does not claim to be easy for children.

## Drawbacks

- **A bigger prelude.** The compiler reads five more modules for every program unless it loads them on first use.
- **Two shapes of program.** A reader meets files with `main` and files without. The rule against having both keeps each file in one shape.
- **A forgotten return type is caught later.** Today it is an error at the signature. Under this proposal it is an error at the first `return` with a value.
- **Leaving out a type means two things.** On a function it means `void`; on a lambda it means "from where it is used".
- **An `f` is one more symbol.** It is kept because `"{"` is ordinary text in existing programs.
- **3.0.0 grows.** It would otherwise contain only breaking changes, so there is more to test before it ships.
- **The language grows** to make its beginning smaller. Every form here has a long form that stays valid.

## Alternatives

- **Do nothing, and teach around it.** Every course would open with lines to ignore.
- **A separate beginner's language or mode.** Rejected. Learners would have to leave it, and what they learned first would stop being true.
- **Leave types out everywhere, as Python does.** Rejected. Finding mistakes before the program runs is what Turf can offer a beginner that Python does not.
- **Blocks by indentation.** Rejected. It would be a second syntax for every construct, and braces survive copying and formatting.
- **Every string takes `{value}`.** Rejected. It changes the meaning of existing strings.
- **`[1, 2, 3]` is always a `List`.** Rejected. It breaks existing arrays and allocates where nothing says so.

## Unresolved questions

- **The check for part 7.** Which 2.x minor carries the check that finds wrong-way loops whose bounds are known only at run time?
- **Constants in a program without `main`.** Is "a variable with a constant value is visible in functions, any other is not" clear to a beginner, or should no top-level variable be visible in a function?
- **Semicolons.** Beginners forget them. Making them optional can silently change where a statement ends, so it needs its own proposal and evidence from the learner study.
- **`otherwise`** ends both the `give` expression and a `compare`. Is one of them renamed?
- **One taught spelling.** `fn` or `function`, `mut` or `mutable`: the documentation should choose one.
