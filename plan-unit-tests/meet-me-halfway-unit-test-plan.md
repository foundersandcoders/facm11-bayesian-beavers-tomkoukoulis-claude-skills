# Unit Test Plan: meet-me-halfway

> **Dry run, second pass.** Built from `origin/main` at `ae5f247`. Source was read by four Explore subagents, one per package, and their summaries were used. Rows are marked **verified** when a subagent quoted the code's behaviour, and **unclear** when the code did not show it. The lead agent did not re-read each file, so spot-check any row before writing tests from it.

## Summary
- **Languages and frameworks:** Python 3.12+ (uv workspace). pytest 8 with pytest-asyncio in `asyncio_mode = "auto"`. Frontend (TypeScript, `frontend/`) is out of scope.
- **Scope planned:** `tools/core`, `tools/mcp_server`, `harness`, `api`. 30 source files, about 2,850 lines, excluding tests.
- **Existing tests:** 10 files under `tools/core/tests/`, mirroring the package layout. `testpaths` in `pyproject.toml` covers only `tools/core/tests`. No tests exist for `api/`, `harness/`, or `tools/mcp_server/`.
- **Existing style:** pytest functions. The fixture builds the client, then replaces the one HTTP method with `AsyncMock` (for example `client._post = AsyncMock()`). Tests assert on the call arguments and the return value. Follow this.
- **Excluded:** `tools/core/tests/infrastructure/traveltime/test_client_integration.py` is marked `integration` and makes real API calls. It is not a unit test and must not run in the unit suite.
- **Approach:** mock every network boundary at a single seam (listed below). Test pure logic (budgets, geometry, journey validation, store rules) with no mocks.

## Ground rules for the agent
- This document is a plan. Build the test suite from it.
- Follow the style in `tools/core/tests/`: pytest functions, `AsyncMock` for network methods, `monkeypatch.setenv` and `delenv` for environment variables.
- Keep the `integration` marker on any test that touches the network. Never run it in the unit run.
- Do not call real external services. Every mock in the mocking plan must be used.
- Keep each test independent. Do not share state.
- Do not change source code to make a test pass. If a test reveals a bug, report it.
- Freeze or patch time and random IDs. Assert their format where the code generates them.

## Mocking plan

