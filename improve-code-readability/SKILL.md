---
name: improve-code-readability
description: Make existing code easier to read without changing what it does. Use when the user asks to make code readable, clearer, cleaner or self-explanatory, to tidy or simplify a module, to remove unnecessary comments, names or constants, or to review code for readability. Stops first if test coverage is lacking, and never fixes bugs or writes tests. Covers names, comments, functions, variables, constants, types and data shapes, following Martin Fowler's refactoring ideas and readability research. Draft: built from a worked example, not yet tested on other code.
---

# Improve Code Readability

## Goal

Make the code say what it does, so a reader can follow it without a comment, a debugger or the author. Behaviour must not change. Every change should make the code easier to read, not just different.

## Principles

1. **Names carry the meaning.** If a comment explains a name, rename the thing. Fowler's advice from *Refactoring*: when you feel the need to write a comment, first refactor so the comment becomes superfluous.
2. **Keep only comments that explain why.** A comment can say why code does something non-obvious: a workaround, a constraint, a business rule, a link to a spec. A comment that says what the code does is a missing name or a missing function.
3. **A name must earn its place.** Introduce a name only when it says something the expression does not. Fowler's *Inline Variable* and *Inline Function* remove names that add nothing. A name used once that repeats its own value is noise.
4. **Name the rule, not the number, when the rule could change.** A limit that the product or a regulator sets, such as a maximum batch size or participant count, deserves a name, especially if other code or tests refer to it. A physical or mathematical constant that cannot change, such as the limits of latitude (90 and 180), stays as a plain literal in the code that uses it, because naming it adds indirection without adding meaning.
5. **Do not add a layer that nothing needs yet.** Fowler calls unused generality *Speculative Generality*. A type alias, constant or helper used once, with no second use planned, is usually that.
6. **Keep the names external systems use.** Field names in data shapes, API payloads, database columns and CLI flags are part of the contract. Improve their documentation, not their names, unless the user agrees to a breaking change.
7. **Do not change behaviour, and do not fix bugs.** If you find a bug while reading, stop, change nothing, and tell the user what you found and where.
8. **Do not write tests.** This skill changes how code reads. If the code lacks tests, the coverage gate below stops the work. It does not create them.

## Coverage gate

Readability changes are only safe when tests would catch a behaviour change. Before any edit, check that the code the user asked about is well tested. If it is not, stop and tell the user. Make no changes and write no tests.

The gate passes only when all three hold:

1. **The suite passes on the unchanged code.** Run the project's tests for the scope. A failing test is a bug or a broken baseline. Stop and report it.
2. **Coverage is extensive.** Use the project's coverage tool for each in-scope file. Require at least 90% branch coverage, or line coverage if the tool has no branch mode. Report the figures per file. If the project has no coverage tool, say so and check the next condition by reading.
3. **Every public name in scope is tested.** A public name is a function, class, method or field that other code or a user can call or read. For each one, find a test that calls it and checks its result, including its error paths. A name that is only executed by other tests does not count as tested.

If any condition fails, stop. Report which condition failed, the figures or names that failed, and the files and tests that already exist. Ask whether the user wants to add tests first, or to proceed knowing the gap. Do not proceed on your own.

The 90% figure is a default. If the project or the user sets a different threshold, use theirs and say so in the report.

## Method

1. Confirm the coverage gate passes. Stop here if it does not.
2. Read the whole unit (module, class or function) before changing anything. Note what it does and what depends on it.
3. Run the existing tests, or the type checker or linter if there are none, to get a baseline. This is the same run as the gate's first condition, so reuse its result.
4. List what hurts reading, in this order:
   - comments that restate code,
   - names that are short, vague or misleading (`d`, `tmp`, `data`, `handle`),
   - long functions with sections that have their own purpose,
   - long expressions that need a name to be read,
   - magic numbers and strings, using principle 4 to decide which to name,
   - unused or single-use names, using principle 3.
5. Make one kind of change at a time, and run the tests after each group. Good single steps:
   - *Rename Variable* or *Rename Function*, so the name states the meaning.
   - *Extract Function*, named after the comment it replaces.
   - *Introduce Explaining Variable*, for a long expression.
   - *Inline Variable* or *Inline Function*, when a name adds nothing.
   - Move a long literal, such as a description string, out of the line that uses it, when it makes that line hard to scan.
6. Compare the public output before and after, not just the tests. For data shapes, compare the generated JSON Schema or API output. Report any difference, even one that only adds documentation.
7. If you find a bug at any point, stop, leave the code as it is, and report the bug and where it is. Do not fix it.
8. Stop when the next change would not make the code clearer. Readability is not the goal of fewer lines, and not every name is needed.

## Check

- The coverage gate passed, and its figures are in the report.
- No bug was fixed, and no test was written.
- Every remaining comment explains why, or documents a public contract.
- Each new name is used more than once, or it says something the expression does not.
- No universal constant or literal is hidden behind a name that adds nothing.
- Names that external systems depend on are unchanged.
- Tests pass, or you state which checks you could not run.
- The result is shorter to read aloud than the original. If it is not, reconsider.

## Report

Give the user a short list: each change, what it was, what it is now, and why. Name anything you chose not to change and why. Say which checks ran.

## Worked example

`experiments/readable-schemas/schemas.py` in the `comments-to-names-skill` branch, from a 39-line pydantic module. The first draft named every constant and added two type aliases. Review removed the latitude and longitude constants and the aliases, because each was used once and the names added nothing. It kept the participant limits, the preference limit and the long place-id description. Field names stayed the same. The schema tests passed, and the JSON Schema matched the original except for added class docstrings, which become model descriptions. Check that before shipping docstrings in any model that is sent to a language model.

## Sources

- Martin Fowler, *Refactoring* (comments as a smell; Inline Variable, Inline Function, Introduce Explaining Variable, Extract Function, Rename; Speculative Generality).
- Dustin Boswell and Trevor Foucher, *The Art of Readable Code*.
- Raymond P.L. Buse and Westley Weimer, "A Metric for Software Readability" (2008/2010), on what human readers judge readable.
- Fowler's *Code Craftsmanship* material and other readability work are not yet covered here. Add them only after reading them.
