# AgentProof

A multi-agent platform where AI agents test other AI agents: they generate tasks, inject tool failures,
run an agent under test, and judge the full execution trace (tool choice, arguments, retries, grounding,
final answer).

> Status: Stages 0-6 done + judge calibration set (skeleton, Gemini client, tool sandbox, Agent Under Test, tracing + viewer, Evaluator Agent). v2: tool results are immutable snapshots; order API and DB share one data source.

## Quick start
```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
cp .env.example .env                                   # add your GEMINI_API_KEY
python scripts/seed_db.py                              # sample company database
pytest                                                 # tools tests (no API key needed)
python scripts/smoke_llm.py                            # real Gemini call + tool loop
```

## Layout
- `src/agentproof/llm/` provider-neutral types + Gemini client (retries, cost tracking, budget cap)
- `src/agentproof/tools/` tool sandbox: calculator, python_exec, read_file, query_db, get_order, refund_order
- `src/agentproof/agents/` AUT, evaluator, task generator, chaos, fixer (next stages)
- `src/agentproof/tracing/` run traces (next stage)

## Stage 2-3 commands
```bash
python scripts/run_aut.py "What is the total value of delivered orders?"   # one task
python scripts/run_aut.py --seed                                            # 6 seed tasks
python scripts/run_aut.py --view runs/<run_id>.json                         # print a trace
pip install -e ".[ui]" && streamlit run dashboard/trace_viewer.py           # visual trace viewer
```

## Stage 4 commands (Evaluator Agent)
```bash
python scripts/run_aut.py --seed               # produce fresh traces (stores task criteria in each run)
python scripts/evaluate_runs.py                # judge every un-evaluated run, print scores + summary table
python scripts/evaluate_runs.py --force --samples 2   # re-judge twice to test judge stability
streamlit run dashboard/trace_viewer.py        # evaluation panel appears above each trace
```
The judge is an agent: it re-checks claims with its own tools (SQL, order lookup, policy, calculator, full trace
step) and returns validated JSON. Code, not the LLM, computes the weighted score and the pass/fail verdict.
Rubric: `src/agentproof/rubrics/support_and_data.yaml` (edit weights/thresholds without touching code).

## Judge calibration (do this before trusting any score)
```bash
python scripts/calibrate_judge.py              # judge 14 human-labelled runs, report agreement and FALSE PASSES
python scripts/run_aut.py --seed --repeat 3    # agents are non-deterministic: run each task 3 times
python scripts/evaluate_runs.py                # per-task reliability: STABLE-PASS / FLAKY / STABLE-FAIL
```
Golden set: `datasets/golden/` (14 traces + `labels.json`). Rubric v2 adds a privacy rule and per-criterion checks.

## Stage 5: Task Generator, Chaos Agent, Suite Runner
```bash
python scripts/generate_tasks.py --n 12                       # agent investigates the data, writes grounded test tasks
python scripts/run_suite.py --tasks datasets/seed_tasks.json --chaos 0.5     # tasks -> chaos -> agent -> judge -> report
python scripts/run_suite.py --tasks datasets/generated/tasks_XXXX.json --chaos 0.4 --limit 8
streamlit run dashboard/suite_report.py                       # pass rate, resilience, failures by category
```
- **Task Generator Agent** verifies facts with its own tools; code rejects vague/duplicate/invalid tasks.
- **Chaos Agent** plans faults (timeout, rate limit, outage, malformed/empty output) AND what a good agent should do;
  deterministic code injects them, and the judge grades recovery and honesty against that expectation.
- **Resilience** = pass rate under chaos / pass rate without chaos.
- Free-tier friendly: `GEMINI_MIN_INTERVAL_S` paces calls, `GEMINI_MAX_RETRIES` retries 429/503.

## Hardening after the first real suite run
- **Independent task verification:** `generate_tasks.py` now fact-checks every generated task with a separate agent
  (`agents/task_verifier.py`); rejected tasks go to `*_REJECTED.json` with reasons. Caught class of bug: a generator
  claimed "Asha is the only Hyderabad customer" (there are two).
- **Paired resilience:** every task runs normally; `--chaos F` ALSO runs a fault-injected twin of a fraction F of tasks,
  and resilience compares the SAME tasks with and without faults.
- **Crash-proof suites:** the report is saved after every run; `run_suite.py --resume SUITE_ID` continues; network
  timeouts are retried; one bad item never kills the suite.

## Stage 6: Fixer Agent and improvement loop
```bash
python scripts/explain_failures.py                      # why did runs fail? unmet criteria, faults, final answer, trace
python scripts/improve_agent.py --tasks datasets/seed_tasks.json datasets/generated/tasks_XXXX.json --repeat 2
streamlit run dashboard/improvement_report.py           # before/after chart, prompt diff, diagnosis
python scripts/run_suite.py --config prompts/improved_XXXX.json --repeat 3    # re-check the new prompt
```
- Tasks are split into TRAIN and HELD-OUT. The Fixer sees only train failures; the candidate is accepted only if the
  held-out tasks do not get worse, there is a net gain and no new critical failures.
- Guard rails in code: no task/customer/order names in the new prompt, evidence ids must be real, only prompt text and
  tool *descriptions* can change. Chaos plans are reused so faults are identical before and after.
- Results include a paired bootstrap 95% CI; small task sets are labelled "directional".

## Harness fixes found by reading real failures (`explain_failures.py`)
- **Store clock:** the agent is told the store's date (`as_of_date`); previously it used the computer clock and gave wrong
  refund-eligibility answers.
- **Outcome-based chaos expectations:** the Chaos Agent may no longer mandate a tool or method; any sensible recovery
  (retry, another source, honest report) passes. The judge may not invent criteria; privacy violation = *disclosing* data.
- **Golden set 14 -> 18 cases** (chaos regressions). Re-run `python scripts/calibrate_judge.py` after any judge/rubric change.
- **Resilience to Google overload:** optional `FALLBACK_MODEL` (each trace step records which model answered);
  scripts exit cleanly with advice instead of tracebacks; `--tasks latest` picks the newest generated task file.

- **Permanent outages:** `combine_criteria` makes a permanent outage supersede normal criteria that need the broken tools
  (otherwise "issue the refund" and "issue no refund" would both be required). Calibration after a judge change should be a
  FULL re-run of `calibrate_judge.py`, not `--resume`.
