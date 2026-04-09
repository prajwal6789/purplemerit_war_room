# WAR_ROOM (Assessment 1)

Multi-agent system that simulates a cross-functional "war room" during a product launch. It analyzes a mock dashboard (metrics + user feedback) and produces a structured launch decision: `Proceed` / `Pause` / `Roll Back`, plus an action plan.

## Agents

- `Sentinel` — validates inputs
- `Data Analyst` — aggregates metrics, compares trends, detects anomalies
- `Marketing/Comms` — summarizes feedback sentiment + themes
- `Product Manager` — produces a go/no-go decision (LLM-backed when enabled, otherwise heuristic)
- `Risk/Critic` — challenges assumptions and raises severity based on evidence
- `Coordinator` — composes the required final JSON output

## Tools (programmatic)

- `tools/metrics_tools.py` — metric aggregation + trend direction
- `tools/trend_tools.py` — before/after trend comparison
- `tools/anomaly_tools.py` — anomaly detection (z-score)
- `tools/sentiment_tools.py` — sentiment + topic summary

## How to run

### 1) Create venv + install deps

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Linux/macOS (bash/zsh):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2) Run

```powershell
python orchestration.py
```

Outputs:

- `output/launch_decision.json`
- `output/agent_reports.json` (per-agent structured reports)
- `traces/run_trace.log` (JSON lines)



