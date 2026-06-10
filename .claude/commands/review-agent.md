# Review Agent Code Changes

Perform a focused code review of agent-related changes. Scope: $ARGUMENTS

## Review checklist — work through every item

### Correctness
- [ ] **State keys**: Does the node return dict keys that exist in `AgentState` / `InvestDebateState` / `RiskDebateState`?
- [ ] **Report assignment**: Is `report = result.content if len(result.tool_calls) == 0 else ""`? (Never assign tool-call results as report)
- [ ] **Tool binding**: Is `llm.bind_tools(tools)` used? Tools must be passed to bind, not just listed.
- [ ] **Prompt partials**: Are all `{variable}` placeholders in the prompt template filled via `.partial()` or passed in the invocation dict?

### Graph wiring (if nodes/edges changed)
- [ ] **Node registration**: Is the node added to `GraphSetup.setup_graph()` via `workflow.add_node()`?
- [ ] **Edge completeness**: Does every node have at least one incoming and one outgoing edge?
- [ ] **Conditional routing**: If using `add_conditional_edges`, does the routing function cover all possible return values?
- [ ] **Tool node pairing**: Does each agent node that calls tools have a corresponding `ToolNode` registered in `_create_tool_nodes()`?

### LLM client (if client code changed)
- [ ] **Allowed kwargs**: Only pass kwargs that the underlying LangChain Chat class accepts
- [ ] **No hardcoded credentials**: No API keys in code
- [ ] **validate_model()**: Returns `bool`, not raises
- [ ] **Registered in PROVIDER_MAP**: Factory can instantiate the new client

### Data / tools (if dataflow code changed)
- [ ] **Uses abstract wrappers**: Imports from `agent_utils.py`, not vendor-specific modules directly
- [ ] **Config routing**: Uses `get_config()["data_vendors"]` or `tool_vendors` for vendor selection
- [ ] **Handles empty data**: Returns empty DataFrame or meaningful message, doesn't crash on missing data

### System prompts (if prompts changed)
- [ ] Avoids vague language ("trends are mixed", "generally positive")
- [ ] Requests specific data (numbers, percentages, dates)
- [ ] Specifies output format (sections + Markdown table)
- [ ] Does NOT include the `FINAL TRANSACTION PROPOSAL` termination string unless this is a decision-making agent

### Tests (if test files changed)
- [ ] Test uses mock LLM to avoid real API calls
- [ ] Test covers the happy path and at least one error case
- [ ] Test verifies the node returns the expected state dict keys

## How to run the review

1. Read each changed file completely
2. Check each item in the checklist
3. For each failed item: state the file, line number, and exact problem
4. Suggest the minimal fix (not a rewrite)
5. Summarize: N issues found, M critical (would cause runtime errors), K style

## Quick smoke test after changes
```bash
python -c "
from tradingagents.graph.trading_graph import TradingAgentsGraph
# Minimal config — catches import errors and graph setup failures
print('Import OK')
"
```
