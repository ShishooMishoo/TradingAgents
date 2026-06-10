# Add New Analyst Agent

Add a new analyst agent to the TradingAgents framework. The analyst name or description is: $ARGUMENTS

## Chain of thought

Think through this step by step before writing any code:

1. **Determine the analyst's role**: What data does it analyze? What report does it produce? What tools does it need?
2. **Choose tools**: Select from existing tools in `agent_utils.py` or plan new ones if needed.
3. **Name the report field**: It will be stored as `<name>_report` in `AgentState`.

## Implementation steps

Execute in this exact order:

### Step 1 — Create the analyst file
Create `tradingagents/agents/analysts/<name>_analyst.py` using this exact pattern:
```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from tradingagents.agents.utils.agent_utils import <tools>
from tradingagents.dataflows.config import get_config

def create_<name>_analyst(llm):
    def <name>_analyst_node(state):
        current_date = state["trade_date"]
        ticker = state["company_of_interest"]

        tools = [<tool_list>]

        system_message = (
            "You are a researcher tasked with analyzing <domain> about a company. "
            "Write a comprehensive report covering <key_aspects>. "
            "Include as much detail as possible — do not state 'trends are mixed', "
            "provide fine-grained insights that help traders make decisions. "
            "Append a Markdown table at the end organizing key points."
        )

        prompt = ChatPromptTemplate.from_messages([
            (
                "system",
                "You are a helpful AI assistant, collaborating with other assistants."
                " Use the provided tools to progress towards answering the question."
                " If you are unable to fully answer, that's OK; another assistant with different tools"
                " will help where you left off. Execute what you can to make progress."
                " If you or any other assistant has the FINAL TRANSACTION PROPOSAL: **BUY/HOLD/SELL**"
                " prefix your response with FINAL TRANSACTION PROPOSAL: **BUY/HOLD/SELL**."
                " You have access to the following tools: {tool_names}.\n{system_message}"
                " The current date is {current_date}. The company is {ticker}",
            ),
            MessagesPlaceholder(variable_name="messages"),
        ])

        prompt = prompt.partial(system_message=system_message)
        prompt = prompt.partial(tool_names=", ".join([t.name for t in tools]))
        prompt = prompt.partial(current_date=current_date)
        prompt = prompt.partial(ticker=ticker)

        chain = prompt | llm.bind_tools(tools)
        result = chain.invoke(state["messages"])
        report = result.content if len(result.tool_calls) == 0 else ""
        return {"messages": [result], "<name>_report": report}

    return <name>_analyst_node
```

### Step 2 — Register in AgentState
In `tradingagents/agents/utils/agent_states.py`, add the new report field:
```python
<name>_report: str
```

### Step 3 — Register tools in TradingAgentsGraph
In `tradingagents/graph/trading_graph.py`, add to `_create_tool_nodes()`:
```python
"<name>": ToolNode([<tool_list>]),
```

### Step 4 — Wire into graph
In `tradingagents/graph/setup.py`, inside `setup_graph()`:
- Import `create_<name>_analyst` from `tradingagents.agents`
- Add node: `workflow.add_node("<name>_analyst", create_<name>_analyst(self.quick_thinking_llm))`
- Add edge from previous node to `"<name>_analyst"`
- Add edge from `"<name>_analyst"` to next node

### Step 5 — Add to __init__.py
In `tradingagents/agents/__init__.py`:
```python
from tradingagents.agents.analysts.<name>_analyst import create_<name>_analyst
```

### Step 6 — Update log
In `TradingAgentsGraph._log_state()`, add:
```python
"<name>_report": final_state["<name>_report"],
```

### Step 7 — Verify
Run `python -c "from tradingagents.agents import create_<name>_analyst; print('OK')"` to confirm import works.

## Quality checklist
- [ ] system_message asks for fine-grained insights (not vague summaries)
- [ ] system_message requests a Markdown table at the end
- [ ] Report field added to AgentState
- [ ] Tool node registered with correct tool list
- [ ] Graph edges are correct (no orphan node)
- [ ] Import in `__init__.py` added