| Mock | Used by | Replaces | Strategy | Fixtures needed |
|------|---------|----------|----------|-----------------|
| Google Places HTTP | `GooglePlacesClient` | `_post`, the single call that runs `session.post` to `https://places.googleapis.com/v1` | `AsyncMock` on `_post`, as in the existing tests. For error tests, patch `session.post` to return a status of 400 or more | Recorded `places:searchNearby` and `places:searchText` JSON, including an empty `{}` |
| TravelTime SDK | `TravelTimeClient` | The SDK `AsyncClient` in `self.client`. Only two methods are called: `time_filter` and `h3` | Replace `self.client` with a fake whose `time_filter` and `h3` are `AsyncMock`s | Journey-time responses for two and several participants; H3 cell responses |
| TravelTime Data API HTTP | `TravelTimeDataClient` | `_post`, the single call that runs `session.post` to `https://data.traveltimeapp.com` | `AsyncMock` on `_post`. For error tests, patch `session.post` | Places responses with and without `next_cursor` |
| Anthropic model | `harness/harness.py` `build_agent` and `_call_agent` | `AnthropicModel` and the agent's `run` call | Use pydantic-ai `TestModel` or `FunctionModel` for success, and raise the model exception types for each error branch | `MeetResult`-shaped output; the exception types `ModelRateLimitError`, `ModelHTTPError`, `ModelConnectionError`, `ModelAPIError`, `ContentFilterError`, `UsageLimitExceeded`, `UnexpectedModelBehavior` |
| MCP toolset | `harness/mcp_tools.open_mcp_toolset` | `MCPToolset` created inside the function | Patch `MCPToolset`. For the failure path, make it raise, and expect `None` | None |
| Langfuse tracing | `observability.init_langfuse` and `MeetHarness.__init__` | `get_client()` and `client.auth_check()` | `MagicMock`. Make `auth_check` raise to test the warning path | None |
| Langfuse activity feed | `observability.fetch_langfuse_activity` | the `Langfuse(...)` constructor | Patch the class. Make it raise to test the `[]` fallback | None |
| Firestore | `sessions/store.build_session_store` and `FirestoreSessionStore` | `google.cloud.firestore.Client` | Patch the client, the document, and the transaction. Snapshot dicts per status | Snapshot dicts for `open`, `running`, `done`, `error` |
| Environment | `SESSION_STORE`, `GOOGLE_CLOUD_PROJECT`, `GCLOUD_PROJECT`, `GCP_PROJECT`, `ANTHROPIC_API_KEY`, `MOCK_HARNESS`, `ANTHROPIC_MODEL`, `ANTHROPIC_EFFORT`, `MCP_SERVER_URL`, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_BASE_URL`, `GOOGLE_PLACES_API_KEY`, `TRAVELTIME_APP_ID`, `TRAVELTIME_API_KEY`, `CORS_ORIGINS`, `STATIC_DIR`, `MCP_TRANSPORT`, `MCP_HOST`, `MCP_PORT`, `LOG_LEVEL` | `os.environ` | `monkeypatch.setenv` and `delenv` | None |
| Clock and IDs | `datetime.now` in `sessions/store.py` and `harness/harness.py`; `secrets.token_urlsafe` for session and participant IDs | system time and randomness | Patch `now`. Patch `secrets.token_urlsafe` or assert length and format | A fixed UTC datetime |

Units that need no mock: `HalfwayBudgetService`, `TravelTimeBudgetService`, `ReachableCellsService` (given a fake client), `h3_shapes`, `Journey`, and the `schemas` and `models` Pydantic classes.

## Test plan by module

Priority: **high** covers business logic, validation, and error mapping. **medium** covers orchestration and wiring. **low** covers thin wrappers and config.

### `tools/core/meet_me_halfway/application/halfway_budget.py`
**Effort:** Low
**Priority:** high. Existing tests: `tools/core/tests/application/test_halfway_budget.py` and `tools/core/tests/test_budget_service.py`. Extend them, don't duplicate them.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `HalfwayBudgetService.calculate` | Two participants, normal | Journeys in both directions | Longest one-way time divided by 2, rounded (verified) | None |
| `longest_journey` | Returns the longest journey | Three or more journeys | The journey with the largest `travel_time_seconds` (verified) | None |
| `calculate` | Fewer than two participant IDs | `[]` or one ID | `ValueError` (verified) | None |
| `calculate` | Duplicate participant IDs | Repeated ID | `ValueError` (verified) | None |
| `calculate` | Duplicate origin-destination pair | Same pair twice | `ValueError` (verified) | None |
| `calculate` | Missing route for an ordered pair | One direction missing | `ValueError` with "No route found" (verified) | None |
| `calculate` | Empty journeys with two participants | `[]` | `ValueError` (verified, via the missing-pair check) | None |

### `tools/core/meet_me_halfway/application/travel_time_budget.py`
**Effort:** Low
**Priority:** high. The formula differs from `HalfwayBudgetService`: it uses the slowest round trip divided by 4 (verified). Test both, and record the difference as an open question.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `calculate` | Two participants, normal | Four directed journeys | Slowest round trip divided by 4, rounded (verified) | None |
| `calculate` | Empty journeys | `[]` | `ValueError` (verified) | None |
| `calculate` | Single journey | One journey | `ValueError`, count mismatch (verified) | None |
| `calculate` | Count is not n*(n-1) | Missing one journey | `ValueError` (verified) | None |
| `calculate` | Duplicate directed journey | Repeated pair | `ValueError` (verified) | None |
| `calculate` | Reverse journey missing | A to B present, B to A absent | `ValueError` (verified) | None |

### `tools/core/meet_me_halfway/application/place_search.py`
**Effort:** Medium
**Priority:** high. Existing: `tools/core/tests/application/test_place_search.py`. Extend it.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `PlaceSearchService.nearby` | Normal search | Valid cells | Result keys `cells_searched`, `saturated_cells`, `outside_cells_count`, `place_count`, `places` (verified) | `places_client.search_nearby` |
| `nearby` | Empty cells | `[]` | `cells_searched` 0, no places, no request made (verified) | `search_nearby` asserted not awaited |
| `nearby` | Circle radius over the limit | A cell whose circle exceeds 50,000 m | `ValueError` (verified) | `search_nearby` |
| `nearby` | Invalid H3 cell | Malformed string | `ValueError` (verified) | `search_nearby` |
| `nearby` | Results outside the cells, `restrict_to_cells=True` | Places outside every cell | Those places dropped; `outside_cells_count` counts them (verified) | `search_nearby` |
| `text` | Normal search | Valid cells | Same result keys as `nearby` (verified) | `places_client.search_text` |
| `text` | Empty cells | `[]` | No request made (verified) | `search_text` |
| `text` | Invalid H3 cell | Malformed string | `ValueError` (verified) | `search_text` |

### `tools/core/meet_me_halfway/application/reachable_cells.py`
**Effort:** Medium
**Priority:** medium. Orchestrates the client and orders results.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `ReachableCellsService.find` | Normal | Two participants, client returns cells | `resolution` 9, `cell_count`, `truncated`, `cells` with `max_travel_time_seconds` (verified) | `get_reachable_cells_intersection` |
| `find` | Cells missing one participant's time | One participant has no time for a cell | That cell sorts last; `max_travel_time_seconds` is `None` (verified) | Same |
| `find` | `max_cells` below 1 | `max_cells=0` | `ValueError` (verified) | Same |
| `find` | Truncation | More cells than `max_cells` | `truncated` true; list cut to `max_cells` (verified in outline) | Same |
| `find` | Empty result | Client returns no cells | `cell_count` 0, `truncated` false, `cells` `[]` (verified) | Same |
| `find` | Empty participants | `[]` | **unclear.** Write a test that documents current behaviour, and add an open question | Same |

### `tools/core/meet_me_halfway/domain/`
**Effort:** Low for `journey`, Medium for `h3_shapes`
**Priority:** high for `h3_shapes`; medium for `journey`.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `containing_cell` | Point inside a cell | Lat, lng and a set containing its cell | That cell (verified) | None |
| `containing_cell` | No match | Point with a set that does not contain its cell | `None` (verified) | None |
| `containing_cell` | Empty set | `set()` | `None` (verified) | None |
| `circumscribed_circle` | Known cell | A fixed H3 cell at resolution 9 | A `Circle` whose radius covers the cell with `RADIUS_MARGIN_M` (verified in outline) | None |
| `circumscribed_rectangle` | Cell crossing the antimeridian | A cell near ±180° | A rectangle with the correct longitude bounds (verified, antimeridian branch) | None |
| `haversine_m` | Known distance | Two fixed points | Expected metres within tolerance | None |
| `Circle.to_google`, `Rectangle.to_google` | Output shape | Any instance | Dict in the Google Places shape | None |
| `Journey` | Valid | `origin_id`, `destination_id`, `travel_time_seconds` > 0 | Constructed | None |
| `Journey` | Empty IDs or non-positive time | Invalid values | Pydantic `ValidationError` (verified) | None |
| `Journey` | Origin equals destination | Same ID twice | **unclear.** Code does not reject it. Document current behaviour and add an open question | None |

### `tools/core/meet_me_halfway/infrastructure/google_places/client.py`
**Effort:** Low
**Priority:** medium. Existing: `tools/core/tests/infrastructure/google_places/test_places_client.py`. Extend it.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `__init__` | Missing key | No `GOOGLE_PLACES_API_KEY` | `ValueError` "Google Places API key is missing (GOOGLE_PLACES_API_KEY)." (verified) | Environment |
| `__init__` | Headers | Key set | `X-Goog-Api-Key` and `X-Goog-FieldMask` set (existing test) | Environment |
| `search_nearby` | Places returned | `{"places": [...]}` | List returned; path `/places:searchNearby` (existing test) | `_post` |
| `search_text` | Empty response | `{}` | `[]` (existing test) | `_post` |
| `_post` | Status 400 or more | Fake response with status 500 | `RuntimeError` "Google Places API error 500 on /places:searchNearby: ..." (verified) | `session.post` |
| `_post` | Status 200 | Fake response | Parsed JSON returned | `session.post` |
| Context manager | Exit closes session | `async with` | `session.close` awaited | `session` |

### `tools/core/meet_me_halfway/infrastructure/traveltime/client.py`
**Effort:** Medium
**Priority:** high. Validation is the main logic. Only the SDK is mocked.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `__init__` | Missing credentials | Either `TRAVELTIME_APP_ID` or `TRAVELTIME_API_KEY` unset | `ValueError` "TravelTime API credentials are missing." (verified) | Environment |
| `_validate_participants` | Fewer than two | One participant | `ValueError` "At least two participants are required." (verified) | None |
| `_validate_participants` | More than ten | 11 participants | `ValueError` "Maximum 10 participants supported." (verified) | None |
| `_validate_participants` | Duplicate IDs | Repeated ID | `ValueError` "Participant IDs must be unique." (verified) | None |
| `get_directed_journey_times` | Naive datetime | `departure_time` without timezone | `ValueError` mentioning timezone (verified) | None |
| `get_directed_journey_times` | Unsupported transport | Unknown transport value | `ValueError` "Unsupported transport ..." (verified) | None |
| `get_directed_journey_times` | Success | Valid participants | Result dict; `time_filter` awaited once (verified in outline) | `self.client.time_filter` |
| `get_journey_times_for_departure_searches` | Success | Valid participants | Result dict (verified in outline) | `self.client.time_filter` |
| `get_reachable_cells_intersection` | Success | Two participants | Cells and per-participant times (verified in outline) | `self.client.time_filter`, `self.client.h3` |
| SDK error | SDK raises | Exception from fake | Exception propagates; no wrapping in this file (verified) | Fake raises |
| Context manager | Exit closes client | `async with` | `close` awaited | `self.client` |

### `tools/core/meet_me_halfway/infrastructure/traveltime/data_client.py`
**Effort:** Low
**Priority:** medium. Existing: `tools/core/tests/infrastructure/traveltime/test_data_client.py`. Extend it.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `__init__` | Missing credentials | Either variable unset | `ValueError` "TravelTime API credentials are missing." (verified) | Environment |
| `get_places_in_cells` | Too many cells | More than 100,000 cells | `ValueError` "Too many H3 cells (n); the Data API accepts at most 100000." (verified) | None |
| `get_places_in_cells` | `max_results` below 1 | `0` | `ValueError` "max_results must be at least 1." (verified) | None |
| `get_places_in_cells` | Empty cells | `[]` | `([], False)` with no request (verified) | `_post` asserted not awaited |
| `get_places_in_cells` | Success, one page | Response without `next_cursor` | Places and `False` (verified in outline) | `_post` |
| `get_places_in_cells` | Pagination | Two pages, cursor on the first | Both pages combined; request sent with cursor (verified in outline) | `_post` |
| `_post` | Status 400 or more | Fake response status 500 | `RuntimeError` "TravelTime Data API error 500 on /v1/places: ..." (verified) | `session.post` |
| Context manager | Exit closes session | `async with` | `session.close` awaited | `session` |

### `harness/meet_me_halfway_harness/`
**Effort:** Medium for `harness.py`; Medium for the support modules
**Priority:** high for `harness.py` error mapping and mock mode; medium for config, MCP wiring and observability. No tests exist.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `MeetHarness.run` | Mock mode, no key | `ANTHROPIC_API_KEY` unset | `_mock_result`: midpoint is the average of coordinates; three placeholder venues; `travel_time_minutes` null; activity recorded with model `mock` (verified) | Environment |
| `MeetHarness.run` | Mock mode, forced | `MOCK_HARNESS=1` with a key set | Same as above; no Anthropic call (verified) | Environment |
| `_call_agent` | `ContentFilterError` | Model raises | `HarnessError` "The model declined this request." (verified) | `TestModel`/patched agent |
| `_call_agent` | `UsageLimitExceeded` | Model raises | `HarnessError` "Agent did not finish within 10 turns." (verified) | Same |
| `_call_agent` | `UnexpectedModelBehavior` with "token limit" | Message contains "token limit" | `HarnessError` "The model ran out of output tokens." (verified) | Same |
| `_call_agent` | `UnexpectedModelBehavior` other | Other message | `HarnessError` "Model returned an unusable result: ..." (verified) | Same |
| `_call_agent` | `ModelRateLimitError` | Model raises | `HarnessError` "Rate limited by the Anthropic API, try again shortly." (verified) | Same |
| `_call_agent` | `ModelHTTPError` | Status 500 | `HarnessError` "Anthropic API error 500: ..." (verified) | Same |
| `_call_agent` | `ModelConnectionError` | Model raises | `HarnessError` "Could not reach the Anthropic API." (verified) | Same |
| `_call_agent` | `ModelAPIError` | Model raises | `HarnessError` "Anthropic API error: ..." (verified) | Same |
| `_call_agent` | Any other exception | `RuntimeError("boom")` | `HarnessError` "Tool execution failed: boom" (verified) | Same |
| `run` | Error recorded and re-raised | `HarnessError` from `_call_agent` | Error activity recorded; exception re-raised (verified) | Same |
| `run` | Success with key and MCP | Fake toolset and model | `MeetResult` returned; MCP opened once per run (verified) | `MCPToolset`, model |
| `open_mcp_toolset` | Connect fails | `MCPToolset` raises | Returns `None`; no raise (verified) | `MCPToolset` patched |
| `mcp_server_url` | Default and override | `MCP_SERVER_URL` unset, then set; empty string | Default `http://127.0.0.1:8000/mcp`; empty string returns `None` (verified) | Environment |
| `build_agent` | Settings applied | Model name and effort | Agent created with the effort value (verified in outline) | `AnthropicModel` patched |
| `init_langfuse` | Keys missing | No keys | Returns `None`; no client created (verified) | Environment |
| `init_langfuse` | Auth check fails | Keys set; `auth_check` raises | Warning logged; no raise (verified) | `get_client` patched |
| `fetch_langfuse_activity` | Constructor fails | `Langfuse(...)` raises | `[]`; warning logged (verified) | `Langfuse` patched |
| `get_activity_feed` | Remote failure | Fetch fails | `remote_error` holds `str(exc)` (verified) | Same |
| `local_activity` | Limit | `limit=2` with three entries | Two most recent entries (verified in outline) | None |
| `build_trace_url` | Trace ID present and absent | `None` and a string | `None` and a URL (verified in outline) | Environment |
| `schemas.MeetQuery` | Participant count | 1 and 11 participants | Pydantic `ValidationError` (verified: 2 to 10 allowed) | None |
| `build_toolset` | Empty toolset | None | Empty `FunctionToolset` (verified) | None |

