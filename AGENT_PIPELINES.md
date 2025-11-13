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

## Пайплайн 3: EXECUTE - Выполнение задачи

### Назначение

Выполняет задачу используя выбранный инструмент (search, code, reason, image). Это основной рабочий пайплайн, где происходит фактическое получение результатов. Поддерживает потоковую передачу данных для real-time обновления UI.

### Компоненты

**Frontend:** `next/src/services/agent/agent-work/execute-task-work.ts`
**Backend Endpoint:** `POST /api/agent/execute` (Server-Sent Events)
**Backend Handler:** `platform/reworkd_platform/web/api/agent/agent_service/open_ai_agent_service.py:execute_task_agent()`
**Промпты:** Зависит от инструмента (`code_prompt`, `execute_task_prompt`, `summarize_with_sources_prompt`)

### Диаграмма общего потока

```
┌──────────────────────────────────────────────────────────────────┐
│                   ExecuteTaskWork.run()                          │
└─────────────────────────────┬────────────────────────────────────┘
                              │
                              ▼
          ┌────────────────────────────────────────┐
          │  Create execution message              │
          │  - status: "completed"                 │
          │  - info: "Loading..."                  │
          └──────────────┬─────────────────────────┘
                         │
                         ▼
    ┌──────────────────────────────────────────────────────┐
    │  api.executeTask() - STREAMING                       │
    │                                                       │
    │  HTTP POST /api/agent/execute                         │
    │  Body: {                                              │
    │    goal: string,                                      │
    │    task: string,                                      │
    │    analysis: { action, arg, reasoning },              │
    │    model_settings                                     │
    │  }                                                    │
    │                                                       │
    │  Response: Server-Sent Events (SSE)                   │
    │  - Stream chunks of text                              │
    └──────────────┬────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│             Backend: execute_task_agent()                       │
│                                                                 │
│  1. Determine tool from analysis.action                         │
│  2. Instantiate tool (SearchTool, CodeTool, etc.)               │
│  3. Call tool.call(goal, task, arg, ...)                        │
│  4. Stream response back to frontend                            │
└────────────┬────────────────────────────────────────────────────┘
             │
             ├─────────┬─────────┬─────────┬─────────┐
             │         │         │         │         │
             ▼         ▼         ▼         ▼         ▼
      ┌─────────┐ ┌──────┐ ┌────────┐ ┌───────┐ ┌──────┐
      │ Search  │ │ Code │ │ Reason │ │ Image │ │ SID  │
      │  Tool   │ │ Tool │ │  Tool  │ │ Tool  │ │ Tool │
      └────┬────┘ └───┬──┘ └───┬────┘ └───┬───┘ └───┬──┘
           │          │        │          │         │
           └──────────┴────────┴──────────┴─────────┘
                              │
                              ▼
                ┌──────────────────────────┐
                │  Stream result chunks     │
                │  back to frontend         │
                └─────────────┬─────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                 Frontend: Process stream                         │
│                                                                  │
│  For each chunk:                                                 │
│    - Append to message.info                                      │
│    - Update UI in real-time                                      │
│                                                                  │
│  On stream complete:                                             │
│    - Set task.result = complete text                             │
│    - Mark task status = "completed"                              │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                 ExecuteTaskWork.conclude()                       │
│                                                                  │
│  Return: next() = undefined (not chaining to CREATE)             │
└──────────────────────────────────────────────────────────────────┘
```

### Выполнение по типам инструментов

#### 3.1 Search Tool - Поиск в Google

**Поток данных:**

```
User Task: "What are the main causes of Global Warming?"
    ↓
Analysis.arg: "What are the main causes of Global Warming scientific research 2024"
    ↓
┌─────────────────────────────────────────────────────────┐
│  1. SearchTool.call(goal, task, arg)                    │
│                                                          │
│  2. Call Serper API                                      │
│     - POST https://google.serper.dev/search              │
│     - Body: { q: arg }                                   │
│                                                          │
│  3. Extract snippets from response:                      │
│     - answerBox (if exists)                              │
│     - Top 5 organic results                              │
│     - Format: "URL: ...\nContent: ..."                   │
│                                                          │
│  4. Build context string from snippets                   │
│                                                          │
│  5. Use summarize_with_sources_prompt:                   │
│     - LLM: Summarize snippets                            │
│     - Add in-line citations                              │
│     - Stream response                                    │
└─────────────────────────────────────────────────────────┘
```

