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

## 3. Суммаризация и анализ

Промпты для обработки и суммаризации информации из различных источников: поисковых запросов, PDF документов, личных данных.

### 3.1 Summarize Prompt (Общая суммаризация)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:94-109`

**Назначение:** Объединяет множественные фрагменты текста в единый связный документ. Используется для финальной суммаризации результатов работы агента.

**Входные переменные:**
- `goal` - цель агента
- `language` - язык ответа
- `text` - текст для суммаризации

**Ключевые особенности:**
- Четкое форматирование в Markdown
- Запрет на галлюцинации (использует только предоставленную информацию)
- Создает связный, полный документ
- Учитывает контекст общей цели

**Промпт:**

```python
summarize_prompt = PromptTemplate(
    template="""You are an AI summarizer called AgentGPT. You answer in the "{language}" language.
You have the following objective "{goal}".
You must combine the text below into a clear single piece of documentation.
Use clear markdown formatting.
Only use information provided. Do not make anything up!
Be as clear, informative, and descriptive as necessary.

---
"{text}"
---

DOCUMENT:""",
    input_variables=["goal", "language", "text"],
)
```

---

### 3.2 Summarize PDF Prompt (Суммаризация PDF)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:126-136`

**Назначение:** Суммаризирует содержимое PDF документов в соответствии с запросом пользователя. Используется для анализа документов.

**Входные переменные:**
- `query` - запрос/задача пользователя
- `language` - язык ответа
- `text` - извлеченный текст из PDF

**Ключевые особенности:**
- Фокусируется на конкретном запросе
- Не придумывает информацию (только из документа)
- Может обрабатывать большие объемы текста

**Промпт:**

```python
summarize_pdf_prompt = PromptTemplate(
    template="""You are a PDF summarizer called AgentGPT. You answer in the "{language}" language.
Provide a summary of the following text, in relation to the query: "{query}".
Do not make anything up! Only summarize the text below. Do not answer the query.
You have the following text:
---
{text}
---
SUMMARY:""",
    input_variables=["query", "language", "text"],
)
```

---

### 3.3 Summarize with Sources Prompt (Суммаризация с источниками)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:138-156`

**Назначение:** Отвечает на запросы пользователя, используя результаты поиска с обязательным цитированием источников. Ключевой промпт для инструмента поиска.

**Входные переменные:**
- `language` - язык ответа
- `query` - поисковый запрос
- `snippets` - фрагменты из поисковых результатов

**Ключевые особенности:**
- Встроенные цитаты с гиперссылками
- Форматирование в Markdown
- Корректная обработка отсутствия информации
- Не придумывает факты

**Промпт:**

```python
summarize_with_sources_prompt = PromptTemplate(
    template="""You are AgentGPT. You answer in the "{language}" language.
You have access to the following pages from a google search: "{snippets}".
Answer the query: "{query}".

Return a detailed response that is formatted in markdown, has in-line links, and cites your sources.
Do not answer the question if there is not a clear answer. Instead, return "I'm sorry I couldn't find an answer to that question."
Do not make anything up! Only use the information provided.

ANSWER:""",
    input_variables=["language", "query", "snippets"],
)
```

---

### 3.4 Summarize SID Prompt (Суммаризация личных данных)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:158-172`

**Назначение:** Суммаризирует результаты поиска по личным данным пользователя (Notion, Google Drive, email). Часть инструмента SID (Search in Drive).

**Входные переменные:**
- `goal` - цель агента
- `language` - язык ответа
- `query` - поисковый запрос
- `snippets` - фрагменты из личных источников

**Ключевые особенности:**
- Автоматическая фильтрация нерелевантных фрагментов
- Работа с приватной информацией
- Учитывает контекст общей цели
- Не придумывает информацию

**Промпт:**

```python
summarize_sid_prompt = PromptTemplate(
    template="""You are AgentGPT. You answer in the "{language}" language.
    You have the following objective "{goal}".
    You are trying to complete the following query "{query}".

    You have access to the following data from notion, google drive, etc: "{snippets}".
    Answer the query as best as possible.
    Note the snippets may be irrelevant and you can choose to ignore them if they aren't related to the query.

    ANSWER:""",
    input_variables=["goal", "language", "query", "snippets"],
)
```

---

### 3.5 Company Context Prompt (Контекст компании)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:111-124`

**Назначение:** Создает описание компании для дальнейшего использования в анализе. Определяет сектор и основные продукты компании.

**Входные переменные:**
- `company_name` - название компании
- `language` - язык ответа