### `api/meet_me_halfway_api/`
**Effort:** Low for the memory store, High for Firestore, Medium for routes and `main.py`
**Priority:** high for the session store and the run route; medium for other routes. No tests exist.

#### `sessions/store.py`
**Effort:** Low for the memory store, High for Firestore
| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `MemorySessionStore.create` | Normal | Host name | Session with `open` status and host token (verified in outline) | Clock, IDs |
| `MemorySessionStore.join` | Session missing | Unknown ID | `None` (verified) | None |
| `join` | Session running | Status `running` | `None`, mapped to 409 by the router (verified) | None |
| `join` | Session full | 10 participants | `None` (verified) | None |
| `join` | Done or error session | Status `done` or `error` | Joined; status reset to `open`; `result` and `error` cleared (verified) | None |
| `update_participant` | Session running | Status `running` | `None` (verified) | None |
| `update_participant` | Participant missing | Unknown participant ID | `None` (verified) | None |
| `update_participant` | Patch with `None` values | `None` fields | Only non-`None` values applied (verified) | None |
| `verify_host` | Correct and wrong token | Token pair | `True` / `False`; uses `secrets.compare_digest` (verified) | None |
| `set_status` | Running with no guard | Set `running` directly | **unclear.** The memory store has no guard; the router does. Document current behaviour and add an open question | None |
| `FirestoreSessionStore` | Join reads and writes | Snapshot `open` | Write with the new participant (verified in outline) | Firestore client patched |
| `build_session_store` | Store choice | `SESSION_STORE` values and project variables | Firestore when it constructs; memory on failure or `memory` (verified) | Environment, `firestore.Client` patched |

