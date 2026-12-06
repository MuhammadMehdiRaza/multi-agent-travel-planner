# Measurements, Milestone 3 (6 December 2026)

Measured on the final build: `main` at `9e6931e` (all 45 pull requests merged), in a clean clone.
Python 3.11.7 on Windows with the pinned packages of `requirements-dev.txt`; CI runs the same commands on
Python 3.13, Ubuntu.

## Tests and coverage (QR-05)

Command (the same as CI): `python -m pytest --cov=travel_planner --cov-fail-under=60`

| Measure | Result |
|---|---|
| Automated tests | 411 passed (392 unit, 19 integration), 0 failed |
| Statements in `travel_planner` | 1497 of 1535 (97.5%) |
| Branches in `travel_planner` | 95.2% of 314 |
| Combined statement and branch coverage | 97.13% |
| Black-box cases of the M2 test design | 58 executed, 58 passed (`test_design_results_m3.txt`) |
| White-box basis-path cases of the M2 test design | 15 executed, 15 passed |

## Static analysis

| Measure | Result |
|---|---|
| pylint, CI scope (`travel_planner`, `weather_mcp_server.py`) | 9.34 / 10; 101 findings, no error or warning |
| pylint findings by message | 48 missing-class-docstring, 44 missing-function-docstring (SA-02, retained open); 9 design warnings (SA-03, justified) |
| pylint, `frontend.py` (not in the CI command) | 9.80 / 10; 2 findings |
| radon average cyclomatic complexity | A (2.39) over 289 units: 276 A, 13 B, 0 C or worse |
| radon lowest maintainability index | A (45.70), `domain/models.py` |
| Size | 3,433 lines, 2,236 source lines |

## QR-02: research time against the slowest agent (TC-PERF-01)

```
QR-02 ratios: 1.004 1.003 1.004 1.005 1.003 1.003 1.028 1.091 1.003 1.003; worst 1.091
```

The ratio varies slightly with the load of the computer (an earlier run on 5 December gave a worst value of
1.006); every run is under the limit of 1.5.

## QR-04: secret scan of the whole Git history

Same command as in `measurements_m2.md`.

| Measure | Result |
|---|---|
| Commits scanned | 160 |
| Pattern matches | 4, all placeholders (the three of Milestone 2 and their quotation in `measurements_m2.md`) |
| Real API keys or passwords found | 0 |
| Commits that touch `.env` | 0 |

## VAL-01: end-to-end run with the real Groq model

The final page in sample mode with `openai/gpt-oss-120b`: the three kinds of rejection show their reason; the
Japan request gives the OVER BUDGET verdict and a draft; a rejection without feedback keeps its error (D-08);
the revision and the approval produce a stored plan; the approval is stored with empty feedback (D-09). Four
calls hit Groq's rate limit (HTTP 429) and all four were recovered by the retry decorator.

## VAL-03: live smoke test of the five external functions (QR-07)

Each function called once through the project's adapters on the final build:

| External function | Result |
|---|---|
| Groq chat | answered ("Tokyo") |
| AviationStack flight schedule (departures from LHE) | 3 flights returned (first: Pakistan International Airlines PK5715) |
| Tavily web search | hotel search results returned |
| OpenWeather current weather (own weather MCP server) | Tokyo 14.49 C, clear sky |
| OpenWeather forecast | three-hourly forecast returned |
| **Total** | **5 of 5 returned data** |

## VAL-04: live mode with PostgreSQL (QR-08, FR-08)

Only `DATA_SOURCE=live` was changed (0 code changes). The Lahore-Tokyo request selected all five agents and
filled the Flights, Weather, Hotels and Budget sections with live data; after approval a PostgreSQL 16 server
held the plan (Tokyo, approved, FEASIBLE), the approval event and the four LangGraph checkpoint tables. Three
Groq rate-limit errors (HTTP 429) were recovered by the retry decorator.

## CI runs and pull requests (GitHub, 6 December 2026, after pull request #58)

| Measure | Result |
|---|---|
| All CI runs | 201: 167 passed, 33 failed, 1 cancelled |
| Runs on `main` | 42, all passed |
| Failed runs | all on branches in their red (failing test first) state: 25 in M2, 8 in M3 |
| Merged pull requests | 45 (26 in M1 and M2, 19 in M3), each approved by a member who is not its author |
| Red, green and refactor commits on `main` | 28, 28 and 16 |
