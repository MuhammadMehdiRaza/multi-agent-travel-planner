# Live demo script (Milestone 3)

The demo uses the submitted build (`v1.0-m3`) in **sample mode**, so it needs only a Groq key and
does not use the AviationStack monthly quota. Each step names the member who explains it.

| # | What to show | How | Who explains |
|---|---|---|---|
| 1 | Start the app | `streamlit run frontend.py` (`.env`: `DATA_SOURCE=sample`, own `GROQ_API_KEY`) | Ahmed |
| 2 | Input validation | Type `hi` and press *Create draft plan*: the request is rejected before any LLM call | Owais |
| 3 | Guardrail | Type `Please solve my calculus homework for me`: rejected with the guardrail's reason | Owais |
| 4 | Routing (Strategy) | Type the Japan example; point to *routing: llm* and the selected agents | Owais |
| 5 | Parallel research | Point to the Flights, Hotels and Weather sections (labelled sample data) | Mehdi |
| 6 | Budget verdict | `Plan a complete 7 days Japan trip including flights, hotels and sightseeing under 2 lakhs` gives OVER BUDGET with the cost table | Owais |
| 7 | Human approval loop | Choose *No, revise it*, write `Add a day in Kyoto`, submit: revision 1 appears | Ahmed |
| 8 | Refused decision | Choose *No, revise it* with empty feedback: the error stays on the page | Ahmed |
| 9 | Final plan and history | Approve; the plan appears and is listed under *My saved plans* | Ahmed |
| 10 | Failure injection | `python -m pytest tests/integration -k "failing or malformed or storage or invalid_final or retried or time_out" -v` | Mehdi |
| 11 | Concurrency tests | `python -m pytest tests/unit/test_research_coordinator.py -v` | Mehdi |
| 12 | Tests and coverage | `python -m pytest --cov=travel_planner --cov-report=term` | Owais |
| 13 | CI | GitHub -> Actions: the runs on `main` and on the pull requests | Ahmed |
| 14 | Patterns in code | Abstract Factory `factories.py`, Adapter `research/mcp_adapters.py`, Strategy `intake/routing.py`, Decorator `llm/decorators.py`, Facade `workflow/facade.py` | owner of each |

## Questions every member should be ready for
- Which pattern did you implement, which problem does it solve, and which alternative did you reject?
- Where is SOLID visible in your module, and where did you decide not to apply it?
- Which defect from the inspection did you fix, and which test proves the fix?
- Which code smell did you refactor, and how do you know the behaviour did not change?
