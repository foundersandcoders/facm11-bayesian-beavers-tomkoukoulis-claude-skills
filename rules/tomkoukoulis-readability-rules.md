Note: Tom added these rules

# Readability rules for new code

Draft for moving into `.claude/rules/`. Covers code Claude writes from scratch. For reviewing or tidying existing code, use the `improve-code-readability` skill instead.

## 1. Names carry the meaning

If you feel the need to write a comment that explains a name, rename the thing instead. Name variables, functions and classes for what they are or do (`hex_ids_in_radius`, not `h`, `tmp` or `data`).

## 2. Comments explain why, not what

Write a comment only when the reason for a piece of code is not obvious: a workaround, a constraint, a business rule, a link to a spec. A comment that restates the code is a missing name.

## 3. A name must earn its place

Introduce a variable or helper only when its name says something the expression does not. A name used once that repeats its own value adds noise; inline it.

## 4. Name the rule, not the number, when the rule could change

A limit set by the product, a regulator or the data (a maximum batch size, a resolution, a participant count) gets a named constant. A mathematical or physical constant that cannot change (for example 90 and 180 for latitude and longitude) stays a literal.

## 5. No layer before it is needed

Do not add a type alias, constant, wrapper or helper for a single use with no second use planned. Build the smallest structure that does the job.

## 6. Helpers hide a rule

A helper should hide a rule or real complexity, so the reader does not have to hold it in their head. A helper whose body is as clear as its name only moves code around; write the code inline instead.

## 7. Keep external names

Field names in API payloads, data shapes, database columns and CLI flags are part of a contract. Choose them carefully when you create them, and do not rename them later without agreement.

## 8. Types over `Any`

Annotate parameters and return values with the real type. Do not use `Any` where the type is known.

## 9. Use named sentinels

When a value can be "missing", use a named sentinel object (such as `_MISSING = object()`), not a value that looks real (such as `"x"`).

## 10. Do not reassign a parameter to a new meaning

Use a new local name for a derived value. `url = url or default()` makes the reader track two meanings for one name; use `server_url` instead.

## 11. Check every claim you write

Every comment and docstring is a claim about the code or a library. Check it against the source or by running it before you keep it, especially exception hierarchies, return values and error text.

## 12. Docstrings can be part of the behaviour

In a pydantic model, a class docstring becomes the JSON Schema `description`, which a language model may read. Treat its wording as a contract.

## 13. Depth over length

More lines is not a problem in itself. Extract a named step when it makes a rule visible; do not split code just to make functions shorter.

## 14. Test the helpers that hold rules

When a helper holds a rule with branches, give it a test that covers both sides. A helper with no test is a place where the rule can silently break.

## 15. Keep it simple

Prioritise readability, simplicity and maintainability over architectural sophistication and code minimisation. Strongly avoid overengineering. Do not add complexity just because it follows a convention, pattern or widely recommended practice.

- Optimise for human readability, not minimum line count.
- Prefer explicit, straightforward code over clever or compressed implementations.
- Write extra lines when they make the code easier to understand.
- Prefer standard language features over additional libraries and dependencies.
- Avoid unnecessary abstractions, interfaces, wrappers, factories, registries, providers and layers of indirection.
- Do not introduce abstractions for hypothetical future requirements.
- Avoid boilerplate-generating libraries when ordinary, explicit code is clearer.
- Do not split straightforward logic into many tiny methods or classes.
- Reuse existing code where it fits, but do not build generic frameworks for an isolated use case.
- Follow a convention only when it gives a tangible benefit, not because it is a convention.

Before introducing complexity, ask:

1. Does this solve a real problem we have now?
2. Does it make the code easier to understand?
3. Is the abstraction genuinely necessary?
4. Could straightforward code do the same thing?

If straightforward code is enough, use it.

Simplicity is not the same as fewer lines. Readable, explicit 30-line code is better than an opaque 10-line implementation. The goal is the least unnecessary complexity, not the least code. When in doubt, choose the boring, obvious solution.

**Precedence:** this section overrides any conflicting guidance, including the "deletion beats addition" and "the shortest working diff wins" rules in the ponytail skill. Where those say to write less code and this section says to write clearer code, follow this section.