**Промпт (summarize_with_sources_prompt):**
```
You have access to the following pages from a google search: "{snippets}".
Answer the query: "{query}".

Return a detailed response formatted in markdown with in-line links.
Cite your sources.
Do not make anything up! Only use provided information.

If no clear answer, say "I'm sorry I couldn't find an answer to that question."
```

**Пример вывода:**
```markdown
The main causes of Global Warming include:

1. **Greenhouse Gas Emissions** - CO2 and methane from fossil fuels ([source](https://...))
2. **Deforestation** - Reduces CO2 absorption ([source](https://...))
3. **Industrial Processes** - Release of various pollutants ([source](https://...))

Recent studies show that human activities account for 95% of warming ([source](https://...)).
```

---

#### 3.2 Code Tool - Написание кода

**Поток данных:**

```
User Task: "Write a Python function to calculate Fibonacci numbers"
    ↓
Analysis.arg: "Python function to calculate Fibonacci numbers using recursion and memoization"
    ↓
┌─────────────────────────────────────────────────────────┐
│  1. CodeTool.call(goal, task, arg)                      │
│                                                          │
│  2. Use code_prompt template:                            │
│     - Persona: "world-class software engineer"           │
│     - Goal: {goal}                                       │
│     - Task: {arg}                                        │
│     - Language: {language}                               │
│                                                          │
│  3. Call OpenAI with streaming=True                      │
│                                                          │
│  4. Stream code response                                 │
│     - Code in English                                    │
│     - Comments in user's language                        │
│     - Markdown formatted with triple backticks           │
└─────────────────────────────────────────────────────────┘
```

**Промпт (code_prompt):**
```
You are a world-class software engineer called AgentGPT.
You answer in the "{language}" language.

High level goal: {goal}
Write code to accomplish: {task}

Respond with well thought out, understandable, and well documented code.
Code in English, comments in "{language}".
Use markdown with triple backticks.
Ensure cross-platform support.
```

**Пример вывода:**
````markdown
Here's a Python function to calculate Fibonacci numbers with memoization:

```python
def fibonacci(n, memo={}):
    """
    Calculate the nth Fibonacci number using memoization.

    Args:
        n (int): The position in Fibonacci sequence
        memo (dict): Cache for previously calculated values

    Returns:
        int: The nth Fibonacci number
    """
    if n in memo:
        return memo[n]

    if n <= 1:
        return n

    memo[n] = fibonacci(n-1, memo) + fibonacci(n-2, memo)
    return memo[n]

# Example usage
print(fibonacci(10))  # Output: 55
```

This implementation uses memoization to avoid redundant calculations...
````

---

#### 3.3 Reason Tool - Логическое рассуждение

**Поток данных:**

```
User Task: "Compare React and Vue.js for a startup project"
    ↓
Analysis.arg: "Compare React and Vue.js advantages and disadvantages for startup"
    ↓
┌─────────────────────────────────────────────────────────┐
│  1. ReasonTool.call(goal, task, arg)                    │
│                                                          │
│  2. Use execute_task_prompt template:                    │
│     - Goal: {goal}                                       │
│     - Task: {arg}                                        │
│     - Language: {language}                               │
│                                                          │
│  3. Call OpenAI with streaming=True                      │
│     - Model uses internal knowledge                      │
│     - No external tools/APIs                             │
│                                                          │
│  4. Stream reasoning response                            │
└─────────────────────────────────────────────────────────┘
```

**Промпт (execute_task_prompt):**
```
You are AgentGPT. You answer in the "{language}" language.
You are autonomous task execution AI.

You have the following objective: {goal}
You have the following task: {task}

Execute the task based on your knowledge and respond.
Be as specific as possible and provide all information.
```