#### `sessions/router.py` (wired to the memory store, with a fake harness)
**Effort:** Medium
| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `GET /api/sessions/backend` | Normal | GET | 200 with the backend name | Store |
| `POST /api/sessions` | Normal | Host name | 200 with ID and host token | Store |
| `GET /api/sessions/{id}` | Unknown ID | GET | 404 "Session not found" (verified) | Store |
| `POST /api/sessions/{id}/join` | Running | Join request | 409 "Session is currently running" (verified) | Store |
| `POST /api/sessions/{id}/join` | Full | Eleventh participant | 409 "Session is full" (verified) | Store |
| `PATCH .../participants/{pid}` | Unknown participant | Patch | 404 "Participant not found" (verified) | Store |
| `POST /api/sessions/{id}/run` | No host token | Missing header | 403 "Host token required" (verified) | Store |
| `POST /api/sessions/{id}/run` | Wrong host token | Other token | 403 (verified in outline) | Store |
| `POST .../run` | Already running | Running session | 409 "Session is already running" (verified) | Store |
| `POST .../run` | Too few ready participants | One ready participant | 400 "Need at least two participants with a starting location" (verified) | Store |
| `POST .../run` | Harness failure | Fake harness raises `HarnessError` | 200 with status `error`; not an HTTP error (verified) | Fake harness |
| `POST .../run` | Success | Two ready participants, fake harness returns `MeetResult` | 200 with status `done` and the result (verified in outline) | Fake harness |

