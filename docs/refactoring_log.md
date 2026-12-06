# Refactoring log (Milestone 3)

Code smells were found with radon (cyclomatic complexity) and code review; the two largest
(`show_snapshot` and `ResearchCoordinator.run`) were deferred to Milestone 3 in the SE431 Milestone 2
static-analysis report. All six were fixed in Milestone 3. Every refactoring keeps the behaviour: the test files
were not changed, all tests pass, and CI is green for the refactoring commit.

Complexity grades (radon): A = 1-5 (simple), B = 6-10, C = 11-20. Reproduce with
`python -m radon cc <file> -s`.

| ID | Code smell | Where | Owner | Task | Before | After |
|---|---|---|---|---|---|---|
| R1 | Long method doing three jobs (start threads, collect results, order them) | `travel_planner/research/coordinator.py`, `ResearchCoordinator.run` | Muhammad Mehdi Raza | `refactor/research-coordinator-run` | `run` B (9) | `run` A (4), `_run_in_parallel` A (4), `_in_selected_order` A (3) |
| R2 | Long method (agent selection mixed with constraint extraction) | `travel_planner/intake/routing.py`, `KeywordRoutingStrategy.route` | Mian Muhammad Owais | `refactor/keyword-route` | `route` B (8) | `route` A (2), `select_agents` B (7) |
| R3 | Long function, the most complex in the project | `frontend.py`, `show_snapshot` | Ahmed Yar Durrani | `refactor/ui-show-snapshot` | `show_snapshot` C (13), see the note | `show_snapshot` A (4), `show_research` B (6), `show_approval_form` A (4), `show_final_plan` A (2) |
| R4 | Function doing two things (convert and shorten) | `travel_planner/research/mcp_adapters.py`, `tool_result_to_text` | Muhammad Mehdi Raza | `refactor/tool-result-to-text` | `tool_result_to_text` B (8) | `tool_result_to_text` A (2), `content_to_text` B (7) |
| R5 | Complex conditional inside a loop | `travel_planner/planning/budget_parser.py`, `BudgetParser._find_currency` | Mian Muhammad Owais | `refactor/budget-parser-currency` | `_find_currency` B (6) | `_find_currency` A (4), `mentions` A (3) |
| R6 | Duplicated code (the facade copied the section loop of `nodes.research_sections`) | `travel_planner/workflow/facade.py`, `TravelPlanningFacade.snapshot` | Ahmed Yar Durrani | `refactor/facade-research-sections` | `snapshot` B (7), loop in two places | `snapshot` A (5), one shared function |

Note on R3: `show_snapshot` was C (11) in the Milestone 2 static analysis; the defect fixes D-08 and D-09 each
added one decision, so it was C (13) just before the refactoring.

## How behaviour was kept the same

1. Before the change, all tests pass on `main`.
2. The refactoring commit changes only the application file; no test file is changed.
3. After the change, all tests still pass locally and in CI (see the green check of the commit in the
   pull request of each task).
4. The pull request was reviewed by another member before it was merged.

## Earlier refactorings (Milestone 2)

Each Milestone 2 task followed red -> green -> refactor. The refactor commits made the code easier to
read without changing behaviour, for example plain loops instead of generator expressions
(`domain/models.py`, `intake/validation.py`, `intake/routing.py`, `workflow/plan_store.py`), no
nested functions (`settings.py`, `planning/budget.py`), and named checks and step-by-step calculations
instead of one-line expressions (`llm/groq_adapter.py`, `llm/decorators.py`). The static-analysis
finding SA-01 (lines longer than 110 characters) was fixed by wrapping the lines (pull request #31).