**Пример вывода:**
```markdown
**Comparing React vs Vue.js for a Startup:**

**React:**
Pros:
- Larger ecosystem and community
- Better for large-scale applications
- More job opportunities for hiring
- Backed by Facebook/Meta

Cons:
- Steeper learning curve
- More boilerplate code
- Decision fatigue (many ways to do things)

**Vue.js:**
Pros:
- Easier to learn and quick to start
- Better documentation
- Less code for same functionality
- Great for small to medium projects

Cons:
- Smaller ecosystem
- Fewer developers available
- Less corporate backing

**Recommendation for Startups:**
Vue.js is better for MVPs and quick prototyping. React is better if you need to scale quickly or hire easily.
```

---

#### 3.4 Image Tool - Генерация изображений

**Поток данных:**

```
User Task: "Generate an image of a futuristic city"
    ↓
Analysis.arg: "A futuristic city with flying cars, neon lights, cyberpunk style, detailed architecture, night scene"
    ↓
┌─────────────────────────────────────────────────────────┐
│  1. ImageTool.call(goal, task, arg)                     │
│                                                          │
│  2. Call DALL-E API                                      │
│     - Endpoint: /v1/images/generations                   │
│     - Prompt: {arg}                                      │
│     - Size: 512x512                                      │
│                                                          │
│  3. Receive image URL                                    │
│                                                          │
│  4. Return markdown with image                           │
│     - ![Image]({url})                                    │
└─────────────────────────────────────────────────────────┘
```

**Пример вывода:**
```markdown
![Generated futuristic city](https://oaidalleapiprodscus.blob.core.windows.net/...)

I've generated an image of a futuristic city with cyberpunk aesthetics, featuring flying cars and neon-lit architecture.
```

---

### Потоковая передача (Server-Sent Events)

#### Backend Implementation

```python
async def execute_task_agent(
    self,
    goal: str,
    task: str,
    analysis: Analysis,
    model_settings: ModelSettings,
    language: str
) -> AsyncIterator[str]:
    # 1. Получить инструмент
    tool = get_tool_from_analysis(analysis, model_settings, language)

    # 2. Вызвать инструмент (streaming)
    async for chunk in tool.call(goal, task, analysis.arg):
        yield chunk  # Отправить chunk клиенту
```

#### Frontend Stream Processing

```typescript
async run() {
  const stream = this.api.executeTask(
    this.model.goal,
    this.task.value,
    this.analysis
  );

  let fullText = "";

  for await (const chunk of stream) {
    fullText += chunk;
    this.executionMessage.info = fullText;  // Real-time update
  }

  this.task.result = fullText;
  this.task.status = "completed";
}
```

### Обработка ошибок

```typescript
// Retryable errors
- OpenAI rate limits (429)
- Network timeouts
- Service temporarily unavailable (503)
  → Retry after 2 seconds

// Non-retryable errors
- Invalid API key (401)
- Quota exceeded (402)
- Model not found (404)
  → Stop agent immediately
```

### Следующий шаг

`ExecuteTaskWork.next()` возвращает `undefined`. Основной цикл автоматически берет следующую задачу из очереди и создает для нее `AnalyzeTaskWork`.

**Примечание:** В коде существует `CreateTaskWork`, но он **не** автоматически вызывается после Execute. Это означает, что новые задачи в текущей реализации не создаются динамически на основе результатов.

---

## Пайплайн 4: CREATE - Создание новых задач

### Назначение

Создает новую задачу на основе результата выполнения предыдущей задачи. В текущей реализации **не используется автоматически**, но код существует для возможного использования.

### Компоненты

**Frontend:** `next/src/services/agent/agent-work/create-task-work.ts`
**Backend Endpoint:** `POST /api/agent/create`
**Backend Handler:** `create_tasks_agent()`
**Промпт:** `create_tasks_prompt`

### Краткий поток

```
Результат задачи → Анализ текущего прогресса → Создание 1 новой задачи (или ничего)
```

**Промпт:**
```
You have objective: {goal}
Incomplete tasks: {tasks}
Last completed: {lastTask}
Result: {result}

Create a single new task to progress toward the goal.
If goal reached, return nothing.
```

**Вход:** `{goal, tasks, lastTask, result, completed_tasks}`
**Выход:** `{newTasks: [string]}` (0 or 1 task)

---

## Пайплайн 5: SUMMARIZE - Суммаризация результатов

### Назначение

Объединяет все результаты выполненных задач в единый связный документ. Вызывается **вручную пользователем**, не автоматически.

### Компоненты