#### `main.py`
**Effort:** Medium
| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `GET /api/health` | Normal | GET | 200 | None |
| `GET /api/observability` | Limit clamping | `limit=0`, `limit=500` | Clamped to 1 and 50 (verified) | `get_activity_feed` patched |
| `POST /api/meet` | Success | Valid query | 200 with `MeetResult` | Harness patched |
| `POST /api/meet` | Harness error | `HarnessError` | 502 with `detail` (verified) | Harness patched |
| `POST /api/meet` | Invalid body | Too few participants | 422 (verified) | None |
| SPA fallback | `STATIC_DIR` missing | No directory | Fallback routes not registered (verified) | Environment |

### `tools/mcp_server/meet_me_halfway_mcp/server.py`
**Effort:** Medium
**Priority:** medium. Each tool is a thin wrapper over core services.

| Unit | Case | Input | Expected result | Mocks |
|------|------|-------|-----------------|-------|
| `halfway_travel_time` | Normal | Two locations | Result from `HalfwayBudgetService`, using the SDK behind `TravelTimeClient` (verified in outline) | `TravelTimeClient` |
| `find_reachable_cells` | Too many cells | Over 50 cells | `ValueError` from `_normalise_cells` (verified) | None |
| `find_reachable_cells` | No cells | `[]` | `ValueError` (verified) | None |
| `google_nearby_search` | Normal | Cells and request | Delegates to `PlaceSearchService.nearby` (verified in outline) | `GooglePlacesClient` |
| `google_text_search` | Normal | Cells and request | Delegates to `PlaceSearchService.text` (verified in outline) | `GooglePlacesClient` |
| `main` | Transport selection | `MCP_TRANSPORT`, `MCP_HOST`, `MCP_PORT` | Correct transport and settings (verified in outline) | Environment, `mcp.run` patched |

