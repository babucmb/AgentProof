# AgentProof

A multi-agent platform where AI agents test other AI agents: they generate tasks, inject tool failures,
run an agent under test, and judge the full execution trace (tool choice, arguments, retries, grounding,
final answer).

> Status: Stages 0-4 done + judge calibration set (skeleton, Gemini client, tool sandbox, Agent Under Test, tracing + viewer, Evaluator Agent). v2: tool results are immutable snapshots; order API and DB share one data source.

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