**Frontend:** `next/src/services/agent/agent-work/summarize-work.ts`
**Backend Endpoint:** `POST /api/agent/summarize` (streaming)
**Backend Handler:** `summarize_task_agent()`
**Промпт:** `summarize_prompt`

### Диаграмма потока

```
┌────────────────────────────────────────────────┐
│  User clicks "Summarize" button               │
└──────────────────┬─────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────────┐
│  Collect all completed task.result values      │
│  - task1.result                                │
│  - task2.result                                │
│  - task3.result                                │
│  ...                                           │
└──────────────────┬─────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────────┐
│  api.summarize(goal, results)                  │
│  - Streaming endpoint                          │
│  - Model: gpt-3.5-turbo-16k                    │
│  - Max tokens: 8000                            │
│  - Truncate results to 7000 tokens             │
└──────────────────┬─────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────────┐
│  Backend: summarize_task_agent()               │
│                                                │
│  Prompt: "Combine this text into cohesive     │
│           document: {text}"                    │
│                                                │
│  Stream markdown summary                       │
└──────────────────┬─────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────────┐
│  Frontend: Display streamed summary            │
│  - Real-time markdown rendering                │
│  - Final summary shown to user                 │
└────────────────────────────────────────────────┘
```

**Ключевые особенности:**
- Модель: `gpt-3.5-turbo-16k` (поддержка длинных контекстов)
- Токенизация: Truncate на 7000 токенов
- Форматирование: Markdown
- Запрет галлюцинаций: "Do not make anything up"

**Пример вывода:**
```markdown
# Comprehensive Report on Global Warming

## Introduction
Global warming is caused primarily by greenhouse gas emissions...

## Main Causes
1. Fossil fuel combustion...
2. Deforestation...

## Effects
Climate change impacts include...

## Mitigation Strategies
...
```

---

## Пайплайн 6: CHAT - Интерактивное общение

### Назначение

Позволяет пользователю задавать вопросы о результатах выполненных задач. Использует все `task.result` как контекст для ответов.

### Компоненты

**Frontend:** `next/src/services/agent/agent-work/chat-work.ts`
**Backend Endpoint:** `POST /api/agent/chat` (streaming)
**Backend Handler:** `chat()`
**Промпт:** `chat_prompt`

### Диаграмма потока

```
┌────────────────────────────────────────────────┐
│  User sends message in chat                    │
│  "What were the main findings about X?"        │
└──────────────────┬─────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────────┐
│  Collect all task results as context           │
│  results = [task1.result, task2.result, ...]   │
└──────────────────┬─────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────────┐
│  api.chat(message, results)                    │
│  - Streaming endpoint                          │
│  - Model: gpt-3.5-turbo-16k                    │
└──────────────────┬─────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────────┐
│  Backend: Build chat conversation              │
│                                                │
│  Messages:                                     │
│  1. SystemMessage(chat_prompt)                 │
│  2. HumanMessage(result1)                      │
│  3. HumanMessage(result2)                      │
│  ...                                           │
│  N. HumanMessage(user_message)                 │
│                                                │
│  Stream response                               │
└──────────────────┬─────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────────┐
│  Frontend: Display response                    │
│  - Real-time streaming                         │
│  - Chat UI with message history                │
└────────────────────────────────────────────────┘
```

**Системный промпт:**
```
You are a helpful AI Assistant called AgentGPT.
Provide responses based on conversation history.
Use ONLY the information provided.
Do not make anything up.
If no information available, say "I do not have any information on this".
```

**Пример:**
```
User: "What were the main causes of Global Warming mentioned?"

AI Response: "Based on the information gathered, the main causes mentioned were:
1. Greenhouse gas emissions from fossil fuels
2. Deforestation
3. Industrial processes
These findings were from multiple sources cited in the research."
```

---

## Пути выполнения

### Path 1: Standard Execution (Стандартное выполнение)

Наиболее типичный сценарий использования агента.