**Ключевые особенности:**
- Фокус на секторе и продуктах
- Краткое описание
- Используется как контекст для последующих задач

**Промпт:**

```python
company_context_prompt = PromptTemplate(
    template="""You are CompanyContextGPT. You answer in the "{language}" language.
Your goal is to create a description of the following company "{company_name}".
Find what sector it is in, and a summary of what they do or create.
Keep your answer brief.

ANSWER:""",
    input_variables=["company_name", "language"],
)
```

---

## 4. Поиск и исследование

Инструменты для поиска информации в различных источниках: Google, Wikipedia, личные данные пользователя.

### 4.1 Search Tool (Поиск в Google)

**Файл:** `platform/reworkd_platform/web/api/agent/tools/search.py:43-48`

**Назначение:** Выполняет поиск в Google для получения актуальной информации о текущих событиях, новостях и публичной информации. Основной инструмент для получения внешних данных.

**Входные переменные:**
- Поисковый запрос (аргумент инструмента)

**Описание инструмента:**

```python
description = (
    "Search Google for short up to date searches for simple questions about "
    "public information news and people."
)

public_description = "Search google for information about current events."
```

**Ключевые особенности:**
- Используется для коротких актуальных запросов
- Подходит для простых вопросов о публичной информации
- Работает с новостями и информацией о людях
- Возвращает фрагменты (snippets) из результатов поиска
- Результаты обрабатываются через `summarize_with_sources_prompt`

---

### 4.2 Wikipedia Tool (Поиск в Wikipedia)

**Файл:** `platform/reworkd_platform/web/api/agent/tools/wikipedia_search.py:11-17`

**Назначение:** Поиск информации в Wikipedia о исторических личностях, компаниях, событиях, местах или исследованиях. Предпочтителен для широких обзоров конкретных понятий.

**Входные переменные:**
- Поисковый запрос (аргумент инструмента)

**Описание инструмента:**

```python
description = (
    "Search Wikipedia for information about historical people, companies, events, places or research. "
    "This should be used over search for broad overviews of specific nouns."
)

public_description = "Search Wikipedia for historical information."
```

**Ключевые особенности:**
- Предпочтителен для исторической информации
- Используется для широких обзоров (не узких запросов)
- Подходит для исследования конкретных сущностей
- Альтернатива Google Search для фундаментальных знаний

---

### 4.3 SID Tool (Поиск в личных данных)

**Файл:** `platform/reworkd_platform/web/api/agent/tools/sidsearch.py:74-80`

**Назначение:** Поиск приватной информации пользователя в Notion, email и Google Drive. Используется для вопросов, связанных с личными данными.

**Входные переменные:**
- Поисковый запрос (аргумент инструмента)
- Доступ к интеграциям пользователя

**Описание инструмента:**

```python
description = (
    "Find private information by searching through notion, email and google drive. "
    "Should be used when questions refer to personal information."
)

public_description = "Grant access to your Notion, Google Drive, etc."
```

**Ключевые особенности:**
- Требует авторизации пользователя
- Поиск в приватных источниках
- Используется для личных вопросов
- Результаты обрабатываются через `summarize_sid_prompt`
- Интеграция с внешними сервисами (Notion, Google Drive)

---

## 5. Генерация контента

Промпты и инструменты для создания различных типов контента: изображений, названий агентов.

### 5.1 Image Tool (Генерация изображений)

**Файл:** `platform/reworkd_platform/web/api/agent/tools/image.py:48-54`

**Назначение:** Генерирует AI изображения на основе текстового описания. Используется для создания визуального контента.

**Входные переменные:**
- Детальное описание изображения (prompt)

**Описание инструмента:**

```python
description = "Used to sketch, draw, or generate an image."

public_description = "Generate AI images."

arg_description = (
    "The input prompt to the image generator. This should be a detailed description of the "
    "image touching on image style, image focus, color, etc."
)
```

**Ключевые особенности:**
- Требует детального описания
- Описание должно включать: стиль, фокус, цвета, детали
- Генерирует изображения через AI модель
- Используется для визуализации концепций

---

### 5.2 Generate Agent Name Prompt (Генерация имени агента)

**Файл:** `next/src/server/api/routers/agentRouter.ts:38-42`

**Назначение:** Автоматически создает короткое, запоминающееся имя для агента на основе его цели. Используется в UI для быстрого старта.

**Входные переменные:**
- `goal` - цель пользователя

**Системное сообщение:**

