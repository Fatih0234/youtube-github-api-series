# Product Guidelines

## Educational Focus

The primary goal is to teach **how to read and use API documentation before writing pipeline code**, using a hands-on, first-principles approach.

* **Process > Output:** Emphasize *how we think and decide* (what we checked in docs, what we verified with probes) more than the final result.
* **Step-by-step, code-along learning:** Break work into small milestones (each milestone maps to a video/track) with runnable commands and visible artifacts.
* **Explain “Why” + guided discovery:** For each concept (endpoints, headers, status codes, pagination, rate limits), include:

  * `WHY` (purpose),
  * `TRY` (small experiment learners can run),
  * `PITFALL` (common gotchas).
* **Reproducible exploration artifacts:** Treat API discovery as a first-class deliverable (e.g., REST Client `.http` requests + a checklist + notes).

## Visual Branding & “UI” (Repo-first, not a web app)

This project is primarily a **repo-first learning tool**, not a frontend demo app.

* **Minimalist learning artifacts:** Prioritize clarity through:

  * clean folder structure and naming,
  * readable `.http` requests,
  * readable logs,
  * inspectable outputs (saved JSONL, tables, simple charts).
* **Optional UI later:** Avoid building HTML/CSS UI early. If any “visuals” are needed, prefer:

  * terminal output summaries,
  * DuckDB query outputs,
  * simple plots,
  * (optional later) Metabase dashboards once gold tables exist.

## User Experience & Reliability (Learning-oriented)

* **Immediate feedback loop (CLI + files):** Learners should see results quickly via:

  * running REST Client requests,
  * running Python scripts,
  * inspecting outputs in `data/bronze`, `data/silver`, `data/gold`,
  * running quick DuckDB queries.
* **Error handling as a lesson:** Implement and explain:

  * status codes (2xx/4xx/5xx),
  * timeouts,
  * retries/backoff (when appropriate),
  * rate limit behavior (and how to detect it),
  * fail-fast vs retryable errors.
* **Incremental, track-based delivery:** Each video/track should have a clear deliverable and should not “solve everything at once.”

## Coding Coach Role (Interactive Learning)

* **Hints in Implementation:** In every track and task, provide small, actionable "Coaching Hints" that suggest optimizations, alternative approaches, or deep-dive topics.
* **Lead with Questions:** During the discovery phase, don't just provide answers. Pose "Target Questions" that guide the learner toward discovering the most critical project-specific constraints and opportunities themselves.
* **Project-Goal Centric Discovery:** Ensure every discovery exploration is directly tied back to the final project's core goals (e.g., GitPulse's health monitor), rather than being generic API explorations.
* **Relevant Code Examples:** Always provide relevant code snippets within discovery notes to show *how* a discovered API feature translates to real implementation.

## Tooling Philosophy (Important)

* **First principles first:** Implement core patterns ourselves initially (pagination, retries, checkpointing, bronze landing) to understand what tools abstract away.
* **Earned tools:** Only introduce Airflow/Metabase later **after** demonstrating the limitations of the bare-metal approach, and explicitly explain why the tool helps.