```
User enters goal: "Create a comprehensive report on AI trends in 2024"
         │
         ▼
    ┌────────┐
    │ START  │ Create 5 initial tasks
    └────┬───┘
         │
         ▼
    ┌─────────┐
    │ ANALYZE │ Task 1: "Search for AI trends 2024"
    └────┬────┘   → Selected tool: search
         │
         ▼
    ┌─────────┐
    │ EXECUTE │ Search Google, get results, summarize
    └────┬────┘   Result: "AI trends include LLMs, GPT-4, ..."
         │
         ▼
    ┌─────────┐
    │ ANALYZE │ Task 2: "Search for major AI companies"
    └────┬────┘   → Selected tool: search
         │
         ▼
    ┌─────────┐
    │ EXECUTE │ Search and summarize
    └────┬────┘
         │
         ▼
        ...
         │
         ▼
    All tasks completed
         │
         ▼
    Agent stops
```

**Workflow:**
1. START creates N tasks (1-5)
2. For each task: ANALYZE → EXECUTE
3. Loop until all tasks completed
4. Stop

---

### Path 2: With Summarization (С суммаризацией)

Пользователь запрашивает финальный отчет после выполнения всех задач.

```
Standard Execution (Path 1)
         │
         ▼
    All tasks completed
         │
         ▼
    ┌────────────┐
    │ User clicks│
    │ Summarize  │
    └─────┬──────┘
          │
          ▼
    ┌───────────┐
    │ SUMMARIZE │ Combine all task results
    └─────┬─────┘ Generate cohesive markdown report
          │
          ▼
    Display final report to user
```

**Use cases:**
- Research reports
- Comprehensive analyses
- Data aggregation tasks

---

### Path 3: With Chat Interaction (С чатом)

Пользователь задает вопросы о результатах после (или во время) выполнения.

```
Standard Execution
         │
         ▼
    Some tasks completed
         │
         ▼
    ┌────────────┐
    │ User sends │
    │  message   │
    └─────┬──────┘
          │
          ▼
    ┌──────┐
    │ CHAT │ Answer based on completed task results
    └───┬──┘
        │
        ▼
    Display answer
        │
        ▼
    ┌────────────┐
    │ User sends │
    │another msg │
    └─────┬──────┘
          │
          ▼
    ┌──────┐
    │ CHAT │ Continue conversation
    └──────┘
```

**Use cases:**
- Clarification questions
- Follow-up queries
- Interactive exploration

---

### Path 4: Multi-Tool Execution (Множественные инструменты)

Агент использует разные инструменты для разных задач.

```
Goal: "Analyze tech trends and create a visualization"
         │
         ▼
    ┌────────┐
    │ START  │ Tasks:
    └────┬───┘ - "Search for tech trends"
         │    - "Create summary of findings"
         │    - "Generate visualization code"
         │    - "Draw chart image"
         ▼
    ┌─────────┐
    │ ANALYZE │ Task 1 → Tool: search
    └────┬────┘
         ▼
    ┌─────────┐
    │ EXECUTE │ SearchTool → Market data
    └────┬────┘
         ▼
    ┌─────────┐
    │ ANALYZE │ Task 2 → Tool: reason
    └────┬────┘
         ▼
    ┌─────────┐
    │ EXECUTE │ ReasonTool → Analysis
    └────┬────┘
         ▼
    ┌─────────┐
    │ ANALYZE │ Task 3 → Tool: code
    └────┬────┘
         ▼
    ┌─────────┐
    │ EXECUTE │ CodeTool → Python chart code
    └────┬────┘
         ▼
    ┌─────────┐
    │ ANALYZE │ Task 4 → Tool: image
    └────┬────┘
         ▼
    ┌─────────┐
    │ EXECUTE │ ImageTool → Generate chart
    └────┬────┘
         ▼
    Complete
```

---

## Структуры данных

### AgentRunModel

```typescript
interface AgentRunModel {
  id: string;                    // Unique run ID
  goal: string;                  // User's high-level objective
  lifecycle: AgentLifecycle;     // Current state
  tasks: Task[];                 // All tasks (pending + completed)
}

type AgentLifecycle =
  | "offline"   // Not started
  | "running"   // Actively executing
  | "pausing"   // Gracefully stopping
  | "paused"    // Paused state
  | "stopped";  // Fully stopped
```

### Task

```typescript
interface Task {
  id: string;                    // Unique task ID
  type: "task";                  // Type discriminator
  value: string;                 // Task description/query
  status: TaskStatus;            // Current status
  result: string;                // Execution result (empty until executed)
}

type TaskStatus =
  | "started"     // Created but not yet executing
  | "executing"   // Currently being analyzed/executed
  | "completed";  // Finished execution
```

