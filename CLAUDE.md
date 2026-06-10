# TradingAgents — Claude Code Context

## Project Purpose
Multi-agent LLM financial trading framework that mirrors real-world trading firms. Specialized agents (analysts, researchers, traders, risk managers) collaborate through LangGraph to produce BUY/HOLD/SELL decisions. Agents debate and refine decisions across multiple rounds.

## Architecture Overview

```
TradingAgentsGraph (tradingagents/graph/trading_graph.py)
├── Analysts (quick_thinking_llm)
│   ├── market_analyst       — price/volume/technical indicators
│   ├── social_media_analyst — sentiment from news/social
│   ├── news_analyst         — news events + insider transactions
│   └── fundamentals_analyst — financials, balance sheet, cashflow
├── Researchers (deep_thinking_llm)
│   ├── bull_researcher      — bullish thesis
│   └── bear_researcher      — bearish thesis
├── Managers
│   └── invest_judge         — resolves bull/bear debate → investment plan
├── Trader (deep_thinking_llm)
│   └── trader               — creates trade proposal from investment plan
└── Risk Management (deep_thinking_llm)
    ├── aggressive_risk_mgr  — max-gain perspective
    ├── conservative_risk_mgr — capital-preservation perspective
    ├── neutral_risk_mgr     — balanced perspective
    └── risk_judge           — final decision: FINAL TRANSACTION PROPOSAL: **BUY/HOLD/SELL**
```

**LLM split**: `quick_thinking_llm` → analysts (cheaper, faster); `deep_thinking_llm` → researchers, trader, risk managers (smarter).

## Key Files Map

| File | Purpose |
|------|---------|
| `tradingagents/graph/trading_graph.py` | Main orchestrator, `TradingAgentsGraph` class |
| `tradingagents/graph/setup.py` | Graph node wiring, `GraphSetup` |
| `tradingagents/graph/conditional_logic.py` | Debate round routing |
| `tradingagents/graph/propagation.py` | Initial state creation |
| `tradingagents/graph/reflection.py` | Post-trade memory updates |
| `tradingagents/graph/signal_processing.py` | Extract BUY/HOLD/SELL from text |
| `tradingagents/default_config.py` | All config keys and defaults |
| `tradingagents/agents/analysts/` | Four analyst node factories |
| `tradingagents/agents/researchers/` | Bull/bear researcher factories |
| `tradingagents/agents/managers/` | Investment judge factory |
| `tradingagents/agents/trader/` | Trader node factory |
| `tradingagents/agents/risk_mgmt/` | Three risk agents + risk judge |
| `tradingagents/agents/utils/agent_states.py` | `AgentState`, `InvestDebateState`, `RiskDebateState` TypedDicts |
| `tradingagents/agents/utils/agent_utils.py` | Abstract tool wrappers (vendor-agnostic) |
| `tradingagents/agents/utils/memory.py` | `FinancialSituationMemory` (ChromaDB) |
| `tradingagents/llm_clients/factory.py` | `create_llm_client(provider, model, ...)` |
| `tradingagents/llm_clients/base_client.py` | `BaseLLMClient` ABC |
| `tradingagents/llm_clients/anthropic_client.py` | `AnthropicClient` → `ChatAnthropic` |
| `tradingagents/dataflows/config.py` | `get_config()`, `set_config()` |
| `tradingagents/dataflows/interface.py` | Vendor-routing for tool calls |
| `main.py` | Usage example |
| `cli/` | Typer+Questionary interactive CLI |

## Agent Node Pattern

Every agent is a **factory function** returning a **node function**:

```python
# Pattern: tradingagents/agents/<category>/<agent_name>.py
def create_<agent_name>(llm):
    def <agent_name>_node(state):          # state is AgentState TypedDict
        tools = [tool_fn1, tool_fn2]
        system_message = "..."             # role + output format instructions
        prompt = ChatPromptTemplate.from_messages([
            ("system", "...{tool_names}...{system_message}...{current_date}...{ticker}"),
            MessagesPlaceholder(variable_name="messages"),
        ])
        prompt = prompt.partial(system_message=system_message, ...)
        chain = prompt | llm.bind_tools(tools)
        result = chain.invoke(state["messages"])
        report = result.content if len(result.tool_calls) == 0 else ""
        return {"messages": [result], "<report_key>": report}
    return <agent_name>_node
```

