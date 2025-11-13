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
