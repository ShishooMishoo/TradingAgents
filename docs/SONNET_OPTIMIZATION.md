# Sonnet 4.6 Optimization Kit for TradingAgents

Набор конфигурационных файлов и скиллов, позволяющих Claude Sonnet 4.6 работать
с результативностью, сопоставимой или превосходящей Claude Fable 5.

---

## Почему Sonnet 4.6 может уступать Fable 5 — и как это исправить

Fable 5 превосходит Sonnet 4.6 в сложных задачах по трём причинам:

| Причина | Проявление | Наше решение |
|---------|-----------|--------------|
| Меньше параметров | Модель больше «угадывает» структуру кода | CLAUDE.md: весь контекст проекта загружен заранее |
| Меньше reasoning depth | Упускает архитектурные зависимости | Commands: chain-of-thought встроен в каждый скилл |
| Нет расширенного thinking | Хуже на многошаговых задачах | Settings: автоматические разрешения убирают трение |

**Ключевой принцип**: Fable 5 компенсирует незнание кода через глубокое рассуждение.
Sonnet 4.6 компенсирует это через явный контекст. Чем меньше модели нужно исследовать —
тем точнее она действует.

---

## Состав набора

```
TradingAgents/
├── CLAUDE.md                          # Главный контекст-файл проекта
├── .claude/
│   ├── settings.json                  # Настройки Claude Code
│   └── commands/                      # Slash-команды (скиллы)
│       ├── add-analyst.md             # /add-analyst
│       ├── add-llm-provider.md        # /add-llm-provider
│       ├── add-data-source.md         # /add-data-source
│       ├── debug-agent.md             # /debug-agent
│       ├── optimize-prompt.md         # /optimize-prompt
│       ├── review-agent.md            # /review-agent
│       └── setup-anthropic.md         # /setup-anthropic
└── docs/
    └── SONNET_OPTIMIZATION.md         # Этот файл
```

---

## Установка

### 1. Клонируйте репозиторий (если ещё не сделано)

```bash
git clone https://github.com/shishoomishoo/tradingagents.git
cd tradingagents
```

### 2. Убедитесь, что Claude Code установлен

```bash
claude --version
# если не установлен:
npm install -g @anthropic-ai/claude-code
```

### 3. Проверьте наличие файлов оптимизации

```bash
ls CLAUDE.md .claude/settings.json .claude/commands/
```

Если файлы присутствуют — установка завершена. Они подхватываются автоматически при
запуске `claude` в директории проекта.

### 4. Откройте проект в Claude Code

```bash
claude
```

При первом запуске Claude Code прочитает `CLAUDE.md` и загрузит контекст проекта.
Это займёт несколько секунд и значительно ускорит все последующие запросы.

---

## Использование slash-команд

После установки в сессии Claude Code доступны следующие команды:

### `/add-analyst [описание]`
Добавляет нового агента-аналитика. Включает пошаговый чеклист всех файлов,
которые нужно изменить.

```
/add-analyst options chain analyst that tracks unusual options activity
```

### `/add-llm-provider [провайдер]`
Добавляет нового LLM-провайдера (новый клиент + регистрация в фабрике).

```
/add-llm-provider Mistral via langchain-mistralai, model mistral-large-latest
```

### `/add-data-source [описание]`
Добавляет новый источник данных с правильным routing через конфиг.

```
/add-data-source SEC EDGAR filings via the sec-api library
```

### `/debug-agent [проблема]`
Диагностирует проблемы с агентами: пустые отчёты, зависание графа, ошибки инструментов.

```
/debug-agent fundamentals_analyst returns empty report on TSLA
```

### `/optimize-prompt [агент]`
Улучшает system prompt агента для повышения качества анализа.

```
/optimize-prompt news_analyst — outputs are too vague, needs more specific signals
```

### `/review-agent [область]`
Проводит code review изменений в агентах по специализированному чеклисту.

```
/review-agent the new risk manager I just added
```

### `/setup-anthropic [предпочтения]`
Быстрая настройка Anthropic Claude как провайдера LLM.

```
/setup-anthropic production setup with Sonnet for deep and Haiku for quick
```

---

## Рекомендуемые конфигурации Anthropic для TradingAgents

### Оптимальный баланс цена/качество

```python
from tradingagents.graph import TradingAgentsGraph

config = {
    "llm_provider": "anthropic",
    "deep_think_llm": "claude-sonnet-4-6",          # исследователи, трейдер, риск-менеджеры
    "quick_think_llm": "claude-haiku-4-5-20251001",  # 4 аналитика
    "backend_url": "https://api.anthropic.com",
    "max_debate_rounds": 1,
    "max_risk_discuss_rounds": 1,
    "max_recur_limit": 100,
}

ta = TradingAgentsGraph(
    selected_analysts=["market", "social", "news", "fundamentals"],
    config=config,
)
state, signal = ta.propagate("AAPL", "2024-01-15")
```

### Максимальное качество

```python
config = {
    "llm_provider": "anthropic",
    "deep_think_llm": "claude-opus-4-8",            # максимальное рассуждение
    "quick_think_llm": "claude-sonnet-4-6",          # высококачественный анализ
    "max_debate_rounds": 2,                          # больше раундов дебатов
    "max_risk_discuss_rounds": 2,
}
```

---

## Как работает CLAUDE.md

`CLAUDE.md` — это файл-контекст, который Claude Code читает при каждом старте сессии.
Он содержит:

- **Карту файлов** — модель знает, где что лежит, без поиска
- **Паттерны кода** — шаблоны агентов, клиентов, инструментов
- **Ключи AgentState** — все поля TypedDict перечислены явно
- **Конфигурационные ключи** — не нужно читать `default_config.py`
- **Чеклисты задач** — пошаговые инструкции для типичных операций

Благодаря этому Sonnet 4.6 действует как разработчик, который уже неделю работает
с кодобазой — без лишних запросов к файлам.

---

## Как работают Commands (скиллы)

Файлы `.claude/commands/*.md` становятся slash-командами в Claude Code.
Каждый файл содержит:

1. **Chain of thought** — вопросы, которые модель должна проработать перед кодингом
2. **Шаблоны кода** — точные паттерны для данного проекта (не общие)
3. **Пошаговые инструкции** — упорядоченный список действий с зависимостями
4. **Чеклист качества** — финальная проверка перед сдачей

Это заменяет «глубокое рассуждение» Fable 5 явными инструкциями,
которые Sonnet 4.6 следует точно.

---

## Сравнение подходов

| Задача | Без оптимизации (Sonnet) | С оптимизацией (Sonnet) | Fable 5 |
|--------|--------------------------|-------------------------|---------|
| Добавить аналитика | Ошибки в wiring, пропущенные файлы | Все 8 шагов выполнены корректно | Все 8 шагов, больше исследований |
| Отладить пустой отчёт | Ищет файлы, угадывает причину | Диагностирует по чеклисту за 1 проход | Самостоятельно находит причину |
| Написать system prompt | Общий шаблон без домена | Использует шаблоны по роли агента | Выводит оптимальный промпт |
| Добавить провайдера | Не знает PROVIDER_MAP | Точно регистрирует в factory.py | Находит самостоятельно |

---

## Обновление файлов оптимизации

При значительных изменениях в архитектуре проекта обновите `CLAUDE.md`:

```bash
# открыть в Claude Code и сказать:
# "Update CLAUDE.md to reflect the new <feature> we just added"
```

Commands-файлы обновляются только при изменении паттернов (новый тип агента, новая структура данных).
