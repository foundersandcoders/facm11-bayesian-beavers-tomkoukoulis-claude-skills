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
9. **Keep every fact a reader needs.** Rewriting a docstring or comment often drops a sentence that states real behaviour, such as "a tool error is sent back to the model so it can retry". Before you delete a sentence, check whether it is a fact. If it is, move it to the name or comment it belongs to, and do not lose it. Readers need it more than a shorter docstring.
10. **Keep names that tests import or patch.** A private name such as `_unwrap`, or a module attribute such as `MCPToolset` that tests monkeypatch, is part of how the code is tested. Renaming it breaks the tests and tells you nothing about readability. Keep it, and improve its docstring instead.
11. **Do not reassign a parameter to a new meaning.** `url = url if url is not None else default()` makes the reader track two meanings for one name. Use a new local name, such as `server_url`.
12. **Docstrings are not free.** In a pydantic model, a class docstring becomes a `description` in the JSON Schema. If that schema is sent to a language model, the docstring changes what the model sees. Treat it as a behaviour change and report it.
13. **Substance over length.** More lines is not a problem in itself. Extracting a named step is worth doing when it makes a rule visible. Shortening the file is not a goal. Ousterhout's test (*A Philosophy of Software Design*) is depth: a module or function should give the reader a simple interface in return for hidden complexity. Shallow helpers, whose interface is as complicated as their body, make a reader jump between places and make the code harder to read.
14. **Helpers carry their own rules, so test them.** Each helper you extract is a place where a rule can break. Before you rely on a helper, check that the tests exercise both sides of its branches. If they don't, report the gap. Do not write the tests.
15. **Comments on constants must match the code.** A comment that describes a constant as "per run shown" when the code multiplies it by a limit is worse than no comment. Check every comment against the expression it describes.
16. **Replace sentinel defaults with named sentinels.** A default such as `"x"` in `getattr` looks like a value. Use a named sentinel object, such as `_MISSING = object()`, so that "missing" is distinct from every real value.
17. **Prefer real types to `Any`.** If the type of a parameter or return value is known, say so. `Any` hides what the reader needs to know.
18. **Check every factual claim you write.** A new comment or docstring is a claim about the code or the library. Check it against the source before you keep it. In the harness experiment, a comment said one exception was a subclass of another, and a docstring said an error message was safe to show a user. Both were wrong. Check exception hierarchies, return values and error text by running them, not from memory.
19. **Merge duplicate call sites only when the output is the same.** Several copies of one call with the same shape can become one helper. Before you merge them, check that every argument the old copies left out gets the same result when the helper passes `None` or a default. In the harness, the activity-feed helper was equal to the old dicts only because the feed treats a missing key and a `None` value the same way.
20. **Keep side-effecting duplicates and report them.** If the same call runs twice and each run has a side effect, such as a network fetch or a logged warning, do not merge the two calls during a readability change. Report the duplication and let the user decide, because merging changes behaviour.
21. **Order-dependent handlers need a comment that matches the hierarchy.** When `except` clauses depend on order, the comment must state the real subclass relation, not a guess about it. Check it with `issubclass` or the class's `__mro__`.

## Coverage gate

Readability changes are only safe when tests would catch a behaviour change. Before any edit, check that the code the user asked about is well tested. If it is not, stop and tell the user. Make no changes and write no tests.

The gate passes only when all three hold:

1. **The suite passes on the unchanged code.** Run the project's tests for the scope. A failing test is a bug or a broken baseline. Stop and report it.
2. **Coverage is extensive.** Use the project's coverage tool for each in-scope file. Require at least 90% branch coverage, or line coverage if the tool has no branch mode. Report the figures per file. If the project has no coverage tool, say so and check the next condition by reading.
3. **Every public name in scope is tested.** A public name is a function, class, method or field that other code or a user can call or read. For each one, find a test that calls it and checks its result, including its error paths. A name that is only executed by other tests does not count as tested.

If any condition fails, stop. Report which condition failed, the figures or names that failed, and the files and tests that already exist. Ask whether the user wants to add tests first, or to proceed knowing the gap. Do not proceed on your own.

The 90% figure is a default. If the project or the user sets a different threshold, use theirs and say so in the report.

Before you report a gate failure, check the project's other branches. A test that closes a gap may already exist on a branch that has not been merged yet. If you find one, run the suite on that branch, in a clone outside the current worktree, and report its results. Do not write the test yourself.

Run the suite on the code you are changing, not on a copy with other changes in it. Keep scratch copies outside the repository, and record which commit you tested.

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
6. Compare the public output before and after, not just the tests. For data shapes, compare the generated JSON Schema or API output, ignoring `description` keys if you only want to see structural changes, and report the description changes separately. Diff the source too, and confirm that every changed line is a name, a comment, a docstring or a formatting change. Any other change is a behaviour change, and you should revert it.
7. Check for lost facts. For every sentence removed from a comment or docstring, find where the same fact now lives. If it lives nowhere, put it back.
8. If you find a bug at any point, stop, leave the code as it is, and report the bug and where it is. Do not fix it.
9. Stop when the next change would not make the code clearer. Readability is not the goal of fewer lines, and not every name is needed.

