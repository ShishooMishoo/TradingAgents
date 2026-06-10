# Add New Data Source / Tool

Add a new data source or data tool to the TradingAgents framework. Data source details: $ARGUMENTS

## Chain of thought before writing code

1. What data does this source provide? (price, fundamentals, news, alternative data)
2. Which existing vendor category does it fit: `core_stock_apis`, `technical_indicators`, `fundamental_data`, `news_data`, or new?
3. Which agents would use this tool? (analysts primarily)
4. Does this replace an existing tool or add a new one?

## Architecture for data tools

Data tools follow a **two-layer** pattern:
```
agent_utils.py           ← abstract @tool wrapper (vendor-agnostic)
    ↓ calls
dataflows/interface.py   ← vendor routing via get_config()["data_vendors"]
    ↓ calls
dataflows/<vendor>_utils.py  ← vendor-specific implementation
```

## Implementation steps

### Step 1 — Implement vendor-specific function
Create or add to `tradingagents/dataflows/<vendor>_utils.py`:
```python
def get_<data_type>_<vendor>(ticker: str, start_date: str, end_date: str) -> str:
    """Fetch <data_type> from <vendor>. Returns formatted string for LLM consumption."""
    # fetch data ...
    # format as readable text/markdown ...
    return formatted_string
```

**Data formatting rules**:
- Return a string (not a DataFrame or dict) — agents are LLMs
- Include column headers and units
- Use Markdown tables for tabular data
- If no data: return `"No <data_type> data available for {ticker} in the requested period."`

### Step 2 — Add routing in interface.py
In `tradingagents/dataflows/interface.py`, add the routing logic:
```python
def get_<data_type>(ticker: str, start_date: str, end_date: str) -> str:
    config = get_config()
    vendor = config.get("data_vendors", {}).get("<category>", "yfinance")
    # or tool-level override:
    vendor = config.get("tool_vendors", {}).get("get_<data_type>", vendor)
    
    if vendor == "<vendor>":
        return get_<data_type>_<vendor>(ticker, start_date, end_date)
    elif vendor == "yfinance":
        return get_<data_type>_yfinance(ticker, start_date, end_date)
    else:
        raise ValueError(f"Unknown vendor: {vendor}")
```

### Step 3 — Create abstract @tool wrapper
In `tradingagents/agents/utils/agent_utils.py`, add:
```python
@tool
def get_<data_type>(ticker: str, start_date: str, end_date: str) -> str:
    """
    Fetch <data_type> for a given ticker between start_date and end_date.
    
    Args:
        ticker: Stock ticker symbol (e.g. 'AAPL')
        start_date: Start date in YYYY-MM-DD format
        end_date: End date in YYYY-MM-DD format
    
    Returns:
        Formatted string with <data_type> data
    """
    from tradingagents.dataflows.interface import get_<data_type> as _get
    return _get(ticker, start_date, end_date)
```

**Critical**: The docstring IS the tool description the LLM sees. Make it clear and specific.

### Step 4 — Register in config (if new category)
In `tradingagents/default_config.py`, add to `data_vendors`:
```python
"<new_category>": "<default_vendor>",
```

### Step 5 — Add to tool node
In `TradingAgentsGraph._create_tool_nodes()`, add the new tool to the relevant node(s).

### Step 6 — Update analyst system prompts
Add the new tool to the relevant analyst's `system_message`:
```
"Use `get_<data_type>` for <description of when to use it>."
```

### Step 7 — Verify
```bash
python -c "
from tradingagents.agents.utils.agent_utils import get_<data_type>
result = get_<data_type>.invoke({'ticker': 'AAPL', 'start_date': '2024-01-01', 'end_date': '2024-01-15'})
print(result[:200])
"
```

## Quality checklist
- [ ] Returns a string (not DataFrame/dict/list)
- [ ] Returns a meaningful message when data is unavailable (no exception)
- [ ] Docstring clearly explains what data it returns and the date format
- [ ] Vendor routing respects both category-level and tool-level config overrides
- [ ] Added to the correct tool node in `_create_tool_nodes()`
- [ ] System prompt of using agent mentions when to call this tool
