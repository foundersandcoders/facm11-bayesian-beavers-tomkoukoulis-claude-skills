# Unit Test Plan: meet-me-halfway

> **Dry-run caveat:** this plan was built from a grep survey of the code and a read of the three infrastructure clients and the session store. Rows marked *expected* or with an env var or exception name I did not confirm in source (budget and H3 modules, `journey.py`, `schemas.py`, `server.py`, `mcp_tools.py`, `config.py`, `observability.py`, the `main.py` routes) have not been read. Verify them before building tests from this plan.

## Summary
- **Languages and frameworks:** Python 3.12+ (uv workspace). Tests use pytest 8 with pytest-asyncio in `asyncio_mode = "auto"`. The frontend (TypeScript/React in `frontend/`) is out of scope for this plan.
- **Existing tests:** 10 test files under `tools/core/tests/`, mirroring the package layout. Pytest's `testpaths` is set to `tools/core/tests` only. `api/`, `harness/` and `tools/mcp_server/` have no tests yet.
- **Existing style:** a pytest fixture builds the client, then replaces the network method with `AsyncMock` (for example `client._post = AsyncMock()`), and tests assert on the call arguments and the returned value. Follow this style.
- **Integration marker:** one file, `infrastructure/traveltime/test_client_integration.py`, is marked `integration` and makes real API calls. It is out of scope for unit tests and must stay out of the unit run.
- **Units in scope:** the API routes and session logic, the harness's agent wiring and config, the core application and infrastructure clients, and the MCP server tool surface.
- **Units out of scope:** the frontend, the deploy scripts, the integration test above, and any code that only starts the process (for example `main.py`'s static-file mounting, beyond the route definitions).
- **Overall approach:** mock every HTTP client (aiohttp for Google Places and TravelTime), the Anthropic model, the Langfuse client, the Firestore client, and the MCP toolset. Test pure logic (budget maths, H3 shapes, validation, store state transitions) with no mocks at all.

## Ground rules for the agent
- This document is a plan. Build the test suite from it.
- Follow the existing style in `tools/core/tests/`: pytest functions, `AsyncMock` for network methods, `monkeypatch.setenv` for environment variables.
- Keep the `integration` marker on any test that touches the network. Never run such a test in the unit run.
- Do not call real external services. Every mock listed below must be used.
- Keep each test independent. Do not share state between tests.
- Do not change source code to make a test pass. If a test reveals a bug, report it.

## Mocking plan

| Mock | Used by | Replaces | Strategy | Fixtures needed |
|------|---------|----------|----------|-----------------|
| Google Places HTTP | `GooglePlacesClient` | `_post` (aiohttp POST to `places.googleapis.com/v1`) | `AsyncMock` on `_post`, as in the existing tests | Recorded `searchNearby` and `searchText` JSON, including an empty response |
| TravelTime HTTP (journey API) | `TravelTimeClient` | the underlying aiohttp session | Inject a fake session or patch the request method. Return canned journey-time JSON | Journey-time responses for one and several participants |
| TravelTime Data API | `TravelTimeDataClient` | `_post` (aiohttp POST to `data.traveltimeapp.com`) | `AsyncMock` on `_post` | Responses for `get_places_in_cells`, including an error body |
| Anthropic model | `harness.py` (agent run) | `AnthropicModel` and the network call behind it | Use the built-in mock path (`self.mock` is true when no API key is set or `MOCK_HARNESS=1`), and for the non-mock path use pydantic-ai's `TestModel` or `FunctionModel` | A structured `MeetResult` response, a rate-limit error, a 4xx/5xx error, and a connection error |
| MCP toolset | `mcp_tools.open_mcp_toolset` | the MCP server at `127.0.0.1:8000/mcp` | Patch `MCPToolset` to return a fake object or `None` | None beyond a fake toolset |
| Langfuse client | `observability.py`, `harness.py` | the `Langfuse` client and `get_client()` | `MagicMock` for `start_as_current_observation`, `get_current_trace_id` and `flush` | None |
| Firestore client | `FirestoreSessionStore` | `google.cloud.firestore.Client` | Patch the client and its document, transaction, and snapshot objects | Snapshot dicts for each session status |
| Environment variables | Config and store selection (`SESSION_STORE`, `GOOGLE_CLOUD_PROJECT`, `ANTHROPIC_API_KEY`, `LANGFUSE_*`) | `os.environ` | `monkeypatch.setenv` and `monkeypatch.delenv` | None |
| Clock | `sessions/store.py` (`datetime.now`), `harness.py` (`datetime.now`) | system time | Patch `now` or freeze time | A fixed UTC datetime |

## Test plan by module

Priorities: **high** covers business logic, data transforms and validation. **medium** covers orchestration and wiring. **low** covers thin wrappers and config.

### `tools/core/meet_me_halfway/application/` (business logic)
**Priority:** high. These units are pure logic and need no mocks unless they call a client.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `halfway_budget` | Normal split between participants | Two participants with known travel times | Budget per participant as documented in the module | None |
| `halfway_budget` | Boundary: one participant, empty list | `[]` and one-element list | Defined behaviour (read the module first; if unclear, record an open question) | None |
| `travel_time_budget` | Budget exceeded for one participant | Times above the limit | Participant excluded or flagged, as in the module | None |
| `reachable_cells` | Intersection of two reachable sets | Two overlapping H3 cell sets | Only shared cells returned | `TravelTimeClient` mocked |
| `place_search` | Search returns places, then filters | Mocked Places response | Filtered, ordered list | `GooglePlacesClient` mocked |
| `place_search` | Empty result from Places | `{"places": []}` equivalent | Empty list | `GooglePlacesClient` mocked |
| `place_search` | Places API error (`RuntimeError`) | Client raises `RuntimeError` | Error propagates or is handled as the module defines | `GooglePlacesClient` mocked |

### `tools/core/meet_me_halfway/domain/` (pure geometry)
**Priority:** high.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `h3_shapes` | Cells for a known coordinate | A fixed lat/lng and resolution | Expected H3 cell index | None |
| `h3_shapes` | Invalid resolution or coordinate | Out-of-range values | Error or defined fallback | None |
| `journey` | Journey value object validation | Valid and invalid fields | Accepts valid, rejects invalid | None |

### `tools/core/meet_me_halfway/infrastructure/google_places/client.py`
**Priority:** medium. An existing test file covers the basics; extend it.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `GooglePlacesClient.__init__` | Missing API key | No `GOOGLE_PLACES_API_KEY` | `ValueError` | Environment |
| `GooglePlacesClient.__init__` | Headers | Key set | `X-Goog-Api-Key` and field mask set | Environment (already covered) |
| `search_nearby` | Places returned | `{"places": [...]}` | List of places, correct path and body | `_post` (already covered) |
| `search_text` | Empty response | `{}` | `[]` (already covered) |  `_post` |
| `_post` | HTTP status 400 or above | Fake response with status 500 | `RuntimeError` with status and path in the message | aiohttp session |
| `_post` | Successful JSON | Fake response with status 200 | Parsed JSON returned | aiohttp session |
| `close` and context manager | Session closed on exit | `async with` block | Session `close` awaited | aiohttp session |

### `tools/core/meet_me_halfway/infrastructure/traveltime/client.py`
**Priority:** high. This is the external API with the most validation.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `__init__` | Missing API key or app ID | Environment empty | `ValueError` | Environment |
| `_validate_participants` | Fewer than the minimum participants | One participant | `ValueError` | None |
| `_validate_participants` | Missing or invalid location | Participant without coordinates | `ValueError` | None |
| `_validate_participants` | Valid input | Two valid participants | No error | None |
| `get_directed_journey_times` | Success | Valid participants and destination | Journey times parsed into the expected shape | aiohttp session |
| `get_journey_times_for_departure_searches` | Success across times | Multiple departure times | One result per departure | aiohttp session |
| `get_reachable_cells_intersection` | Intersection computed | Two participants with overlapping cells | Intersection returned | aiohttp session |
| HTTP error from TravelTime | Status 4xx or 5xx | Fake response error | Error raised with a clear message | aiohttp session |
| `close` | Session closed | Context manager exit | Session `close` awaited | aiohttp session |

### `tools/core/meet_me_halfway/infrastructure/traveltime/data_client.py`
**Priority:** medium. Existing test file present; extend it.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `__init__` | Missing key | No key in environment | `ValueError` | Environment |
| `get_places_in_cells` | Input validation | `max_results` below 1 | `ValueError("max_results must be at least 1.")` | None |
| `get_places_in_cells` | Invalid cell list | Empty or malformed cells | `ValueError` | None |
| `get_places_in_cells` | Success | Valid cells and mocked `_post` | Parsed places | `_post` |
| `_post` | Status 400 or above | Fake response error | `RuntimeError` with status and path | aiohttp session |

### `harness/meet_me_halfway_harness/`
**Priority:** high for `harness.py` error mapping; medium for config and schemas.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `harness.py` run | Mock mode (no API key) | No `ANTHROPIC_API_KEY` | Deterministic result, no network | Environment |
| `harness.py` run | Rate limit | Model raises rate-limit error | `HarnessError("Rate limited ...")` | `AnthropicModel` |
| `harness.py` run | API status error | Model raises `ModelHTTPError`-style error with status 500 | `HarnessError` containing status and message | `AnthropicModel` |
| `harness.py` run | Connection error | Model raises connection error | `HarnessError("Could not reach ...")` | `AnthropicModel` |
| `harness.py` run | Success with MCP tools | Fake MCP toolset returned | Agent receives toolset | `open_mcp_toolset` patched |
| `harness.py` run | No MCP server | `open_mcp_toolset` returns `None` | Agent runs without toolsets | `open_mcp_toolset` patched |
| `_api_error_message` | Body with `error.message` | Dict body | The message string | None |
| `_api_error_message` | Body without `error` | Other dict or string | String form of body | None |
| `config.py` | Defaults and overrides | Env vars set and unset | Expected values | Environment |
| `schemas.py` | `MeetResult` validation | Valid and invalid dicts | Accepts valid, rejects invalid | None |
| `observability.py` | Tracing off without keys | Keys missing | No Langfuse client created | Environment |
| `observability.py` | Tracing on with keys | Keys set | Client created with base URL | `Langfuse` patched |
| `mcp_tools.py` | URL from env | `MCP_SERVER_URL` set or default | Correct URL | Environment |

### `api/meet_me_halfway_api/`
**Priority:** medium for the routes; high for the store state transitions.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `sessions/store.py` `MemorySessionStore` | Create, get, join | Normal sequence | Session stored and returned | None |
| `MemorySessionStore` | Join while `running` | Join request | Rejected | None |
| `MemorySessionStore` | Join beyond max participants | Extra participant | Rejected | None |
| `MemorySessionStore` | Host token check | Wrong token | Rejected | None |
| `FirestoreSessionStore` | Transaction reads and writes | Snapshot with status `open` | Write called with updated participants | Firestore client patched |
| `FirestoreSessionStore` | Missing session | Snapshot does not exist | Defined not-found behaviour | Firestore client patched |
| `sessions/store.py` `make_store` | Store selection | `SESSION_STORE` and project env vars | Firestore when configured, memory otherwise | Environment, Firestore patched |
| `sessions/router.py` | Create session | POST `/sessions` | 200 with session id and host token | Store (memory) |
| `sessions/router.py` | Run session with no ready participants | POST `/sessions/{id}/run` | Error response as defined | Store (memory) |
| `sessions/router.py` | Get unknown session | GET with unknown id | 404 | Store (memory) |
| `main.py` `/health` | Health check | GET `/health` | 200 | None |
| `main.py` `/meet` | Calls harness | POST with valid body | Harness called once, result returned | Harness patched |
| `main.py` `/meet` | Harness error | Harness raises `HarnessError` | Error response with message | Harness patched |

### `tools/mcp_server/meet_me_halfway_mcp/server.py`
**Priority:** medium. Each MCP tool should be tested as a thin wrapper.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| Each tool function | Valid arguments | Typical call | Delegates to core with the same arguments and returns its result | Core functions patched |
| Each tool function | Core raises `ValueError` | Invalid argument | Error surfaced to the MCP client | Core patched |

## Out of scope
| Unit or module | Reason |
|----------------|--------|
| `frontend/` (all TypeScript) | Different language and test tooling. Plan separately. |
| `tools/core/tests/infrastructure/traveltime/test_client_integration.py` | Marked `integration`; makes real API calls by design. |
| `deploy/`, `.github/workflows/` | Infrastructure scripts, not unit code. |
| `api/meet_me_halfway_api/main.py` static file mounting | Process setup; covered indirectly by route tests. |
| `logging_config.py` | Logging setup; low value to unit test beyond a smoke check. |

## Open questions
- **Test location for the API and harness.** `pyproject.toml` sets `testpaths` to `tools/core/tests` only. Should new tests for `api/` and `harness/` live in their own `tests/` folders with their own pytest configuration, or should `testpaths` be widened?
- **Mock mode in the harness.** The harness runs a deterministic mock when no API key is set. Should unit tests exercise the real `AnthropicModel` path through pydantic-ai's `TestModel`, or only the mock path?
- **Firestore in tests.** Is it acceptable to use only patched Firestore objects, or should the team add the Firestore emulator for store tests?
- **Behaviour of `halfway_budget` and `travel_time_budget` at boundaries.** The expected results for empty and single-participant inputs need confirming from the code's intent before tests are written.
- **Dependency for `tools/mcp_server`.** Confirm whether the MCP server should be tested through its real tool registry or by calling the functions directly.

## Suggested order of work
1. `tools/core` application and domain logic (pure, no mocks). Highest value and lowest setup cost.
2. `tools/core` infrastructure clients (`google_places`, `traveltime` and `data_client`). Extend the existing files.
3. `harness` error mapping and mock-mode behaviour.
4. `api` session store state transitions (memory store first, then Firestore with patches).
5. `api` routes with the store and harness patched.
6. `tools/mcp_server` thin-wrapper tests.