## Check

- The coverage gate passed, and its figures are in the report.
- No bug was fixed, and no test was written.
- Every remaining comment explains why, or documents a public contract.
- Each new name is used more than once, or it says something the expression does not.
- No universal constant or literal is hidden behind a name that adds nothing.
- Names that external systems depend on are unchanged.
- Tests pass, or you state which checks you could not run.
- Every fact removed from a comment or docstring is stated somewhere else, or was not a fact.
- Names that tests import or patch are unchanged.
- No parameter is reassigned to a new meaning.
- Every changed source line is a name, comment, docstring or formatting change.
- Long lines are wrapped to the project's style, or you state that you left them.
- Every new helper is deep: it hides a rule or a piece of complexity that a reader would otherwise have to hold in their head. A helper that only shortens a function, and whose body is as clear as its name, is shallow. Inline it.
- Every name matches what the code does. "Keep" means the first value wins; "apply" or "update" means the latest value wins.
- Every factual claim in a new comment or docstring was checked against the source or the library.
- Every merged call site gives the same output as the copies it replaced, including for missing or `None` arguments.
- Every side-effecting duplicate that remains is reported, not silently merged.

## Report

Give the user a short list: each change, what it was, what it is now, and why. Name anything you chose not to change and why. Say which checks ran.

## Worked example

Two experiments, both from the `meet_me_halfway_harness_tom` package. The experiment files are local and untracked, under `experiments/`, so the paths below are not in the repository.

- **`schemas.py` (39 lines, pydantic).** The first draft named every constant and added two type aliases. Review removed the latitude and longitude constants and the aliases, because each was used once and the names added nothing. It kept the participant limits, the preference limit and the long place-id description. Field names stayed the same. The schema tests passed, and the JSON Schema matched the original except for added class docstrings, which become model descriptions. Lesson: check docstring changes in any model sent to a language model.
- **`mcp_tools.py` (56 lines).** Renamed a reassigned `url` parameter to `server_url`, moved the `_unwrap` comment into a docstring, and shortened the module docstring. All 140 tests passed, and coverage stayed at 100% line and branch. Lesson: the module docstring dropped a fact that the MCP tool-retry behaviour depends on ("a tool error is sent back to the model so it can retry"). Move that fact next to the constant it describes, `MCP_TOOL_RETRIES`, rather than deleting it. A long log line (106 characters) was left unwrapped. Lesson: a passing suite does not catch lost facts, so do the sentence-by-sentence check.

- **`observability.py` (236 lines, Langfuse tracing and activity feed).** The rewrite split the 90-line fetch loop into named steps, replaced a `"x"` sentinel with `_MISSING`, and moved the merge rules into `_merge_by_trace` and `_fill_gaps`. All 140 tests passed, and no public name changed. Review found four things to fix, which are now principles above: a helper named `_keep_error` actually overwrote the value (last error wins), so it should have been named as an update; a constant's comment described the wrong formula; some helpers were typed as `Any`; and four branches of the new helpers had no test. The rewrite is 320 lines against 236. That is acceptable, because the extra lines are named steps with rules, but only the helpers that hide a rule earn their place.

- **`harness.py` (349 lines, agent run and error mapping).** The rewrite split `run()` into three paths (mock, untraced and traced), merged five copies of the activity-feed call into one helper, and moved the flush and trace-id logic into small helpers. All 143 tests passed on the fix branch, with 100% line and branch coverage. Review found two errors in new text: a comment claimed one exception subclassed another (it doesn't; the real rule is that the specific errors come before `ModelAPIError`), and a docstring said an error message was safe to show users, which some messages are not. Both are now principles above. The rewrite also found a side-effecting duplicate, a Langfuse prompt fetched twice in one traced run, which it reports rather than merges. The gate initially failed on `DEFAULT_MODEL`. A fix on another branch, `tomkoukoulis-20261130-2-harness-empty-env-fallback`, adds the test, and running the suite there cleared the gate. Lesson: check other branches before reporting a gap.

Also from these runs: the `config.py` check found a bug (unused constants with a default that disagrees with `observability.py`), so the skill stopped there. The `harness_tom` package's own pytest config lacks `asyncio_mode=auto`, so a plain `pytest` run fails 33 async tests on unchanged code. Under this skill, report that rather than fixing it.

## Sources

- Martin Fowler, *Refactoring* (comments as a smell; Inline Variable, Inline Function, Introduce Explaining Variable, Extract Function, Rename; Speculative Generality).
- Dustin Boswell and Trevor Foucher, *The Art of Readable Code*.
- Raymond P.L. Buse and Westley Weimer, "A Metric for Software Readability" (2008/2010), on what human readers judge readable.
- Fowler's *Code Craftsmanship* material and other readability work are not yet covered here. Add them only after reading them.
