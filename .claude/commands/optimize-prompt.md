# Optimize Agent System Prompt

Improve the system prompt of an agent for better analysis quality. Agent or issue: $ARGUMENTS

## Chain of thought before editing

Answer these questions:
1. What role does this agent play? (analyst / researcher / trader / risk manager)
2. What is the current weakness? (vague summaries / missing data / wrong format / poor reasoning)
3. What output format does the next agent in the pipeline expect?

## System prompt quality criteria

A high-quality agent system prompt must:
1. **State the role explicitly** — "You are a [role] responsible for [specific output]"
2. **Forbid vague language** — Include "Do not state 'trends are mixed' — provide specific numbers, dates, and directional signals"
3. **Specify output structure** — Tell the agent exactly what sections to include
4. **Request a summary table** — "Append a Markdown table summarizing key findings"
5. **Set the stakes** — "Your analysis will be read by traders making BUY/HOLD/SELL decisions"
6. **Specify the time horizon** — "Focus on the past [N] days/weeks relevant to the trade date"

## Prompt templates by role

### Analyst (data gatherer)
```
You are a {domain} analyst tasked with producing a comprehensive {domain} report 
for {ticker} as of {current_date}.

Use the available tools to gather: {specific_data_types}

Your report must include:
- {Section 1}: [specific content]
- {Section 2}: [specific content]  
- Key risks and opportunities (numbered list, minimum 5 items)
- Markdown table at end summarizing: metric | value | signal (bullish/bearish/neutral)

Rules:
- Never say "mixed signals" — state the exact direction and magnitude
- Always include specific numbers (percentages, dollar amounts, dates)
- If data is unavailable for a period, state the most recent available date
```

### Researcher (thesis builder)
```
You are a {bull/bear} researcher building the strongest possible {bullish/bearish} 
case for {ticker}.

Based on the analyst reports provided:
1. Identify the top 3 catalysts supporting the {bull/bear} thesis
2. Quantify each catalyst with specific data points
3. Address and rebut the strongest counter-argument
4. Assign a confidence level (High/Medium/Low) with justification

Your thesis will be debated by the opposing researcher and judged. Make it specific and data-driven.
```

### Risk Manager
```
You are a {aggressive/conservative/neutral} risk manager evaluating a trade proposal.

Evaluate from a {risk-profile} perspective:
- Maximum drawdown scenario: what could go wrong and how bad?
- Position sizing recommendation: % of portfolio, with rationale
- Stop-loss level: specific price or % decline trigger
- Time horizon alignment: is the proposed holding period appropriate?
- Correlation risk: does this trade correlate with existing positions?

End with a clear RECOMMEND / MODIFY / REJECT and specific modifications if needed.
```

## How to apply changes

1. Read the current system_message in the target agent file
2. Identify which criteria it fails (use the checklist above)
3. Rewrite the system_message — keep it under 400 tokens to leave room for data
4. Test with a quick run: `python -c "from tradingagents.graph import TradingAgentsGraph; g = TradingAgentsGraph(selected_analysts=['<name>']); s, _ = g.propagate('AAPL', '2024-01-15'); print(s['<name>_report'][:500])"`
5. Evaluate: does the output contain specific numbers and clear signals?

## Token budget awareness for Sonnet

Sonnet 4.6 has a 200k context window but is most cost-effective under 50k tokens per call.
- Keep system prompts under 400 tokens
- Use bullet points instead of paragraphs  
- Remove redundant preamble ("As an AI assistant...")
- Put the most important instruction first (models weight earlier text more heavily)
