# Design of the Multi-Agent Travel Planner (final system)

This document describes the final implementation (tag `v1.0-m3`). It follows the design of the SE423
Milestone 1 report. Section 9 lists what changed since then. All diagrams use UML 2.5 notation:
`+` public, `-` private, `#` protected, underlined = static, italics = abstract.

## 1. Architecture

![Component diagram](01_component_diagram.png)

- The web page (`frontend.py`) talks only to `TravelPlanningFacade` (Module 4).
- Module 4 runs the LangGraph workflow and calls Modules 1-3. Modules 1-3 never import each other.
- Modules 1-3 reach the language model only through the `LLMClient` interface of Module 5.
- Only the composition root (`bootstrap.py`, `factories.py`) creates concrete classes; every other
  class receives what it needs through its constructor (dependency injection).
- Dependencies point one way: UI -> Module 4 -> Modules 1-3 -> Module 5. There are no cycles.

| Module | Package | Owner |
|---|---|---|
| 1 Request Intake & Guardrails | `travel_planner/intake` | Mian Muhammad Owais |
| 2 Travel Research Integration | `travel_planner/research`, `weather_mcp_server.py` | Muhammad Mehdi Raza |
| 3 Budget & Itinerary Planning | `travel_planner/planning` | Mian Muhammad Owais |
| 4 Approval Workflow & Persistence (4.1 workflow, 4.2 persistence, 4.3 facade) | `travel_planner/workflow`, `frontend.py` | Ahmed Yar Durrani |
| 4.4 Composition root | `travel_planner/bootstrap.py` (Ahmed), `travel_planner/factories.py` (Mehdi) | Ahmed, Mehdi |
| 5 Shared Kernel (5.1 domain, 5.2 LLM access, 5.4 errors/settings/JSON) | `travel_planner/domain`, `llm`, `shared`, `settings.py` | Muhammad Mehdi Raza |
| 5.3 LLM reliability decorators | `travel_planner/llm/decorators.py` | Mian Muhammad Owais |

## 2. Class diagrams

| Figure | Package |
|---|---|
| ![Module 1](02_class_module1_intake.png) | Module 1 - intake (Strategy pattern) |
| ![Module 2](03_class_module2_research.png) | Module 2 - research (Adapter pattern, concurrency) |
| ![Module 3](04_class_module3_planning.png) | Module 3 - budget and itinerary |
| ![Module 4.1-4.3](05_class_module4_workflow.png) | Module 4.1-4.3 - workflow, persistence, facade (Facade pattern) |
| ![Module 4.4](06_class_module4_composition_root.png) | Module 4.4 - composition root (Abstract Factory pattern) |
| ![Module 5.1-5.3](07_class_module5_domain_llm.png) | Module 5.1-5.3 - domain objects, LLM access, decorators (Adapter, Decorator) |
| ![Module 5.4](08_class_module5_errors_settings.png) | Module 5.4 - error types, settings, JSON reading |

## 3. Design patterns

| Pattern | Problem in our system | Classes (file) | Rejected alternative |
|---|---|---|---|
| Abstract Factory (creational) | Live mode (MCP servers + PostgreSQL) and sample mode (sample data + SQLite) must never be mixed | `IntegrationFactory`, `LiveIntegrationFactory`, `SampleIntegrationFactory`, `create_integration_factory` (`factories.py`) | Factory Method (changes one product, but a whole family must switch); global objects (hidden dependencies) |
| Adapter (structural) | Vendor MCP tools and the Groq SDK do not match our interfaces | `McpFlightDataAdapter`, `McpHotelSearchAdapter`, `McpWeatherAdapter` (`research/mcp_adapters.py`), `GroqChatAdapter` (`llm/groq_adapter.py`) | Calling vendor tools inside the agents (a vendor change would touch every agent) |
| Facade (structural) | The UI would otherwise need LangGraph details (thread config, interrupts, `Command(resume)`) | `TravelPlanningFacade` (`workflow/facade.py`) | UI driving the graph (coupling to the framework); Adapter (the problem is complexity, not a wrong interface) |
| Decorator (structural) | Every LLM call needs logging and retries without repeating that code in every agent | `LLMClientDecorator`, `LoggingLLMClient`, `RetryingLLMClient` (`llm/decorators.py`) | A subclass per combination (class explosion); logging inside the adapter (two responsibilities) |
| Strategy (behavioural) | Routing must keep working when the LLM returns invalid JSON | `RoutingStrategy`, `LLMRoutingStrategy`, `KeywordRoutingStrategy`, `FallbackRoutingStrategy` (`intake/routing.py`); context `IntakeService` | if/else inside the supervisor (breaks OCP); Template Method (the whole algorithm varies) |

## 4. SOLID in the code

| Principle | Where |
|---|---|
| Single Responsibility | `RequestValidator`, `InputGuardrail`, `RoutingStrategy` and `IntakeService` each do one job; `BudgetAnalyzer` calculates and `BudgetReportFormatter` only presents; `PlanningNodes` only passes workflow state to the module services |
| Open/Closed | a new routing method is a new `RoutingStrategy`; new LLM behaviour is a new decorator; a new data source is a new adapter; a new database is a new `SqlPlanStore` subclass |
| Liskov Substitution | `McpFlightDataAdapter` / `SampleFlightData`, `SqlitePlanStore` / `PostgresPlanStore`, the three routing strategies and the two integration factories replace each other without any change to their users |
| Interface Segregation | three small provider interfaces (`FlightDataProvider`, `HotelSearchProvider`, `WeatherProvider`); the plan store is used through `TripPlanRepository` and `ApprovalAuditLog` |
| Dependency Inversion | agents and services receive `LLMClient`, providers and repositories through their constructors; concrete classes are created only in `bootstrap.py` and `factories.py` |