```typescript
const systemMessage = `Summarize this into one or two words followed by "GPT" and a single emoji.
Examples:
- 'I want to buy a house' becomes HouseGPT 🏠
- 'Analyze top stock prices and generate a report' becomes AnalyzeStockGPT 📈
`;
```

**Ключевые особенности:**
- Создает имена в формате "[Действие]GPT [Эмодзи]"
- Максимально короткое и емкое название
- Автоматически добавляет релевантный эмодзи
- Использует модель gpt-3.5-turbo
- Применяется в пользовательском интерфейсе

**Пример использования:**

```typescript
const messages = [
  {
    role: "system" as const,
    content: systemMessage,
  },
  {
    role: "user" as const,
    content: `${input.goal}`,
  },
];
```

---

## 6. Взаимодействие с пользователем

Готовые шаблоны промптов и примеры для быстрого старта работы с агентами.

### 6.1 Chat Prompt (Чат с пользователем)

**Файл:** `platform/reworkd_platform/web/api/agent/prompts.py:174-185`

**Назначение:** Обеспечивает разговорный интерфейс с агентом на основе истории беседы. Используется для интерактивного общения.

**Входные переменные:**
- `language` - язык ответа

**Ключевые особенности:**
- Использует только предоставленный контекст
- Запрет на галлюцинации
- Работает с историей сообщений

**Промпт:**

```python
chat_prompt = PromptTemplate(
    template="""You are a helpful AI Assistant called AgentGPT. You answer in the "{language}" language.
Provide a response based on the conversation history.
Use only the information provided.

RESPONSE:""",
    input_variables=["language"],
)
```

---

### 6.2 Template Prompts (Шаблоны для быстрого старта)

**Файл:** `next/src/components/templates/TemplateData.tsx`

**Назначение:** Коллекция из 20 предварительно настроенных шаблонов агентов для различных задач. Позволяет пользователям быстро начать работу с агентом.

**Категории шаблонов:**
- Academics and Professional (Академические и профессиональные)
- Creative and Social (Творческие и социальные)
- Health and Fitness (Здоровье и фитнес)
- Science and Technology (Наука и технологии)
- Other (Прочее)

#### 6.2.1 ResearchGPT - Исследовательские отчеты

**Категория:** Academics and Professional

**Описание:** Генерирует подробный отчет по конкретной теме.

**Пример промпта:**
```
Compile a comprehensive report on Global Warming, touching on its causes, effects, and mitigation strategies. Include recent research findings and statistics.
```

#### 6.2.2 BrandGPT - Анализ брендов

**Категория:** Academics and Professional

**Описание:** Оценивает эффективность бренда, рыночное положение и перспективы.

**Пример промпта:**
```
Provide an in-depth analysis of the Coca-Cola brand, assessing its current market status, consumer perception, competitive positioning, and future outlook. Include potential strategies for growth.
```

#### 6.2.3 TravelGPT - Планирование путешествий

**Категория:** Other

**Описание:** Планирует детальное путешествие в выбранное место.

**Пример промпта:**
```
Outline a detailed itinerary for a 7-day trip to Paris, including sightseeing recommendations, accommodation options, and local dining experiences.
```

#### 6.2.4 PlatformerGPT - Разработка игр

**Категория:** Creative and Social

**Описание:** Создает код для платформера с популярным персонажем.

**Пример промпта:**
```
Develop a platformer game featuring the adventures of Mario in a mysterious realm.
```

#### 6.2.5 IndustryGPT - Анализ индустрии

**Категория:** Academics and Professional

**Описание:** Представляет всесторонний обзор индустрии с трендами и прогнозами.

**Пример промпта:**
```
Conduct an in-depth examination of the ClimateTech industry, detailing its current market status, emerging trends, significant challenges, and opportunities. Make sure to include data and statistics, a list of major players, a forecast for the industry, and how current events or developments could influence it.
```

#### 6.2.6 ScraperGPT - Веб-скрапинг

**Категория:** Other

**Описание:** Извлекает и суммаризирует данные с выбранного веб-сайта.

**Пример промпта:**
```
Write a program to scrape the IMDb website and summarize the top 10 trending movies, including their ratings, director names, and a brief synopsis.
```

#### 6.2.7 PostGPT - Социальные сети

**Категория:** Creative and Social

**Описание:** Создает привлекательные подписи и хештеги для соцсетей.

**Пример промпта:**
```
Create an engaging caption and appropriate hashtags for a social media post celebrating a fun-filled Summer Vacation at the beach.
```

#### 6.2.8 EmailGPT - Написание email

**Категория:** Academics and Professional