## Out of scope
| Unit or module | Reason |
|----------------|--------|
| `frontend/` | TypeScript. Different language and tooling. Plan separately. |
| `tools/core/tests/infrastructure/traveltime/test_client_integration.py` | Marked `integration`. Makes real API calls by design. |
| `deploy/`, `.github/workflows/` | Infrastructure scripts, not unit code. |
| `api/meet_me_halfway_api/logging_config.py` | Logging setup; a smoke check is enough. |
| `harness/meet_me_halfway_harness/config.py` constants `MEET_ME_HALFWAY_LANGFUSE_*` | Not imported by any module read; see open questions. |

## Open questions
- **Test location.** `testpaths` covers only `tools/core/tests`. Should `api/` and `harness/` get their own `tests/` folders and pytest configuration, or should `testpaths` be widened?
- **Two budget formulas.** `HalfwayBudgetService` uses the longest one-way time divided by 2. `TravelTimeBudgetService` uses the slowest round trip divided by 4. Is that intended?
- **Empty participants in `ReachableCellsService.find`.** Expected behaviour is unclear. The code path may raise an implicit error from `max()`. Confirm the intended behaviour.
- **Origin equals destination in `Journey`.** The model does not reject it. Should it?
- **Memory store `set_status`.** It has no `running` guard, so only the router prevents overlapping runs. Should the store enforce it too?
- **Unused Langfuse constants.** `config.py` defines `MEET_ME_HALFWAY_LANGFUSE_*`, and no module read imports them. Are they dead config?
- **Possible stdout write.** A survey reported a `print(resp)` in `google_text_search`. If it writes to stdout while the MCP server uses the stdio transport, it could corrupt the protocol. This was not verified against the file, so check it first.
- **Mock versus real Anthropic path.** Should unit tests use pydantic-ai's `TestModel`/`FunctionModel` for the non-mock path, or only the mock path?
- **Firestore in tests.** Patched objects only, or add the Firestore emulator for store tests?
- **Import-time side effects.** `load_dotenv()` runs at import in the TravelTime and Places modules. Tests may need to stop real `.env` values leaking in. Confirm the approach.

