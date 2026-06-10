# Debug Agent Issues

Diagnose and fix issues with agent nodes, graph state, or LLM calls. Issue description: $ARGUMENTS

## Diagnostic chain of thought

Work through these questions in order — stop at the first one that reveals the problem:

### 1. Is it a graph routing issue?
Check `tradingagents/graph/conditional_logic.py`:
- Does the routing function return the right next node name?
- Are debate round counters incrementing correctly?
- Is `max_debate_rounds` / `max_risk_discuss_rounds` set correctly in config?

### 2. Is it a state propagation issue?
Check `tradingagents/agents/utils/agent_states.py`:
- Does the TypedDict have the expected field?
- Is the node returning the correct keys in its return dict?
- For debate states: are `InvestDebateState` / `RiskDebateState` sub-dicts updated correctly?

### 3. Is it a tool call loop issue?
Agent nodes check `if len(result.tool_calls) == 0` to decide if the answer is final.
- If the agent keeps calling tools without producing a report, the tool may be returning errors or empty data.
- Add debug: `print(result.tool_calls)` before the check.
- Check the data vendor: run `get_config()` and verify `data_vendors` maps to the right vendor.

### 4. Is it an LLM / model issue?
- Verify the model name in `default_config.py` or the passed config dict.
- Run `create_llm_client(provider, model).validate_model()` — returns True if model is known.
- Check for `max_tokens` limits — Anthropic models require explicit `max_tokens`.

### 5. Is it a memory / ChromaDB issue?
Check `tradingagents/agents/utils/memory.py`:
- `FinancialSituationMemory` stores in `data_cache_dir` — verify the path exists and is writable.
- ChromaDB collection names must be unique per memory instance.

## Common fixes

**Empty report after agent run**:
Agent called tools but never produced final text. The node only sets the report when `tool_calls == 0`.
Fix: Add a follow-up invocation or increase `max_recur_limit`.

**RecursionError / graph runs forever**:
`max_recur_limit` too low, or conditional logic routing loop.
Fix: Increase `max_recur_limit` in config, or check `ConditionalLogic` routing conditions.

**`KeyError` on state field**:
Node references a field not in `AgentState`.
Fix: Add the field to `AgentState` TypedDict in `agent_states.py`.

**Anthropic tool calling broken**:
`ChatAnthropic` requires `max_tokens` to be set explicitly.
Fix: Add `"max_tokens": 4096` (or higher) to config or LLM kwargs.

**Wrong vendor data / empty dataframe**:
`get_config()` returns stale config before `set_config()` is called.
Fix: Ensure `TradingAgentsGraph.__init__` calls `set_config(self.config)` before any tool calls.

## Debug mode usage

```python
graph = TradingAgentsGraph(debug=True, config=config)
final_state, signal = graph.propagate("AAPL", "2024-01-15")
# debug=True streams each message to stdout for inspection
```

## Trace the LangGraph execution

```python
for chunk in graph.graph.stream(init_state, **args):
    print(list(chunk.keys()))  # see which node just ran
    if "messages" in chunk:
        chunk["messages"][-1].pretty_print()
```