**Report keys in AgentState**: `market_report`, `sentiment_report`, `news_report`, `fundamentals_report`, `investment_plan`, `trader_investment_plan`, `final_trade_decision`.

## Adding a New Analyst — Checklist

1. Create `tradingagents/agents/analysts/<name>_analyst.py` with `create_<name>_analyst(llm)` factory
2. Add import to `tradingagents/agents/__init__.py`
3. Register tools in `TradingAgentsGraph._create_tool_nodes()` (new key in dict)
4. Add node in `GraphSetup.setup_graph()` with `workflow.add_node()`
5. Add edge(s) in `GraphSetup.setup_graph()` 
6. Add new report field to `AgentState` in `agent_states.py`
7. Add analyst name to `selected_analysts` parameter
8. Update `TradingAgentsGraph._log_state()` to capture new report

## LLM Client Pattern

```python
# tradingagents/llm_clients/<provider>_client.py
class <Provider>Client(BaseLLMClient):
    def get_llm(self) -> Any:
        return Chat<Provider>(**{k: v for k, v in self.kwargs.items() if k in ALLOWED_KEYS})
    def validate_model(self) -> bool:
        return validate_model("<provider>", self.model)
```

Register in `tradingagents/llm_clients/factory.py` `PROVIDER_MAP` dict.

## Configuration Keys

```python
DEFAULT_CONFIG = {
    "llm_provider": "openai",        # "openai"|"anthropic"|"google"|"openrouter"|"ollama"
    "deep_think_llm": "gpt-5.2",     # model for complex reasoning
    "quick_think_llm": "gpt-5-mini", # model for analysis tasks
    "backend_url": "...",            # provider API base URL
    "max_debate_rounds": 1,          # bull/bear debate iterations
    "max_risk_discuss_rounds": 1,    # risk team discussion iterations
    "max_recur_limit": 100,          # LangGraph recursion limit
    "data_vendors": {...},           # per-category: "yfinance"|"alpha_vantage"
    "tool_vendors": {...},           # per-tool overrides
}
```

**Anthropic config example**:
```python
config = {
    "llm_provider": "anthropic",
    "deep_think_llm": "claude-sonnet-4-6",
    "quick_think_llm": "claude-haiku-4-5-20251001",
    "backend_url": "https://api.anthropic.com",
}
```

## Data Tools (vendor-agnostic wrappers in agent_utils.py)

| Tool | Description |
|------|-------------|
| `get_stock_data` | OHLCV price data |
| `get_indicators` | RSI, MACD, Bollinger, SMA, EMA |
| `get_fundamentals` | Company profile + key metrics |
| `get_balance_sheet` | Balance sheet statements |
| `get_cashflow` | Cash flow statements |
| `get_income_statement` | P&L statements |
| `get_news` | Recent news articles |
| `get_global_news` | Macro/global news |
| `get_insider_transactions` | SEC insider trading filings |

## AgentState TypedDict (Key Fields)

```python
class AgentState(TypedDict):
    messages: Annotated[list, add_messages]
    company_of_interest: str
    trade_date: str
    market_report: str
    sentiment_report: str
    news_report: str
    fundamentals_report: str
    investment_debate_state: InvestDebateState
    trader_investment_plan: str
    investment_plan: str
    risk_debate_state: RiskDebateState
    final_trade_decision: str
```

## Final Decision Format

The last node outputs text containing:
```
FINAL TRANSACTION PROPOSAL: **BUY** / **HOLD** / **SELL**
```
`SignalProcessor.process_signal()` extracts BUY/HOLD/SELL from this string.

## Development Commands

```bash
pip install -e .                          # install in dev mode
python main.py                            # run example
python -m tradingagents.cli              # interactive CLI
pytest tests/                            # run tests (if present)
```

## Environment Variables

```
ANTHROPIC_API_KEY=...
OPENAI_API_KEY=...
GOOGLE_API_KEY=...
ALPHA_VANTAGE_API_KEY=...
TRADINGAGENTS_RESULTS_DIR=./results
```

## Code Conventions

- Agent factories: `create_<role>(llm)` → returns node function
- Node functions: take `state: AgentState`, return partial state dict
- All imports of agents use `from tradingagents.agents import *`
- Tools are LangChain `@tool` decorated functions in `agent_utils.py`
- Use `get_config()` inside dataflows, never import `DEFAULT_CONFIG` directly
- `quick_thinking_llm` for read/analysis; `deep_thinking_llm` for reasoning/decisions
