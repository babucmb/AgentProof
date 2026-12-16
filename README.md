# AgentProof

A multi-agent platform where AI agents test other AI agents: they generate tasks, inject tool failures,
run an agent under test, and judge the full execution trace (tool choice, arguments, retries, grounding,
final answer).

> Status: Stages 0-3 done (skeleton, Gemini client, tool sandbox, Agent Under Test, tracing + viewer).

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
