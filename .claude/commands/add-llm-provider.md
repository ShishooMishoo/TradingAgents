# Add New LLM Provider

Add a new LLM provider client to the TradingAgents framework. Provider details: $ARGUMENTS

## Chain of thought

Before writing code:
1. What is the provider name (lowercase, used as key)?
2. What LangChain class wraps this provider? (e.g. `ChatAnthropic`, `ChatOpenAI`, `ChatGoogleGenerativeAI`)
3. What constructor kwargs does the LangChain class accept?
4. What model name format does the provider use?

## Implementation steps

### Step 1 — Create the client file
Create `tradingagents/llm_clients/<provider>_client.py`:
```python
from typing import Any, Optional
from langchain_<package> import Chat<Provider>
from .base_client import BaseLLMClient
from .validators import validate_model


class <Provider>Client(BaseLLMClient):
    """Client for <Provider> models."""

    def __init__(self, model: str, base_url: Optional[str] = None, **kwargs):
        super().__init__(model, base_url, **kwargs)

    def get_llm(self) -> Any:
        llm_kwargs = {"model": self.model}
        # Add only kwargs that Chat<Provider> accepts:
        ALLOWED = {"timeout", "max_retries", "api_key", "max_tokens", "callbacks"}
        for key in ALLOWED:
            if key in self.kwargs:
                llm_kwargs[key] = self.kwargs[key]
        if self.base_url:
            llm_kwargs["base_url"] = self.base_url
        return Chat<Provider>(**llm_kwargs)

    def validate_model(self) -> bool:
        return validate_model("<provider>", self.model)
```

### Step 2 — Register in factory
In `tradingagents/llm_clients/factory.py`, add to `PROVIDER_MAP`:
```python
"<provider>": <Provider>Client,
```
And add the import at the top of the file.

### Step 3 — Register valid models
In `tradingagents/llm_clients/validators.py`, add the provider's model list:
```python
"<provider>": [
    "<model-name-1>",
    "<model-name-2>",
],
```

### Step 4 — Update __init__.py
In `tradingagents/llm_clients/__init__.py`, export the new client.

### Step 5 — Add example config to default_config.py comments
Add a comment block showing how to configure the new provider:
```python
# <Provider> example:
# "llm_provider": "<provider>",
# "deep_think_llm": "<model>",
# "quick_think_llm": "<fast-model>",
# "backend_url": "<api-base-url>",
```

### Step 6 — Install dependency
```bash
pip install langchain-<package>
```

### Step 7 — Verify
```bash
python -c "from tradingagents.llm_clients import create_llm_client; c = create_llm_client('<provider>', '<model>'); print(type(c.get_llm()))"
```

## Quality checklist
- [ ] Only pass kwargs that the LangChain class actually accepts
- [ ] `validate_model()` returns True for known models
- [ ] Provider key is lowercase and consistent across factory + validators
- [ ] No hardcoded API keys — uses environment variables via LangChain defaults
