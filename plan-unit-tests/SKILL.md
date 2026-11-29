---
name: plan-unit-tests
description: Plan unit tests for a software repository or part of one, such as the backend, a package, or a directory. Reads the source, mocks every external call, and saves a human-readable test plan file for an AI agent to build from. Plans only; does not write tests. Use when the user asks to plan, outline, or design unit tests, including "plan unit tests for the backend", "unit test plan for <package>", or "what unit tests should we write".
---

# Plan Unit Tests

## Objective

Read a source code repository and write a unit testing plan that another AI agent can follow to build the test suite later. The plan must be easy for a human to read and review.

This skill **only plans**. Do not create test files, test configuration, mocks, fixtures, or dependencies. Do not run the test suite. The one file you write is the plan.

## Inputs

- **Repository path.** Default: the current working directory. If the user names another path, use that.
- **Scope.** Which packages, directories, or languages to plan. If the user does not say, and the repo has more than one language or more than one package, ask which to include before step 2. Do not plan the whole repo by default.
- **Unattended runs.** If the run is in the background and you cannot ask, choose the scope yourself. Pick the main application packages in the primary language, and exclude other languages and packages that are only tooling or deployment. Name the choice and the excluded packages at the top of the plan's Summary, and list the exclusions under Out of scope. Say so in the final report.
- **Output path.** Default: `unit-test-plan.md` at the repository root. If the user names another path, use that. Never overwrite an existing file without asking. If the default exists, ask whether to replace it or use a new name.

## Workflow

### 1. Confirm the repository

- Check that the path is a directory and contains source code.
- Note the language(s), package manager, and any existing test framework and test directory. Read the manifest files (for example `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`) and any existing test config.
- Check for existing tests. Record their location, framework, and style so the plan follows them.
- Read the test configuration: test paths (for example `testpaths`), pytest markers or test tags, async mode, and fixtures. Note any test path the config does not cover, such as a package with tests the runner never picks up.
- Find tests marked as integration, end-to-end, or network-dependent. Record them as excluded from unit tests, and do not plan them as unit tests.

### 2. Map the source

- List the source files in scope, skipping vendored, generated, build, and dependency directories (`node_modules`, `vendor`, `dist`, `build`, `target`, `.git`, `.venv`, and similar).
- Read the source of every unit in scope before writing any row for it. Record its exported functions, classes, and public methods, and what each one does.
- Trace dependencies: which modules import which, and which ones depend on the outside world.
- For a large scope (roughly 20 or more modules), split the reading by package and run one Explore subagent per package with a narrow brief: the file list, the units to report, and what to return (signatures, external calls, error branches). Keep only the summaries in context.
- Any unit you could not read is marked **unverified** in its rows and listed under Open questions. Never present an unread unit as checked.
- Label each unit's rows by how they were established:
  - **verified**: you read the code yourself.
  - **reported**: the facts came from a subagent's summary and you did not re-read the code.
  - **unverified**: you did not read the unit and no summary covers it.
  Use "verified" only for rows you checked yourself. A subagent summary is a report, not a check. Rows marked "reported" must be listed under Open questions with a note to spot-check them before tests are written from them.

### 3. Find external calls to mock

Search for anything that leaves the process or depends on the environment:

- HTTP and API clients (`fetch`, `axios`, `requests`, `http`, `httpx`, generated SDK clients).
- Database and cache clients, message queues, and cloud SDKs (S3, email, payment, auth providers).
- Filesystem, network sockets, system clock, random numbers, environment variables, and child processes.
- Any third-party service named in config files, environment variable names, or documentation.

For each one, record:

- Where it is called (file and function).
- What it is (for example "Stripe charge API", "users table in Postgres").
- What the code expects back: the success shape and the error shapes.
- The mock strategy: stub the client, use a recorded fixture, or inject a fake through the constructor or a parameter.

### 4. Decide what to test

For each unit (function, class, or module), decide:

- **Priority:** high (business logic, data transforms, security checks, money, auth), medium (orchestration, validation), or low (thin wrappers, config, trivial getters).
- **Effort:** an estimate of the work to write the tests, not the code. Low (pure logic, no mocks, or an existing test file to extend), Medium (one fake or patched seam, or several cases needing computed expected values), or High (several seams to patch, stateful or transactional behaviour, or no existing tests to follow). State the estimate for each module.
- **Order key:** priority and effort count equally. Score priority as High 0, Medium 1, Low 2, and effort as Low 0, Medium 1, High 2. The total is the order key: lowest first.
- **Cases:** the normal path, boundary values, empty and null inputs, invalid input, each error branch, and each external call's failure modes (timeout, 4xx, 5xx, malformed response).
- **Mocks needed:** list them by the names from step 3.
- **Skip reason**, if the unit should not be unit-tested (for example, it is only a framework entry point or is covered only by integration tests).

Do not invent behaviour. If the code's intent is unclear, write an explicit "Open question" for a human instead of guessing.

### 5. Write the plan

Save the plan to the output path with the structure below. Write for a human reader first, and for an AI agent second. Use plain language and short sentences. Prefer tables for lists of cases and mocks.

Use this structure:

```markdown
# Unit Test Plan: <project name>

## Summary
- Languages and frameworks:
- Existing tests:
- Units in scope:
- Units out of scope:
- Overall approach (one paragraph):

## Ground rules for the agent
- Plan only was written here. Build the test suite from this plan.
- Follow the existing test framework and conventions listed above.
- Do not call real external services. Every mock listed below must be used.
- Keep each test independent. Do not share state between tests.
- Do not change source code to make tests pass. If a test reveals a bug, report it.

## Mocking plan
| Mock | Used by | Replaces | Strategy | Fixtures needed |
|------|---------|----------|----------|-----------------|

## Test plan by module

### <module path>
**Effort:** Low | Medium | High
**Priority:** High | Medium | Low

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|

(Repeat for each module in scope.)

## Out of scope
| Unit or module | Reason |
|----------------|--------|

## Open questions
- (Each item needs a human decision before the test is written.)

## Suggested order of work
Use a table with columns: #, Package and file, Work, Priority, Effort, Total.
Sort rows by Total, lowest first. Within the same Total, order by Priority (High first), then group by package and file.
A layer that others build on goes before the layers that use it, for example a store before the routes that call it. This orders the work only. Each test still runs on its own and does not depend on any other test.
```

### 6. Check the plan

Before reporting, check that the plan:

- Lists every external call found in step 3 under the mocking plan, or explains why it is not mocked.
- Has at least one case for each error branch of each unit in scope.
- Has no file that the plan would need to create but has not named.
- Contains no real secrets, tokens, or personal data copied from the repository.
- Marks every unit not read in step 2 as **unverified**, and lists each one under Open questions.
- Labels every unit as verified, reported, or unverified, and uses "verified" only for code the agent read itself. Lists every "reported" unit under Open questions.
- If the scope was chosen without asking, says so in the Summary and lists the excluded packages under Out of scope.
- Keeps the excluded integration or network tests out of the unit plan, and lists them under Out of scope.
- Gives every module section and every order-table row both a priority and an effort, with the same values.
- Sorts the order table by the Total key, then priority, and places any layer before the layers that use it.

Fix any gaps you find.

### 7. Display and report

- Do not print the full plan in the chat. It is too long to read there. Give a short summary instead: module count, unit count, the top few order-table rows, and the output path.
- Report the output path.
- State what was checked in step 6.
- List any open questions.

## Safety Rules

- Never create or modify test files, mocks, fixtures, or config. Only write the plan file.
- Never run tests, install packages, or make network calls to the services being planned for.
- Never overwrite an existing file without asking.
- Never copy secrets, keys, or tokens from the repository into the plan. Refer to them by variable name only.
- Do not change source code.

## Final Report

Summarise:

- Repository and language(s) read
- Units in scope and out of scope
- External calls found and how each is mocked
- Output file path
- Open questions for a human
- Checks run on the plan
