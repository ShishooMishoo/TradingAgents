# Setup Anthropic Claude Provider

Configure TradingAgents to use Anthropic Claude models. Model preferences: $ARGUMENTS

## Recommended Anthropic configurations

### Production (balanced cost/quality)
```python
config = {
    "llm_provider": "anthropic",
    "deep_think_llm": "claude-sonnet-4-6",       # researchers, trader, risk managers
    "quick_think_llm": "claude-haiku-4-5-20251001", # analysts (4 agents)
    "backend_url": "https://api.anthropic.com",
}
```

### Maximum quality
```python
config = {
    "llm_provider": "anthropic",
    "deep_think_llm": "claude-opus-4-8",          # maximum reasoning
    "quick_think_llm": "claude-sonnet-4-6",        # high-quality analysis
    "backend_url": "https://api.anthropic.com",
}
```

### Budget / development
```python
config = {
    "llm_provider": "anthropic",
    "deep_think_llm": "claude-haiku-4-5-20251001", # fast iteration
    "quick_think_llm": "claude-haiku-4-5-20251001",
    "backend_url": "https://api.anthropic.com",
}
```

## Setup steps

### 1. Set the API key
```bash
export ANTHROPIC_API_KEY=sk-ant-...
# or add to .env file:
echo "ANTHROPIC_API_KEY=sk-ant-..." >> .env
```

### 2. Install the dependency
```bash
pip install langchain-anthropic
```

### 3. Verify the client works
```bash
python -c "
from tradingagents.llm_clients import create_llm_client
client = create_llm_client('anthropic', 'claude-haiku-4-5-20251001')
llm = client.get_llm()
result = llm.invoke('Say OK')
print(result.content)
"
```

### 4. Run with Anthropic config
```python
from tradingagents.graph import TradingAgentsGraph

config = {
    "llm_provider": "anthropic",
    "deep_think_llm": "claude-sonnet-4-6",
    "quick_think_llm": "claude-haiku-4-5-20251001",
    "backend_url": "https://api.anthropic.com",
    "max_debate_rounds": 1,
    "max_risk_discuss_rounds": 1,
}

ta = TradingAgentsGraph(
    selected_analysts=["market", "social", "news", "fundamentals"],
    config=config,
)
state, signal = ta.propagate("AAPL", "2024-01-15")
print(f"Decision: {signal}")
print(f"Reasoning: {state['final_trade_decision'][:300]}")
```

## Anthropic-specific notes

- **`max_tokens` is required** for Anthropic models — `AnthropicClient` does not set a default. If you see errors about missing `max_tokens`, add `"max_tokens": 8192` to your config and pass it through `llm_kwargs` in `_get_provider_kwargs()`.
- **Rate limits**: Sonnet 4.6 has a 2M token/minute limit on most tiers. For backtesting multiple days, add delays or use a queue.
- **Tool calling**: Anthropic tool calling format is handled automatically by `langchain-anthropic`.
- **Streaming**: Set `debug=True` on `TradingAgentsGraph` to stream outputs for monitoring.

## Troubleshooting

| Error | Fix |
|-------|-----|
| `AuthenticationError` | Check `ANTHROPIC_API_KEY` is set and valid |
| `Invalid model` from `validate_model()` | Model name not in `validators.py` list — add it |
| Empty `final_trade_decision` | Increase `max_recur_limit` or `max_debate_rounds` |
| `OverloadedError` | Anthropic API overloaded — retry with exponential backoff |