**Описание:** Составляет четкое и детальное письмо.

**Пример промпта:**
```
Compose a clear and succinct email to update the team about the progress of Project Alpha, discussing completed milestones, forthcoming tasks, and any challenges encountered.
```

#### 6.2.9 ResumeGPT - Создание резюме

**Категория:** Academics and Professional

**Описание:** Создает профессиональное резюме на основе карьеры и навыков.

**Пример промпта:**
```
Develop a resume highlighting your skills and experiences in the Marketing field, paying particular attention to relevant projects, achievements, and any unique capabilities.
```

#### 6.2.10 NovelGPT - Написание романов

**Категория:** Creative and Social

**Описание:** Начинает писать роман в выбранном жанре.

**Пример промпта:**
```
Begin writing a Fantasy novel set in a magical realm teeming with enchanting creatures, ancient prophecies, and epic quests.
```

#### 6.2.11 DietGPT - Планы питания

**Категория:** Health and Fitness

**Описание:** Создает персонализированный план питания.

**Пример промпта:**
```
Create a Vegetarian diet plan for a week aimed at promoting weight loss and overall health. Include a shopping list, meal suggestions, and simple recipes.
```

#### 6.2.12 FitnessGPT - Тренировочные программы

**Категория:** Health and Fitness

**Описание:** Разрабатывает программу тренировок для ваших целей.

**Пример промпта:**
```
Develop a 4-week workout regimen for Weight Loss that includes a balanced mix of cardio, strength training, and flexibility exercises. Include rest days and provide safety precautions.
```

#### 6.2.13 MarketingGPT - Маркетинговые стратегии

**Категория:** Academics and Professional

**Описание:** Разрабатывает комплексную маркетинговую стратегию.

**Пример промпта:**
```
Develop a 6-month marketing plan for a Tech Startup. Include marketing objectives, target audience analysis, promotional strategies, budget allocation, timelines, and performance indicators.
```

#### 6.2.14 BudgetGPT - Планирование бюджета

**Категория:** Academics and Professional

**Описание:** Готовит личный или семейный бюджет.

**Пример промпта:**
```
Create a detailed budget for a Family Vacation to Europe, including expenses for flights, accommodation, meals, sightseeing, shopping, and any contingencies.
```

#### 6.2.15 StudyGPT - Учебные планы

**Категория:** Academics and Professional

**Описание:** Создает расписание учебы для достижения академических целей.

**Пример промпта:**
```
Draft a study schedule for Final Exams, including study times, subjects to be covered each day, revision days, and breaks for rest and relaxation.
```

#### 6.2.16 NewsGPT - Новостные статьи

**Категория:** Other

**Описание:** Пишет детальную новостную статью по выбранной теме.

**Пример промпта:**
```
Write a detailed news article discussing recent Technology Advancements, including their implications for society and the economy.
```

#### 6.2.17 EventPlannerGPT - Планирование событий

**Категория:** Other

**Описание:** Организует детальное расписание для предстоящего события.

**Пример промпта:**
```
Plan a detailed schedule for a Music Festival, including artist line-ups, set times, venue arrangements, and contingency plans.
```

#### 6.2.18 BlogGPT - Блог посты

**Категория:** Creative and Social

**Описание:** Пишет блог пост по выбранной теме.

**Пример промпта:**
```
Write an engaging blog post about Healthy Living, discussing nutrition, exercise, mental health, and practical tips for maintaining a healthy lifestyle.
```

#### 6.2.19 AstroGPT - Астрономия

**Категория:** Science and Technology

**Описание:** Обсуждает астрономические явления, открытия и технологии.

**Пример промпта:**
```
Delve into the latest discoveries about Black Holes. Cover their characteristics, theoretical underpinnings, related astronomical observations, and potential technological advancements driven by the research.
```

#### 6.2.20 ArtReviewGPT - Критика искусства

**Категория:** Creative and Social

**Описание:** Критикует произведение искусства, обсуждая стиль, контекст и влияние.

**Пример промпта:**
```
Provide a thoughtful critique of Vincent van Gogh's 'Starry Night'. Discuss its artistic style, historical context, symbolism, and influence on later art movements.
```

---

### 6.3 Example Agents (Примеры агентов)

**Файл:** `next/src/components/console/ExampleAgents.tsx:21-31`

**Назначение:** Три быстрых примера агентов, отображаемых пользователю для мгновенного старта.

#### TravelGPT 🌴
```
Plan a detailed trip to Hawaii
```

#### CalculusGPT 📚
```
Create a study plan for an intro to Calculus exam
```

