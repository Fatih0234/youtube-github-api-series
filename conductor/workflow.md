# Project Workflow (Video-by-Video Tracks)

## Philosophy
- Process > output: document WHY/HOW decisions.
- First principles first: implement core patterns ourselves before adding tools.
- Each track = one video milestone with a small, demo-able deliverable.
- **Coding Coach Active:** Always leave "Coaching Hints" in task implementations and "Target Discovery Questions" in the exploration phase.

## Track Lifecycle
1) Define track goal + deliverables (in a track markdown file).
2) **Coach-Guided Discovery:** Formulate 2-3 target questions relevant to project goals before implementation.
3) Implement in small commits, adding "Coaching Hints" for learners.
4) Add teaching artifacts:
   - WHY / TRY / PITFALL notes in docs or comments.
5) Verify:
   - run the relevant script(s)
   - confirm expected files/tables exist
5) Write a short track recap (what changed + why).

## Minimal Quality Gates (keep lightweight)
- Code is readable and runnable.
- Basic error handling exists.
- Outputs are inspectable (files in data/, notes in docs/).
- No requirement for >80% coverage for MVP (tests are optional early; add later if helpful).

## Track Mapping (planned)
- Track 1: API Discovery Pack (REST Client + checklist + notes)
- Track 2: Pagination generator (yield-based iterator)
- Track 3: Rate limits + retries + error classification
- Track 4: Bronze landing + run metadata + idempotency
- Track 5: DuckDB transforms (Silver/Gold)
- Track 6: Simple analytics/report output
- Optional Track 7: Airflow upgrade (earned)
- Optional Track 8: Metabase dashboard
