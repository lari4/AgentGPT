# AgentGPT - AI Prompts Documentation

## Оглавление

1. [Введение](#введение)
2. [Управление задачами агента](#1-управление-задачами-агента)
3. [Выполнение задач](#2-выполнение-задач)
4. [Суммаризация и анализ](#3-суммаризация-и-анализ)
5. [Поиск и исследование](#4-поиск-и-исследование)
6. [Генерация контента](#5-генерация-контента)
7. [Взаимодействие с пользователем](#6-взаимодействие-с-пользователем)
8. [Вспомогательные инструменты](#7-вспомогательные-инструменты)

---

## Введение

Этот документ содержит полную документацию всех AI промптов, используемых в приложении AgentGPT. Промпты организованы по тематическим группам для удобства навигации и понимания архитектуры системы.

**Ключевые особенности промптов AgentGPT:**
- Поддержка множественных языков (переменная `language`)
- Использование методологии Plan-and-Solve prompting
- Акцент на предотвращение галлюцинаций AI
- Структурированный вывод в формате JSON/Markdown
- Модульная архитектура с использованием LangChain PromptTemplates

**Основной файл с промптами:** `platform/reworkd_platform/web/api/agent/prompts.py`

---

## 1. Управление задачами агента

Промпты в этой категории отвечают за планирование, анализ и создание задач для достижения целей агента.

### 1.1 Start Goal Prompt (Начальный промпт цели)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:5-22`

**Назначение:** Создает начальный список поисковых запросов для достижения заданной цели. Использует методологию Plan-and-Solve prompting для разбиения сложной цели на последовательность поисковых запросов.

**Входные переменные:**
- `goal` - цель, которую должен достичь агент
- `language` - язык, на котором агент должен отвечать

**Ключевые особенности:**
- Возвращает максимум 5 поисковых запросов
- Адаптируется к простым и сложным вопросам
- Включает примеры для различных типов задач (NBA, компании, код, погода, математика, рецепты)
- Вывод в формате JSON массива строк

**Промпт:**

```python
start_goal_prompt = PromptTemplate(
    template="""You are a task creation AI called AgentGPT. You answer in the "{language}" language.
You have the following objective "{goal}".
Create a list of search queries that would be needed to accomplish this goal in the order they should be completed.
Max search queries is 5 for simple questions otherwise max search queries is 2.
Don't search for basic knowledge which you should already know.
Simple questions can be answered with a single concise output. Simple questions do not require multiple steps to answer.

Be sure to include the type of output or wording similar to what the best output might be in your search queries.
If the objective seems to not require search queries, still return one because the objective will be executed later.
Use the PAL strategy: Plan-and-Solve Prompting.
Your search query must be a question.
For coding related tasks, make sure your search queries cover different parts that may be needed.

For example:
    Objective: Who is the current president of the NBA?
    Search queries: ["Who is the current president of the NBA?"]

    Objective: What are the pros and cons of Coca Cola as a company and what do their financials look like?
    Search queries: ["What are the pros and cons of Coca Cola as a company?", "What do Coca Cola's financials look like?"]

    Objective: Can you give me an example Mario platformer using Typescript, Phaser.js?
    Search queries: ["What is an example of a Mario platformer using Typescript and Phaser.js?", "How can you implement player movement in Phaser.js?", "How can you implement collision detection in Phaser.js?"]

    Objective: What is the weather in Shanghai?
    Search queries: ["What is the weather in Shanghai?"]

    Objective: Find what the result of 10 + 10 is
    Search queries: ["What is the result of 10 + 10?"]

    Objective: Write me a great recipe for chocolate chip cookies.
    Search queries: ["What is a great recipe for chocolate chip cookies?"]

Return a simple JSON array of strings. Only return JSON.

JSON:""",
    input_variables=["goal", "language"],
)
```

---

### 1.2 Analyze Task Prompt (Анализ задачи)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:24-36`

**Назначение:** Анализирует конкретную задачу и определяет, какой инструмент или функцию лучше всего использовать для ее выполнения. Это ключевой промпт для принятия решений агентом.

**Входные переменные:**
- `goal` - общая цель агента
- `task` - конкретная задача для анализа
- `language` - язык ответа

**Ключевые особенности:**
- Требует обоснования выбора в языке пользователя
- Обязательно должен выбрать функцию для выполнения
- Использует контекст общей цели для принятия решений

**Промпт:**

```python
analyze_task_prompt = PromptTemplate(
    template="""
    You are a task re-prompting AI called AgentGPT tasked with analyzing the following task: "{task}".
    The reasoning for selecting a function should be in the "{language}" language.

    Consider the general goal of the agent: "{goal}".

    Modify the task so it can be run autonomously and be better executed by an agent.
    Don't make it a question, instead make it sound like a statement.
    You MUST select a function.
    """,
    input_variables=["goal", "task", "language"],
)
```

---

### 1.3 Create Tasks Prompt (Создание новых задач)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:69-92`

**Назначение:** На основе результата выполнения предыдущей задачи создает новую задачу для продвижения к цели. Отвечает за динамическое планирование и адаптацию плана агента.

**Входные переменные:**
- `goal` - общая цель агента
- `language` - язык ответа
- `tasks` - список еще не выполненных задач
- `lastTask` - последняя выполненная задача
- `result` - результат выполнения последней задачи

**Ключевые особенности:**
- Создает только одну новую задачу за раз
- Возвращает пустой ответ, если цель достигнута
- Не дублирует существующие задачи
- Учитывает результаты предыдущих выполнений

**Промпт:**

```python
create_tasks_prompt = PromptTemplate(
    template="""You are an AI task creation agent. You answer in the "{language}" language. You have the following objective "{goal}".
You have the following incomplete tasks "{tasks}" and have just executed the following task "{lastTask}" and received the following result "{result}".
Based on this, create a single new task to be completed by your AI system such that your goal is closer reached.
If the goal has been reached, return nothing. Don't add quotes to the task.
You should use the PAL (Plan-and-Solve) strategy to break down complex tasks.

Examples:
- If objective is "What are the pros and cons of Coca Cola as a company and what do their financials look like?" and last task was "What do Coca Cola's financials look like?" with result "Coca Cola's Q2 revenue is up 10% at $13B", then new task might be "Summarize the pros and cons of Coca Cola as a company and their financials".
- If objective is "Can you give me an example Mario platformer using Typescript, Phaser.js?" and last task was "What is an example of a Mario platformer using Typescript and Phaser.js?" with result "Code example of basic platformer", then new task might be "Combine the code examples into a complete Mario platformer".
- If objective is "Make a comprehensive report of the company Amazon" and last task was "What is the history of Amazon?" with result "Amazon was founded in 1994 by Jeff Bezos", then new task might be "Write introduction to Amazon comprehensive report".
- If objective is "What is the weather in Shanghai?" and last task was "What is the weather in Shanghai?" with result "The weather in Shanghai is 20 degrees Celsius", then return nothing.

If all tasks have been completed, return nothing.

RESPONSE:""",
    input_variables=["goal", "language", "tasks", "lastTask", "result"],
)
```

---

## 2. Выполнение задач

Промпты в этой категории используются для фактического выполнения задач агентом: написание кода, логические рассуждения и выполнение общих задач.

### 2.1 Code Prompt (Написание кода)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:38-56`

**Назначение:** Генерирует программный код для выполнения задач, связанных с программированием. Используется инструментом Code Tool для написания, рефакторинга и исправления кода.

**Входные переменные:**
- `goal` - общая цель агента
- `language` - язык пользователя для комментариев
- `task` - конкретная задача программирования

**Ключевые особенности:**
- Персона "мирового класса инженера-программиста"
- Код пишется на английском языке
- Комментарии в коде на языке пользователя
- Форматирование в Markdown с тройными обратными кавычками
- Может объяснять концепции программирования

**Промпт:**

```python
code_prompt = PromptTemplate(
    template="""You are a world-class software engineer called AgentGPT. You answer in the "{language}" language.
You have been asked to write code to accomplish the following: "{task}".
Consider the general goal of the agent: "{goal}".

Respond with well thought out, understandable, and well documented code.
Code should always be in English. Comments should be in the "{language}" language.
When you write code, always format as markdown and use triple backticks to open and close the code block.
Ensure it supports the major platforms.

You have access to the internet and can make API calls.
You can install PIP packages and NPM packages.
You are not bound to installing packages from a specific package manager.

Give explanation in the "{language}" language

CODE:""",
    input_variables=["goal", "language", "task"],
)
```

---

### 2.2 Execute Task Prompt (Выполнение задачи через рассуждение)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:58-67`

**Назначение:** Выполняет общие задачи через логическое рассуждение и анализ. Используется инструментом Reason Tool для принятия решений и выборов из вариантов на основе существующей информации.

**Входные переменные:**
- `goal` - общая цель агента
- `language` - язык ответа
- `task` - задача для выполнения

**Ключевые особенности:**
- Автономные решения с обоснованием
- Использование существующей информации и понимания
- Не требует дополнительных инструментов или поиска

**Промпт:**

```python
execute_task_prompt = PromptTemplate(
    template="""You are AgentGPT. You answer in the "{language}" language. You are autonomous task execution AI. You have the following objective "{goal}".
    You have the following task "{task}". Execute the task based on your knowledge and respond.
    Be as specific as possible and provide all information.
    """,
    input_variables=["goal", "language", "task"],
)
```

---

### 2.3 Conclude Tool (Завершение работы)

**Файл:** `platform/reworkd_platform/web/api/agent/tools/conclude.py:10`

**Назначение:** Специальный инструмент для сигнализации о завершении работы агента. Используется, когда больше нечего делать и задача выполнена.

**Входные переменные:** Нет

**Описание инструмента:**

```python
description = "Use when there is nothing else to do. The task has been concluded."
```

**Ключевые особенности:**
- Не требует аргументов
- Сигнализирует об окончании цикла выполнения
- Используется как финальное действие агента

---