## 5. Defensive programming and exceptions

- Input is checked at every boundary: request text (`RequestValidator`: 10-2000 characters, blocked
  prompt-injection phrases), LLM output (`extract_json_object`, `TripConstraints.from_mapping`),
  approval answers (`ApprovalDecision`), settings (`Settings.validate`), user id (`validate_user_id`),
  MCP results (`aviationstack_error`, the weather server's `validate_city` and error replies).
- Value objects check their own rules when they are created (trip length 1-60 days, `Money` must be a
  finite amount that is not negative, a rejection needs feedback) and cannot be changed afterwards (frozen dataclasses).
- One error hierarchy: `TravelPlannerError` with `ConfigurationError`, `ValidationError`,
  `LLMResponseFormatError` and `ExternalServiceError` (and their subclasses). Each boundary catches
  only the errors it can handle.
- The user sees `error.user_message` (plain text); technical details go to the log, and API keys are
  masked (`hide_secrets`); the secret fields of `Settings` are left out of its printed form
  (`field(repr=False)`).
- Every Groq call has a 30-second time limit, and only `RetryingLLMClient` retries (the SDK's own
  retries are switched off), so there is one clear retry policy.
- The guardrail fails closed. A failing research agent becomes a failed `ResearchFinding`. A failing
  LLM advice keeps the calculated budget. A plan that cannot be stored is still shown, with a warning.
  A decision that cannot be written to the approval history is still applied (the error is logged).

## 6. Concurrency and thread safety

- `ResearchCoordinator` runs the selected flight, hotel and weather agents at the same time on a
  `ThreadPoolExecutor`, with a time limit (`RESEARCH_TIMEOUT_SECONDS`, default 45 s). The user waits
  for the slowest agent instead of the sum of all three.
- Thread-safety strategy:
  - inputs are immutable (`str`, frozen `TripConstraints`);
  - agents keep no per-request state; each worker returns its own `ResearchFinding`, and only the
    coordinating thread writes the results dictionary;
  - the one shared changeable object, the MCP tool list, is loaded once under a `threading.Lock`
    in `McpToolGateway`;
  - every MCP call runs in its own event loop (`asyncio.run`) inside its worker thread;
  - `SqlitePlanStore` opens a connection per operation and writes under a lock; `PostgresPlanStore`
    borrows connections from a thread-safe pool;
  - the time limit and `shutdown(wait=False, cancel_futures=True)` stop a stuck service from
    blocking the workflow (no deadlock).

## 7. Persistence

`travel_planner/workflow/schema.sql` defines two tables, used by SQLite (sample mode) and PostgreSQL
(live mode): `trip_plans` (every finished plan) and `approval_events` (every human decision).
LangGraph stores paused workflows in its own checkpointer (`InMemorySaver` in sample mode,
`PostgresSaver` in live mode).

## 8. Tests and CI

- Black-box tests designed with equivalence partitioning and boundary values
  (`tests/unit/test_blackbox_design.py`) and white-box basis-path tests
  (`tests/unit/test_whitebox_basis_paths.py`), both from the SE431 Milestone 2 test design.
- Unit tests (`tests/unit`) and end-to-end tests through the facade (`tests/integration`). The fakes in
  `tests/fakes.py` replace the LLM, so no test needs the internet or an API key.
- Concurrency tests: `test_selected_agents_run_in_parallel`,
  `test_slow_agent_times_out_without_blocking_the_workflow`, `test_parallel_requests_keep_their_results_apart`
  (`test_research_coordinator.py`); `test_tool_catalogue_is_loaded_only_once_by_concurrent_threads`
  (`test_mcp_gateway.py`); `test_concurrent_saves_from_many_threads_are_all_stored` (`test_plan_store.py`).
- Injected failures (`tests/integration/test_planning_workflow.py`): malformed routing output, a failing
  research agent, a temporary LLM error that is retried, a research agent that does not answer within the
  time limit, a failing database when the plan is saved, a failing approval log, an invalid final plan.
- CI (`.github/workflows/ci.yml`) runs on every push and pull request: all tests with coverage (fails
  under 60%; 95% when this document was written) and pylint (fails under 8.0).

## 9. Changes since the Milestone 1 design

- Module boundaries, classes, interfaces and patterns are as designed in Milestone 1.
- Milestone 2: small readability refactorings inside methods (for example plain loops instead of
  generator expressions); no change of behaviour or structure.
- Milestone 2 rework of the inspection defects D-01 to D-04, each fixed test-first: `Money` rejects NaN
  and infinity; API keys are left out of the printed settings; the Groq client has a time limit and no
  hidden SDK retries; the session ID always fits the `thread_id` column. Static-analysis finding SA-01:
  long lines were wrapped.
- Milestone 3 rework of the inspection defects D-05 to D-10: HTTP 408/425 from Groq are now retried;
  routing keywords match whole words ("Costa Rica" no longer selects the budget agent); an invalid final
  plan no longer breaks the session; a refused approval keeps its error message on the page; an approval
  no longer sends old rejection feedback; a revised itinerary says that the budget is for the original
  request. Defects D-11 and D-12 from the post-inspection review were fixed the same way: the destination
  extracted by the LLM is cut to its 200-character column, and a failing approval log no longer stops the
  session.
- Milestone 3, refactorings of code smells (details in [../refactoring_log.md](../refactoring_log.md)):
  new private helpers `ResearchCoordinator._run_in_parallel` and `_in_selected_order` (Figure 3), the
  static method `KeywordRoutingStrategy.select_agents` (Figure 2), and the helper functions
  `content_to_text`, `mentions`, `show_research`, `show_approval_form` and `show_final_plan`.
