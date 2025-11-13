# AgentGPT - Agent Execution Pipelines

## Оглавление

1. [Введение](#введение)
2. [Архитектура системы](#архитектура-системы)
3. [Основной цикл выполнения](#основной-цикл-выполнения)
4. [Пайплайн 1: START - Создание начальных задач](#пайплайн-1-start---создание-начальных-задач)
5. [Пайплайн 2: ANALYZE - Анализ задачи и выбор инструмента](#пайплайн-2-analyze---анализ-задачи-и-выбор-инструмента)
6. [Пайплайн 3: EXECUTE - Выполнение задачи](#пайплайн-3-execute---выполнение-задачи)
7. [Пайплайн 4: CREATE - Создание новых задач](#пайплайн-4-create---создание-новых-задач)
8. [Пайплайн 5: SUMMARIZE - Суммаризация результатов](#пайплайн-5-summarize---суммаризация-результатов)
9. [Пайплайн 6: CHAT - Интерактивное общение](#пайплайн-6-chat---интерактивное-общение)
10. [Пути выполнения](#пути-выполнения)
11. [Структуры данных](#структуры-данных)
12. [Обработка ошибок](#обработка-ошибок)

---

## Введение

AgentGPT использует модульную архитектуру пайплайнов с отдельными фазами для создания, анализа, выполнения и суммаризации задач. Этот документ описывает все пайплайны выполнения агента, их взаимодействие и потоки данных.

**Ключевые принципы:**
- Разделение ответственности между фазами
- Потоковая передача данных для отзывчивого UX
- Динамический выбор инструментов через OpenAI Function Calling
- Модульная структура для расширяемости

**Основные компоненты:**
- **Backend (Python/FastAPI)**: `/platform/reworkd_platform/web/api/agent/`
- **Frontend (TypeScript/Next.js)**: `/next/src/services/agent/`

---

## Архитектура системы

### Общая схема потока данных

```
┌─────────────────────────────────────────────────────────────────────┐
│                          User Interface                              │
│                    (Next.js + React Components)                      │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       AutonomousAgent                                │
│                   (Main Orchestrator Loop)                           │
│                 autonomous-agent.ts                                  │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Work Queue                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐           │
│  │  START   │→ │ ANALYZE  │→ │ EXECUTE  │→ │ CREATE   │           │
│  │   Work   │  │   Work   │  │   Work   │  │   Work   │           │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘           │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        AgentApi Client                               │
│                     (HTTP API Wrapper)                               │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Backend API Endpoints                             │
│  /api/agent/start   /api/agent/analyze   /api/agent/execute         │
│  /api/agent/create  /api/agent/summarize /api/agent/chat            │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    OpenAIAgentService                                │
│                  (LangChain Integration)                             │
│               open_ai_agent_service.py                               │
└────────────────────────────┬────────────────────────────────────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌─────────┐    ┌─────────┐    ┌─────────┐
        │ Prompts │    │  Tools  │    │ OpenAI  │
        │  .py    │    │  /tools │    │   API   │
        └─────────┘    └─────────┘    └─────────┘
```

---

## Основной цикл выполнения

### Файл: `next/src/services/agent/autonomous-agent.ts`

**Класс:** `AutonomousAgent`

**Основной алгоритм:**

```
START
  │
  ├─> Set lifecycle = "running"
  │
  ├─> Add StartGoalWork to workLog
  │
  └─> WHILE workLog has items:
       │
       ├─> currentWork = workLog.shift()
       │
       ├─> Execute currentWork.run()
       │    └─> Returns void
       │
       ├─> Execute currentWork.conclude()
       │    └─> Performs cleanup and side effects
       │
       ├─> nextWork = currentWork.next()
       │    └─> Returns next Work or undefined
       │
       ├─> IF nextWork exists:
       │    └─> Add nextWork to workLog
       │
       ├─> IF workLog is empty:
       │    ├─> IF model has pending tasks:
       │    │    └─> Create AnalyzeTaskWork for next task
       │    │        └─> Add to workLog
       │    └─> ELSE:
       │         └─> BREAK (no more work)
       │
       └─> CONTINUE

STOP
  │
  └─> Set lifecycle = "stopped"
```

**Псевдокод:**

```typescript
async run() {
  this.lifecycle = "running";
  this.workLog.push(new StartGoalWork(this.model, this.api));

  while (this.workLog.length > 0) {
    const work = this.workLog.shift();

    try {
      await work.run();
      await work.conclude();

      const nextWork = work.next();
      if (nextWork) {
        this.workLog.push(nextWork);
      }

      // Check if more tasks available
      if (this.workLog.length === 0) {
        const nextTask = this.model.getNextTask();
        if (nextTask) {
          this.workLog.push(new AnalyzeTaskWork(
            this.model,
            this.api,
            nextTask
          ));
        }
      }
    } catch (error) {
      if (work.onError(error)) {
        // Retry logic
        await sleep(2000);
        this.workLog.unshift(work); // Re-add to front
      } else {
        this.stop();
        break;
      }
    }
  }

  this.stop();
}
```

---

## Пайплайн 1: START - Создание начальных задач

### Назначение

Преобразует цель пользователя в список начальных поисковых запросов. Это первый шаг в работе агента, где происходит декомпозиция высокоуровневой цели на конкретные задачи.

### Компоненты

**Frontend:** `next/src/services/agent/agent-work/start-task-work.ts`
**Backend Endpoint:** `POST /api/agent/start`
**Backend Handler:** `platform/reworkd_platform/web/api/agent/agent_service/open_ai_agent_service.py:start_goal_agent()`
**Промпт:** `start_goal_prompt` (см. PROMPTS_DOCUMENTATION.md)

### Диаграмма потока

```
┌──────────────────────────────────────────────────────────────────┐
│                      StartGoalWork.run()                         │
└─────────────────────────────┬────────────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Send "Thinking" │
                    │  message to UI   │
                    └─────────┬────────┘
                              │
                              ▼
           ┌──────────────────────────────────────────┐
           │  api.getInitialTasks(goal, language)     │
           │                                           │
           │  HTTP POST /api/agent/start               │
           │  Body: {                                  │
           │    goal: string,                          │
           │    language: string,                      │
           │    model_settings: ModelSettings          │
           │  }                                        │
           └─────────────────┬─────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│               Backend: start_goal_agent()                       │
│                                                                 │
│  1. Build LangChain with start_goal_prompt                      │
│  2. Inject variables: {goal, language}                          │
│  3. Call OpenAI (model: gpt-3.5-turbo or gpt-4)                 │
│  4. Parse JSON response with TaskOutputParser                   │
│  5. Return array of task strings                                │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │ Return Response: │
                    │ {                │
                    │   newTasks: [],  │
                    │   run_id: uuid   │
                    │ }                │
                    └─────────┬────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                  StartGoalWork.conclude()                        │
│                                                                  │
│  For each task in newTasks:                                      │
│    1. Create task message (status: "started")                    │
│    2. Add to model.addMessage(taskMessage)                       │
│    3. Create Task object                                         │
│    4. Add to model.addTask(task)                                 │
│                                                                  │
│  Return: next() = undefined (не создает следующую Work)          │
└──────────────────────────────────────────────────────────────────┘
```

### Детальный поток данных

#### Входные данные

```typescript
interface StartGoalInput {
  goal: string;           // "Create a comprehensive report on AI trends"
  language: string;       // "English" | "Russian" | etc.
  model_settings: {
    model: string;        // "gpt-3.5-turbo" | "gpt-4"
    temperature: number;  // 0.0 - 1.0
    max_tokens: number;   // 500 (default)
  }
}
```

#### Промпт (упрощенная версия)

```
You are a task creation AI called AgentGPT.
You have the following objective: "{goal}".

Create a list of search queries needed to accomplish this goal.
Max 5 queries for simple questions, max 2 for complex questions.
Use Plan-and-Solve prompting strategy.

Examples:
- "Who is the NBA president?" → ["Who is the current president of the NBA?"]
- "Analyze Coca-Cola" → ["What are pros/cons of Coca-Cola?", "What are Coca-Cola's financials?"]

Return as JSON array: ["query 1", "query 2", ...]
```

#### Обработка на Backend

```python
def start_goal_agent(
    self, goal: str, model_settings: ModelSettings, language: str
) -> List[str]:
    # 1. Создаем цепочку LangChain
    chain = LLMChain(
        llm=self._create_llm(model_settings, streaming=False),
        prompt=start_goal_prompt,
        output_parser=TaskOutputParser(completed_tasks=[]),
    )

    # 2. Выполняем цепочку
    try:
        result = chain.run({
            "goal": goal,
            "language": language
        })
        return result  # List[str]
    except Exception as e:
        return []  # На случай ошибки парсинга
```

#### TaskOutputParser

```python
class TaskOutputParser(BaseOutputParser[List[str]]):
    def parse(self, text: str) -> List[str]:
        # Извлекает JSON массив из текста
        # Пример текста: 'Here are the queries:\n["query 1", "query 2"]'

        array_str = extract_array(text)  # Regex для поиска JSON
        # Возвращает: ["query 1", "query 2"]

        # Фильтрует и очищает задачи
        tasks = [remove_prefix(task) for task in array_str]
        return tasks
```

#### Выходные данные

```typescript
interface StartGoalOutput {
  newTasks: string[];  // ["Search for AI trends 2024", "Find major AI companies"]
  run_id: string;      // "550e8400-e29b-41d4-a716-446655440000"
}
```

#### Обновление состояния (conclude)

```typescript
async conclude() {
  const tasks = await this.tasksPromise;

  for (const task of tasks.newTasks) {
    // Создать сообщение задачи
    const taskMessage = createTaskMessage(task);
    this.model.addMessage(taskMessage);

    // Создать объект задачи
    const taskObj: Task = {
      id: generateId(),
      type: "task",
      value: task,
      status: "started",
      result: ""
    };
    this.model.addTask(taskObj);
  }
}
```

### Пример выполнения

**Вход:**
```json
{
  "goal": "Create a comprehensive report on Global Warming",
  "language": "English",
  "model_settings": {
    "model": "gpt-3.5-turbo",
    "temperature": 0.9,
    "max_tokens": 500
  }
}
```

**Промпт для LLM:**
```
You are a task creation AI called AgentGPT. You answer in the "English" language.
You have the following objective "Create a comprehensive report on Global Warming".
Create a list of search queries that would be needed to accomplish this goal...
```

**Ответ LLM:**
```json
[
  "What are the main causes of Global Warming?",
  "What are the effects of Global Warming on the environment?",
  "What are current mitigation strategies for Global Warming?",
  "What are recent research findings on Global Warming?",
  "What are Global Warming statistics for 2024?"
]
```

**Выход:**
```json
{
  "newTasks": [
    "What are the main causes of Global Warming?",
    "What are the effects of Global Warming on the environment?",
    "What are current mitigation strategies for Global Warming?",
    "What are recent research findings on Global Warming?",
    "What are Global Warming statistics for 2024?"
  ],
  "run_id": "abc123"
}
```

**Результат в UI:**
- 5 новых задач со статусом "started"
- Агент готов к следующему шагу: ANALYZE первой задачи

### Следующий шаг

`StartGoalWork.next()` возвращает `undefined`, поэтому основной цикл автоматически создает `AnalyzeTaskWork` для первой задачи из списка.

---

## Пайплайн 2: ANALYZE - Анализ задачи и выбор инструмента

### Назначение

Анализирует задачу и определяет наиболее подходящий инструмент (tool) для ее выполнения. Использует OpenAI Function Calling для динамического выбора между Search, Code, Reason, Image и другими инструментами.

### Компоненты

**Frontend:** `next/src/services/agent/agent-work/analyze-task-work.ts`
**Backend Endpoint:** `POST /api/agent/analyze`
**Backend Handler:** `platform/reworkd_platform/web/api/agent/agent_service/open_ai_agent_service.py:analyze_task_agent()`
**Промпт:** `analyze_task_prompt` (см. PROMPTS_DOCUMENTATION.md)

### Диаграмма потока

```
┌──────────────────────────────────────────────────────────────────┐
│                    AnalyzeTaskWork.run()                         │
└─────────────────────────────┬────────────────────────────────────┘
                              │
                              ▼
               ┌──────────────────────────────┐
               │  Update task status to       │
               │  "executing"                 │
               └──────────────┬───────────────┘
                              │
                              ▼
        ┌──────────────────────────────────────────────┐
        │  api.analyzeTask(goal, task, tool_names)     │
        │                                               │
        │  HTTP POST /api/agent/analyze                 │
        │  Body: {                                      │
        │    goal: string,                              │
        │    task: string,                              │
        │    tool_names: string[],  // ["search"]       │
        │    model_settings: ModelSettings              │
        │  }                                            │
        └─────────────────┬──────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│              Backend: analyze_task_agent()                      │
│                                                                 │
│  1. Get user tools from tool_names                              │
│     - Default: SearchTool (search)                              │
│     - Optional: CodeTool, ImageTool, etc.                       │
│                                                                 │
│  2. Convert tools to OpenAI function specs                      │
│     - Each tool becomes a function definition                   │
│     - Parameters: {reasoning: string, arg: string}              │
│                                                                 │
│  3. Build LangChain with analyze_task_prompt                    │
│     - Inject: {goal, task, language}                            │
│                                                                 │
│  4. Call OpenAI with function_call="auto"                       │
│     - Model chooses best function                               │
│     - Returns: function_call.name + arguments                   │
│                                                                 │
│  5. Parse function_call response                                │
│     - Extract: reasoning, arg                                   │
│     - Return Analysis object                                    │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
                  ┌────────────────────────┐
                  │  Return Analysis:      │
                  │  {                     │
                  │    reasoning: string,  │
                  │    action: string,     │
                  │    arg: string         │
                  │  }                     │
                  └──────────┬─────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                 AnalyzeTaskWork.conclude()                       │
│                                                                  │
│  1. Create analysis message with reasoning                       │
│  2. Add to model.addMessage(analysisMessage)                     │
│  3. Return: next() = ExecuteTaskWork(task, analysis)             │
└──────────────────────────────────────────────────────────────────┘
                             │
                             ▼
                    [ExecuteTaskWork added to queue]
```

### OpenAI Function Calling

#### Доступные инструменты (Functions)

```python
# Search Tool (по умолчанию)
{
  "name": "search",
  "description": "Search Google for short up to date searches for simple questions about public information news and people.",
  "parameters": {
    "type": "object",
    "properties": {
      "reasoning": {
        "type": "string",
        "description": "Reasoning is how the task will be accomplished with the current function. Detail your overall plan along with any concerns you have."
      },
      "arg": {
        "type": "string",
        "description": "The search query to execute."
      }
    },
    "required": ["reasoning", "arg"]
  }
}

# Code Tool (если включен пользователем)
{
  "name": "code",
  "description": "Should only be used to write code, refactor code, fix code bugs, and explain programming concepts.",
  "parameters": {
    "type": "object",
    "properties": {
      "reasoning": { ... },
      "arg": {
        "type": "string",
        "description": "Detailed description of the code to write."
      }
    },
    "required": ["reasoning", "arg"]
  }
}

# Reason Tool (если включен)
{
  "name": "reason",
  "description": "Reason about task via existing information or understanding. Make decisions / selections from options.",
  "parameters": { ... }
}

# Image Tool (если включен)
{
  "name": "image",
  "description": "Used to sketch, draw, or generate an image.",
  "parameters": {
    "properties": {
      "reasoning": { ... },
      "arg": {
        "type": "string",
        "description": "The input prompt to the image generator. This should be a detailed description of the image touching on image style, image focus, color, etc."
      }
    }
  }
}
```

### Детальный поток данных

#### Входные данные

```typescript
interface AnalyzeInput {
  goal: string;        // "Create a comprehensive report on Global Warming"
  task: string;        // "What are the main causes of Global Warming?"
  tool_names: string[];  // ["search"] or ["search", "code", "image"]
  model_settings: ModelSettings;
  language: string;    // "English"
}
```

#### Промпт (упрощенная версия)

```
You are a task re-prompting AI called AgentGPT.

High level objective: "{goal}"
Current task: "{task}"

Based on this information, use the best function to make progress or accomplish the task.
Select the correct function by being smart and efficient.

IMPORTANT: You MUST select a function to continue.
```

#### Обработка на Backend

```python
def analyze_task_agent(
    self,
    goal: str,
    task: str,
    tool_names: List[str],
    model_settings: ModelSettings,
    language: str,
) -> Analysis:
    # 1. Получить доступные инструменты
    tools = get_user_tools(tool_names, model_settings, language)
    # Пример: [SearchTool, CodeTool, ReasonTool]

    # 2. Преобразовать в OpenAI функции
    functions = [tool.to_openai_function() for tool in tools]
    # Каждый tool.to_openai_function() возвращает dict с name, description, parameters

    # 3. Создать LangChain цепочку
    chain = LLMChain(
        llm=self._create_llm(model_settings, streaming=False),
        prompt=analyze_task_prompt,
    )

    # 4. Вызвать с function calling
    response = chain.generate([{
        "goal": goal,
        "task": task,
        "language": language
    }], functions=functions, function_call="auto")

    # 5. Парсить ответ
    function_call = response.generations[0][0].message.additional_kwargs["function_call"]

    # 6. Извлечь reasoning и arg
    args = json.loads(function_call["arguments"])
    return Analysis(
        reasoning=args.get("reasoning", ""),
        action=function_call["name"],  # "search" | "code" | etc.
        arg=args.get("arg", "")
    )
```

#### Выходные данные

```typescript
interface Analysis {
  reasoning: string;  // "To find the causes of Global Warming, I need to search for recent scientific information on this topic."
  action: string;     // "search" | "code" | "reason" | "image"
  arg: string;        // "What are the main causes of Global Warming scientific research 2024"
}
```

### Пример выполнения

**Вход:**
```json
{
  "goal": "Create a comprehensive report on Global Warming",
  "task": "What are the main causes of Global Warming?",
  "tool_names": ["search", "code"],
  "language": "English"
}
```

**Доступные функции для LLM:**
```json
[
  {
    "name": "search",
    "description": "Search Google for information..."
  },
  {
    "name": "code",
    "description": "Write code..."
  }
]
```

**Промпт для LLM:**
```
You are a task re-prompting AI called AgentGPT.

High level objective: "Create a comprehensive report on Global Warming"
Current task: "What are the main causes of Global Warming?"

Select the best function to accomplish this task.
```

**Ответ LLM (function_call):**
```json
{
  "name": "search",
  "arguments": {
    "reasoning": "To answer the question about causes of Global Warming, I need to search for recent scientific information and research findings.",
    "arg": "What are the main causes of Global Warming according to recent scientific research?"
  }
}
```

**Выход (Analysis):**
```json
{
  "reasoning": "To answer the question about causes of Global Warming, I need to search for recent scientific information and research findings.",
  "action": "search",
  "arg": "What are the main causes of Global Warming according to recent scientific research?"
}
```

**Результат в UI:**
- Сообщение анализа с reasoning
- Задача переходит в статус "executing"

### Логика выбора инструмента

OpenAI автоматически выбирает инструмент на основе:

1. **Описания инструмента** - насколько description соответствует задаче
2. **Контекста задачи** - содержит ли задача ключевые слова
3. **Общей цели** - какой инструмент логичен в контексте goal

**Примеры:**

| Задача | Выбранный инструмент | Причина |
|--------|---------------------|---------|
| "What is the weather in Tokyo?" | `search` | Нужна актуальная информация |
| "Write a Python function to sort array" | `code` | Явный запрос на код |
| "Generate image of sunset" | `image` | Явный запрос на изображение |
| "Compare options A and B" | `reason` | Требуется логическое рассуждение |
| "What are the pros and cons?" | `search` → `reason` | Сначала поиск, потом анализ |

### Следующий шаг

`AnalyzeTaskWork.next()` возвращает `ExecuteTaskWork(task, analysis)`, который добавляется в очередь и выполняется следующим.

---