### Analysis

```typescript
interface Analysis {
  reasoning: string;             // Why this tool was chosen
  action: ToolType;              // Which tool to use
  arg: string;                   // Argument for the tool
}

type ToolType =
  | "search"      // Google search
  | "code"        // Code generation
  | "reason"      // Logical reasoning
  | "image"       // Image generation
  | "wikipedia"   // Wikipedia search
  | "sid";        // Personal data search
```

### ModelSettings

```python
@dataclass
class ModelSettings:
    model: str                    # "gpt-3.5-turbo" | "gpt-4" | etc.
    temperature: float            # 0.0 - 1.0, default 0.9
    max_tokens: int               # Default 500
    language: str                 # "English" | "Russian" | etc.
    custom_api_key: Optional[str] # User's custom OpenAI key
```

### Message (UI)

```typescript
interface Message {
  type: MessageType;
  value: string;         // Display text
  status?: MessageStatus;
  info?: string;         // Additional info (e.g., streaming result)
}

type MessageType =
  | "goal"          // Initial goal message
  | "thinking"      // Agent is processing
  | "task"          // Task created
  | "action"        // Tool selected (analysis)
  | "system";       // System message

type MessageStatus =
  | "started"
  | "completed"
  | "failed";
```

---

## Обработка ошибок

### Retryable Errors

```typescript
const RETRYABLE_ERRORS = [
  { status: 429, name: "RateLimitError" },      // OpenAI rate limit
  { status: 503, name: "ServiceUnavailable" },  // Temporary outage
  { name: "NetworkError" },                     // Connection issues
  { name: "TimeoutError" },                     // Request timeout
];

// Retry logic:
- Wait 2 seconds
- Retry same work item
- Max 3 retries
- Then mark as failed
```

### Non-Retryable Errors

```typescript
const FATAL_ERRORS = [
  { status: 401, name: "AuthenticationError" }, // Invalid API key
  { status: 402, name: "QuotaExceeded" },       // No credits
  { status: 404, name: "ModelNotFound" },       // Invalid model
  { name: "ValidationError" },                  // Invalid input
];

// Action: Stop agent immediately
```

### Error Flow

```
Work.run() throws error
         │
         ▼
    Is retryable?
    ┌────┴────┐
    │         │
   YES       NO
    │         │
    ▼         ▼
work.onError()  Stop agent
    │           Show error
    │
    ▼
  Return true?
    │
    ▼
  Wait 2s
    │
    ▼
  Retry work
```

---

## Заключение

AgentGPT использует элегантную модульную архитектуру пайплайнов:

**Основные принципы:**
1. **Разделение ответственности** - каждый пайплайн имеет четкую задачу
2. **Потоковая передача** - real-time обновления для лучшего UX
3. **Динамический выбор инструментов** - OpenAI автоматически выбирает лучший tool
4. **Расширяемость** - легко добавить новые инструменты и пайплайны
5. **Fault tolerance** - автоматические retry для временных ошибок

**Жизненный цикл агента:**
```
Goal → START (create tasks) → [ANALYZE → EXECUTE] × N → Stop
                                   ↑_____↓
                              (loop for each task)

Optional branches:
- SUMMARIZE (user-triggered)
- CHAT (user-triggered)
- CREATE (not currently used)
```

**Ключевые файлы:**
- **Orchestration**: `next/src/services/agent/autonomous-agent.ts`
- **Pipelines**: `next/src/services/agent/agent-work/*.ts`
- **Backend**: `platform/reworkd_platform/web/api/agent/agent_service/`
- **Prompts**: `platform/reworkd_platform/web/api/agent/prompts.py`
- **Tools**: `platform/reworkd_platform/web/api/agent/tools/`

Эта архитектура позволяет AgentGPT эффективно решать сложные многошаговые задачи, автоматически разбивая их на подзадачи и используя подходящие инструменты для каждой.

---

**Автор документации:** AgentGPT Documentation Bot
**Дата создания:** 2025
**Версия:** 1.0
**Связанные документы:** PROMPTS_DOCUMENTATION.md