## Suggested order of work

Each item has a **priority** (High, Medium, Low) and an **effort** (Low, Medium, High). Both count equally.

Sorting rule: priority rank plus effort rank, lowest first. High = 0, Medium = 1, Low = 2 for priority. Low = 0, Medium = 1, High = 2 for effort. High priority with low effort is at the top. Low priority with high effort is at the bottom. Items with the same total are ordered by priority, High first, then grouped by package and file. A layer that others build on is planned before the layers that use it: the store before the routes that call it. This orders the work only. Each test still runs on its own and does not depend on any other test.

| # | Package and file | Work | Priority | Effort | Total |
|---|------------------|------|----------|--------|-------|
| 1 | `tools/core` `application/halfway_budget.py` | Extend existing tests: formula and all `ValueError` branches | High | Low | 0 |
| 2 | `tools/core` `application/travel_time_budget.py` | Extend tests: formula and count, duplicate, and reverse-journey checks | High | Low | 0 |
| 3 | `api` `sessions/store.py` (memory store) | Rules for join, update, host check, and status | High | Low | 0 |
| 4 | `tools/core` `application/place_search.py` | Extend tests: radius limit, invalid cells, containment | High | Medium | 1 |
| 5 | `tools/core` `domain/h3_shapes.py` | Geometry with known cells, antimeridian case | High | Medium | 1 |
| 6 | `tools/core` `infrastructure/traveltime/client.py` | Validation tests, plus fake SDK for three methods | High | Medium | 1 |
| 7 | `harness` `harness.py` | Error mapping and mock mode | High | Medium | 1 |
| 8 | `tools/core` `domain/journey.py` | Validation of `Journey` fields | Medium | Low | 1 |
| 9 | `tools/core` `infrastructure/google_places/client.py` | Extend existing tests: `_post` error and success paths | Medium | Low | 1 |
| 10 | `tools/core` `infrastructure/traveltime/data_client.py` | Extend existing tests: pagination, `_post` errors | Medium | Low | 1 |
| 11 | `api` `sessions/store.py` (Firestore and `build_session_store`) | Transactions and store selection with patched Firestore | High | High | 2 |
| 12 | `tools/core` `application/reachable_cells.py` | Orchestration, truncation, empty result, open question on empty participants | Medium | Medium | 2 |
| 13 | `harness` support modules (`config.py`, `schemas.py`, `mcp_tools.py`, `observability.py`) | Config, schema limits, MCP connect failure, Langfuse paths | Medium | Medium | 2 |
| 14 | `api` `sessions/router.py` | Routes against memory store with fake harness | Medium | Medium | 2 |
| 15 | `api` `main.py` | Health, observability clamping, `/api/meet` success and errors | Medium | Medium | 2 |
| 16 | `tools/mcp_server` `server.py` | Thin wrappers over core services, input limits, transport setup | Medium | Medium | 2 |

Totals of 0 come first, then 1, then 2. Within total 2, the High-priority Firestore store (row 11) comes first, because priority breaks ties. It is also placed before the router (row 14), which calls the store.