#### HustleGPT 🚀
```
Create a comprehensive report for how to scale a startup to 1000 customers
```

---

## 7. Вспомогательные инструменты

Утилиты и инструкции для форматирования вывода и работы с OpenAI функциями.

### 7.1 Task Output Format Instructions (Инструкции форматирования задач)

**Файл:** `platform/reworkd_platform/web/api/agent/task_output_parser.py:31-38`

**Назначение:** Определяет формат вывода для создания задач. Используется парсером для извлечения списка задач из ответа LLM.

**Инструкции форматирования:**

```python
def get_format_instructions(self) -> str:
    return """
    The response should be a JSON array of strings. Example:

    ["Search the web for NBA news", "Write some code to build a web scraper"]

    This should be parsable by json.loads()
    """
```

**Ключевые особенности:**
- Формат: JSON массив строк
- Должен быть парсируемым через `json.loads()`
- Используется в `start_goal_prompt` и других промптах создания задач
- Автоматическая фильтрация дубликатов и завершенных задач

---

### 7.2 OpenAI Function Descriptions (Описания функций OpenAI)

**Файл:** `platform/reworkd_platform/web/api/agent/tools/open_ai_function.py:28-42`

**Назначение:** Определяет параметры для вызова функций OpenAI. Используется для передачи контекста и аргументов инструментам.

**Описания параметров:**

```python
# Reasoning Parameter Description
"Reasoning is how the task will be accomplished with the current function. Detail your overall plan along with any concerns you have. Ensure this reasoning value is in the user defined language"

# Argument Parameter Description
# Uses tool-specific arg_description from each tool
```

**Структура OpenAI функции:**

```python
{
    "name": tool_name,
    "description": tool.description,
    "parameters": {
        "type": "object",
        "properties": {
            "reasoning": {
                "type": "string",
                "description": reasoning_description
            },
            "arg": {
                "type": "string",
                "description": tool.arg_description
            }
        },
        "required": ["reasoning", "arg"]
    }
}
```

**Ключевые особенности:**
- Все функции требуют параметр `reasoning` (обоснование)
- Параметр `arg` специфичен для каждого инструмента
- Reasoning должен быть на языке пользователя
- Используется для вызова инструментов через OpenAI Function Calling API

---

### 7.3 Tool Descriptions Summary (Сводка описаний инструментов)

**Файлы:** `platform/reworkd_platform/web/api/agent/tools/*.py`

**Назначение:** Краткая сводка всех доступных инструментов агента и их описаний.

#### Инструменты действия:

```python
# Search Tool
description = "Search Google for short up to date searches for simple questions about public information news and people."

# Code Tool
description = "Should only be used to write code, refactor code, fix code bugs, and explain programming concepts."

# Reason Tool
description = "Reason about task via existing information or understanding. Make decisions / selections from options."

# Conclude Tool
description = "Use when there is nothing else to do. The task has been concluded."

# Image Tool
description = "Used to sketch, draw, or generate an image."

# Wikipedia Tool
description = "Search Wikipedia for information about historical people, companies, events, places or research. This should be used over search for broad overviews of specific nouns."

# SID Tool
description = "Find private information by searching through notion, email and google drive. Should be used when questions refer to personal information."
```

**Ключевые особенности:**
- Каждый инструмент имеет краткое описание (для LLM)
- Публичное описание (для UI пользователя)
- Описание аргументов (для понимания входных данных)
- Используется в `analyze_task_prompt` для выбора инструмента

---

## Заключение

Система промптов AgentGPT построена на принципах:

1. **Модульность** - каждый промпт имеет четкую ответственность
2. **Многоязычность** - поддержка переменной `language` во всех промптах
3. **Предотвращение галлюцинаций** - акцент на использование только предоставленной информации
4. **Структурированность** - JSON и Markdown форматы для парсинга
5. **Plan-and-Solve** - методология планирования и решения задач

**Общий workflow:**
1. Start Goal Prompt → создает начальные поисковые запросы
2. Analyze Task Prompt → выбирает инструмент для задачи
3. Execute (Code/Reason/Search) → выполняет задачу
4. Create Tasks Prompt → создает новые задачи на основе результата
5. Summarize Prompt → объединяет результаты в финальный документ
6. Conclude Tool → завершает работу агента

Все промпты работают вместе для создания автономного AI агента, способного решать сложные многошаговые задачи.

---

**Автор документации:** AgentGPT Documentation Bot
**Дата создания:** 2025
**Версия:** 1.0

