# KIRO WORKFLOW: как раскрыть максимум потенциала Master Prompt

> **Назначение:** этот документ — операционная инструкция по использованию **всех слоёв Kiro** (system prompt, steering rules, specs, meta-prompting, powers, sub-agents, context engineering, MCP) для проектирования и постепенного заполнения AI-vault. Пройди его шаг за шагом — на выходе получишь работающий vault и устойчивый процесс его развития.

---

## 0. TL;DR (что делать прямо сейчас)

1. Создай ветку, в неё положи `MASTER_PROMPT.md` и эту инструкцию (PR уже готовится — см. конец сессии).
2. Создай папку `.kiro/steering/` в репозитории и скопируй туда 4 steering-файла (раздел §2 ниже).
3. Запусти первый Spec: `001-folder-structure-and-yaml-schemas` (раздел §4).
4. Используй `MASTER_PROMPT.md` как input для requirements первой Spec.
5. Дальше — итеративно по карте Specs (раздел §4.4).

Время до первого результата: ~30 минут на этапы 1–4.

---

## 1. Стратегический выбор режима: Vibe vs Autonomous

Kiro Web поддерживает два режима, и **режим выбирается на старте сессии и не переключается внутри неё**.

| Режим | Когда выбирать для AI-Vault | Почему |
|---|---|---|
| **Vibe** | Этап проектирования архитектуры. Создание схем, шаблонов, MOC, дашбордов. Ревью каждого артефакта. | Нужен интерактивный диалог: ты смотришь, корректируешь, споришь. Vibe — это парный архитектурный сеанс. |
| **Autonomous** | Этап массового заполнения после того, как архитектура зафиксирована: загрузить 30 моделей в Atlas, заполнить 50 промптов в Forge, описать 10 агентов. | Задача механическая, итерируется по списку, ошибки дешёвы и видны на ревью PR. |

**Практическая последовательность:**

```
Phase 1: Architecture        →  Vibe   (специализированные сессии по Specs 001–009)
Phase 2: Bulk Population     →  Autonomous (одна сессия = одна категория данных)
Phase 3: Maintenance & Audit →  Vibe   (Quarterly Review, реструктуризации)
```

---

## 2. Steering Files — постоянный контекст для всех сессий

`.kiro/steering/*.md` — это файлы, которые автоматически инжектируются в контекст каждого вызова Kiro в рамках workspace. Это твой "вечный системный промпт", не зависящий от текущего чата.

### 2.1 Где живут

В корне репозитория: `.kiro/steering/`. Файлы могут быть `inclusion: always` (всегда), `inclusion: auto` (по триггерам) или `inclusion: manual` (по явной активации).

### 2.2 Файлы, которые нужно создать СРАЗУ

#### `.kiro/steering/01-project.md` (`inclusion: always`)

Цель: дать Kiro понимание, что вообще за проект.

```markdown
---
inclusion: always
---

# Project: AI-First Knowledge Operating System (AgenticOS) in Obsidian

## What we're building
Specialized Obsidian vault dedicated to AI/ML/LLM/Automation/Monetization knowledge.
This is NOT a general-purpose vault — that role is owned by separate "LifeOS" vault.

## North Star
Сократить время от появления нового AI-релиза до его осмысленного использования
в рабочем процессе пользователя.

## Five Strategic Pillars
1. Radar       — мониторинг ландшафта
2. Atlas       — карта моделей и инструментов
3. Forge       — производство промптов / агентов / workflow
4. Compass     — decision support
5. Vault of Wealth — монетизация

## Hard Constraints
- NO journaling / reflection / mood tracking (живёт в LifeOS).
- NO дублирование с LifeOS.
- Vault обязан оставаться провайдер-агностичным.
- Универсальная схема агента (любой агент описывается без модификации schema).
- Beginner-friendly без потери глубины.

## Authoritative source-of-truth для архитектуры
См. `ai-vault-design/MASTER_PROMPT.md` в этом репозитории.
```

#### `.kiro/steering/02-vault-conventions.md` (`inclusion: always`)

Цель: единые правила именования, чтобы Kiro не плодил рассинхрон.

```markdown
---
inclusion: always
---

# Vault Conventions

## Naming
- Имена файлов: kebab-case, латиница. Пример: `ai-model-claude-opus-4.md`
- Slug сущности = имя файла без префикса категории.
- MOC: префикс `moc-`. Пример: `moc-ai-models.md`.
- Шаблоны: префикс `template_`. Пример: `template_ai_model.md`.
- Дашборды: префикс `dash-`. Пример: `dash-home.md`.

## Folder structure
- Johnny Decimal: `00_meta/`, `10_radar/`, `20_atlas/`, `30_forge/`, `40_compass/`, `50_wealth/`, `60_learning/`, `70_inbox/`, `80_archive/`.
- Никогда не создавай папку без префикса.

## YAML frontmatter — единая схема ключей
- `type:` — обязательно. Enum: ai_model | ai_tool | prompt | agent | workflow | decision | use_case | benchmark | paper | news | learning_node | meta_review.
- `status:` — обязательно. Enum: draft | active | deprecated | archived.
- `created:` / `updated:` — ISO date (YYYY-MM-DD).
- `tags:` — array, lowercase, kebab-case.
- `pillar:` — enum: radar | atlas | forge | compass | wealth | meta | learning.

## Cross-entity links
- Только через `[[wikilinks]]`, не через текстовые имена.
- Теги — для фасетной фильтрации, не для навигации.

## Forbidden patterns
- Эмодзи в YAML и в именах файлов.
- Свободные текстовые поля там, где есть enum.
- Создание заметок без шаблона.
```

#### `.kiro/steering/03-mcp-rules.md` (`inclusion: always`)

Цель: жёстко зафиксировать правило про Web Search MCP, чтобы оно не нарушалось.

```markdown
---
inclusion: always
---

# MCP Usage Rules

## Web Search MCP — STRICT SCOPE
Используется ИСКЛЮЧИТЕЛЬНО для AI/ML/LLM-знаний:
- актуальные релизы моделей (Anthropic, OpenAI, Google, Meta, Mistral, ...)
- бенчмарки (LMSYS, HuggingFace leaderboards, MMLU/HumanEval/...)
- научные статьи (arXiv, Papers with Code)
- AI-инструменты, агентные фреймворки, MCP-серверы
- ценовые/контекстные характеристики API

ЗАПРЕЩЕНО использовать Web Search MCP для:
- вопросов про Obsidian, плагины, dataview, templater, markdown
- общих PKM-методологий (Zettelkasten, PARA и т.д.)
- любых вопросов, которые относятся к самому vault, а не к AI-знаниям внутри него

Причина: конфликт с MCPvault и MCP PKM, которые отвечают за vault-специфику.

## MCPvault / MCP PKM
Используются для всех операций с vault: чтение/запись заметок, обход графа,
запуск Dataview-запросов, управление шаблонами.

## При сомнении
Если непонятно, какой MCP применять — выбирай тот, что НЕ Web Search,
и уточни у пользователя.
```

#### `.kiro/steering/04-output-style.md` (`inclusion: always`)

Цель: каждый артефакт от Kiro должен быть готов к копированию.

```markdown
---
inclusion: always
---

# Output Style

## Implementability Bar
- Каждый артефакт — готов к копированию в Obsidian без модификации.
- YAML — типизирован, с enum-ами для контролируемых словарей.
- Dataview-запросы — рабочие, в правильных code fences (```dataview / ```dataviewjs).
- Никаких "примерно так", "в общем виде", "и т.д.".

## Language
- Комментарии и описания: русский.
- YAML-ключи: английский, snake_case.
- Имена файлов: английский, kebab-case.

## Code Fences
- ```yaml для frontmatter
- ```dataview для DQL
- ```dataviewjs для DataviewJS
- ```markdown для шаблонов (с экранированием внутренних блоков)

## Structure
- Markdown с явной иерархией заголовков.
- Каждый шаблон сопровождается минимум одним примером заполнения.
- Каждый MOC начинается с короткого назначения (1-2 предложения).
```

### 2.3 Опциональные steering (создавай по мере необходимости)

| Файл | Inclusion | Когда добавить |
|---|---|---|
| `05-monetization-focus.md` | always | Когда определишься с приоритетной нишей (например, "AI-automations-as-service") |
| `06-game-dev-context.md` | auto (file pattern: `agents/game*`) | Когда начнёшь работать над Game-Dev Co-Pilot агентом |
| `07-cost-tracking.md` | always | Когда подключишь платные API |
| `08-privacy-rules.md` | always | Если будешь хранить API-ключи / клиентские данные |

---

## 3. Master Prompt как контекстный анкер

`MASTER_PROMPT.md` — это **архитектурный source-of-truth**. Его роль в Kiro-workflow:

### 3.1 Прямое использование
В Vibe-сессии ты можешь:
- Прикрепить как `@MASTER_PROMPT.md` для запуска большой задачи.
- Использовать как input для `requirements.md` в первой Spec.
- Цитировать конкретные секции при споре с моделью ("по D9 у нас Universal Agent Framework").

### 3.2 Эволюция
Промпт — живой документ. После каждой большой Spec обновляй:
- секцию 5 (Расширения промпта) — добавляй найденные F-промпты
- секцию 7 (Версионирование) — фиксируй diff

### 3.3 Meta-prompting (промпт о промпте)
В Vibe-сессии Kiro может **редактировать сам Master Prompt**:
- "Проанализируй MASTER_PROMPT.md. Найди gap для use-case 'обучение английскому через AI'. Добавь в D8 четвёртый decision framework."
- "Симулируй ответ Claude на этот промпт. Где модель срежет углы? Усиль защиту."
- "Я столкнулся с тем, что модель пропускает D11. Добавь явное усиление в Self-Verification."

Это и есть **meta-prompting** — высший слой работы с Kiro.

---

## 4. Spec-Driven Development

`.kiro/specs/<slug>/` — это формализованный жизненный цикл фичи: requirements → design → tasks → implementation. Для большого проекта типа AI-Vault — это единственный способ не утонуть.

### 4.1 Структура Spec

```
.kiro/specs/001-folder-structure-and-yaml-schemas/
├── requirements.md   # ЧТО нужно построить и зачем (user stories, acceptance criteria)
├── design.md         # КАК будет устроено (архитектура, схемы, диаграммы, trade-offs)
└── tasks.md          # КАКИМИ ШАГАМИ собрать (atomic, проверяемые, упорядоченные)
```

### 4.2 Workflow одной Spec

```
[1] Создать Spec-папку
[2] requirements.md ─── обсудить с Kiro в Vibe режиме до полной ясности
[3] design.md      ─── Kiro предлагает архитектуру, ты ревьюишь
[4] tasks.md       ─── Kiro дробит на atomic-задачи
[5] Execute        ─── идёшь по tasks (Vibe для нетривиальных, Autonomous для механических)
[6] PR             ─── один Spec = один (или несколько) PR, каждый — обозримый
```

### 4.3 Запуск первой Spec — пошагово

**Шаг A.** Создай папку: `.kiro/specs/001-folder-structure-and-yaml-schemas/`

**Шаг B.** В Vibe-сессии скажи Kiro:
> Создай `requirements.md` для Spec `001-folder-structure-and-yaml-schemas`. Используй `@ai-vault-design/MASTER_PROMPT.md` (deliverables D1 и D4) как первичный источник. Формат: user stories + acceptance criteria. Должно быть 100% проверяемо.

**Шаг C.** Ревьюй `requirements.md`. Спорь, уточняй. Когда устраивает — попроси:
> Создай `design.md`. Включи: ASCII-дерево папок, полные YAML-схемы для всех 12 типов сущностей из D3 Master Prompt, единый словарь enum-значений, naming conventions. Разбери минимум 3 trade-off-а с явным выбором.

**Шаг D.** После ревью — `tasks.md`:
> Разбей реализацию на atomic-задачи. Каждая ≤ 30 минут. Каждая имеет: precondition, действие, acceptance check.

**Шаг E.** Execute. Tasks выполняются последовательно. Для каждой Kiro:
- читает / создаёт / меняет файлы
- ставит галочку в `tasks.md`
- (на крупных задачах) делает отдельный коммит

### 4.4 Карта Specs для AI-Vault (рекомендуемая)

```
.kiro/specs/
├── 001-folder-structure-and-yaml-schemas/   ← фундамент: дерево + схемы
├── 002-templates-pack/                       ← все 12+ Templater-шаблонов
├── 003-mocs-and-navigation/                  ← все 7+ MOC + связи
├── 004-dashboards/                           ← Home + 4 тематических дашборда
├── 005-ai-models-registry/                   ← Atlas-ядро + 3 заполненные карточки
├── 006-decision-frameworks/                  ← LLM-choice / automation-choice / skill-ICE
├── 007-agent-framework/                      ← AgenticOS Core + 3 примера агентов
├── 008-knowledge-capture-pipeline/           ← Inbox → Atlas/Radar/Forge
├── 009-monetization-canvas/                  ← Wealth Lab + Service Offer + CRM
├── 010-learning-roadmaps/                    ← AI Fundamentals + Prompt Eng Mastery
├── 011-periodic-reviews/                     ← weekly / monthly / quarterly шаблоны
└── 012-onboarding-bootstrap/                 ← Day-1 + 30-day plan
```

**Зависимости:** 001 → 002 → 003 → 004 → 005,006,007,009,010 (parallelize) → 008,011,012 (финал).

---

## 5. Sub-Agents — делегирование специализированным агентам

Kiro предоставляет 4 sub-agent'а. Используй их **проактивно**, не дожидаясь ручного запроса.

| Sub-agent | Когда использовать в AI-Vault контексте |
|---|---|
| **context-gatherer** | Перед добавлением новой сущности в зрелый vault: "проанализируй, как сейчас устроены карточки моделей и какие есть MOC". Запускать ОДИН раз в начале работы над новой Spec, далее работать по собранному контексту. |
| **general-task-execution** | Параллелить заполнение Registry: один sub-agent — карточки OpenAI-моделей, второй — Anthropic, третий — Google. Или: один пишет промпт-шаблоны, другой Dataview-запросы. |
| **custom-agent-creator** | Создать специализированный sub-agent "AI-Radar-Scout" с правилами захвата новостей или "Vault-Auditor" для quarterly review. Один раз настроил — переиспользуешь. |
| **semantic-reviewer** | Перед каждым PR — для архитектурного ревью изменений vault. Поймает рассинхрон YAML ↔ Dataview. |

### Пример проактивного использования

> **Ты:** "Добавь в Atlas карточку Mistral Large."
>
> **Kiro (правильно):** [сначала вызывает `context-gatherer` → "проверь текущую YAML-схему ai_model и три существующих карточки на консистентность"] → [затем создаёт карточку, следуя найденному паттерну].

---

## 6. Context Engineering — что класть в контекст

### 6.1 Что Kiro видит в каждом запросе

В каждом вызове Kiro имеет:

1. **System prompt** (Kiro core) — фиксирован.
2. **Steering files** с `inclusion: always` — твои постоянные правила.
3. **Steering files** с `inclusion: auto`, если триггер совпал с текущим файлом.
4. **Activated skills / manual steering** — те, что ты вызвал явно.
5. **Spec context** — если ты в активной Spec, её 3 файла подгружены.
6. **Прикреплённые файлы** через `@<path>` — то, что ты явно дал.
7. **Открытый chat history** текущей сессии.

### 6.2 Тактики

| Тактика | Применение |
|---|---|
| **Anchor-attach** | Всегда прикрепляй `@ai-vault-design/MASTER_PROMPT.md` при работе над архитектурой. |
| **Schema-anchor** | Перед добавлением нового шаблона прикрепи 1–2 существующих, чтобы Kiro выровнялся по стилю. |
| **Slim context** | Не пихай весь vault. Дай только релевантный MOC + 2–3 примера сущностей. |
| **Periodic compaction** | Раз в 1–2 недели обновляй steering на основе принятых решений (выноси повторяющиеся правила из переписки в `02-vault-conventions.md`). |
| **Ground-truth refs** | При спорах ссылайся на конкретный пункт Master Prompt: "по D5, нужны минимум 15 запросов, у тебя 9". |

### 6.3 Чего избегать

- **Context overload**: прикрепил 40 файлов "на всякий случай" → модель размывается.
- **Stale context**: ссылаешься на устаревшую версию схемы из старого чата.
- **Implicit assumptions**: предполагаешь, что Kiro помнит обсуждение из прошлой сессии. Не помнит. Steering и файлы — вот единственная межсессионная память.

---

## 7. Powers (когда они появятся в твоём workspace)

**Powers** — это пакеты документации + workflow-гайдов + опциональных MCP-серверов. Они активируются и инжектируются в Kiro по запросу.

### 7.1 Сейчас
В текущем workspace powers не установлены. Не блокируйся на этом — Specs + Steering закрывают 90% потребностей.

### 7.2 Потом — собственный Power "AI-Vault-Standard"
Когда AI-Vault достигнет зрелости, ты сможешь упаковать накопленные паттерны в собственный power:
- `POWER.md` — обзор стандартов AI-vault
- steering-гайды по конкретным задачам (`adding-new-model.md`, `creating-agent.md`, `quarterly-review.md`)
- (опц.) MCP-сервер с тулами для valid-проверок YAML

Это превратит твой опыт в переиспользуемый асет: подключаешь к новому vault — и сразу получаешь работающую методологию.

---

## 8. MCP-серверы в контексте проекта

| MCP | Роль | Правило использования |
|---|---|---|
| **Web Search MCP** | Получение актуальной AI-информации (модели, бенчмарки, релизы, статьи) | СТРОГО только для AI-знаний. Зафиксировано в `03-mcp-rules.md`. |
| **MCPvault** | Управление файлами vault (чтение/запись/перемещение) | Все операции с vault. |
| **MCP PKM** | PKM-специфичные операции (граф связей, обходы, валидация шаблонов) | Структурные операции, аудит, ре-линковка. |

### 8.1 Полезный паттерн "Web Search → Atlas"
```
1. Web Search MCP: "Latest Claude model release notes"
2. Kiro извлекает: имя, дата, context window, pricing, capabilities
3. MCPvault: создать файл `atlas/models/ai-model-claude-<slug>.md`
4. Kiro заполняет YAML по схеме из vault
5. MCP PKM: проверить, что новая карточка слинкована с moc-ai-models
```

Это и есть автоматизированный capture pipeline (D10 в Master Prompt).

---

## 9. Рекомендуемый сквозной процесс (от старта до зрелости)

```
═══════════════════════════════════════════════════════════════
WEEK 0 — Bootstrap (этот репозиторий)
═══════════════════════════════════════════════════════════════
☐ Получить ветку `feat/ai-vault-design` (создаётся в этой сессии)
☐ Замёрджить или перенести MASTER_PROMPT.md и KIRO_WORKFLOW.md
   в репозиторий, где будет жить vault (или оставить здесь и сделать submodule)
☐ Создать .kiro/steering/ с 4 файлами из §2.2
☐ Запустить Spec 001 (см. §4.3)

═══════════════════════════════════════════════════════════════
WEEK 1 — Architecture (Vibe режим)
═══════════════════════════════════════════════════════════════
☐ Spec 001: folder structure + YAML schemas         → PR
☐ Spec 002: templates pack                          → PR
☐ Spec 003: MOCs                                    → PR
☐ Spec 004: dashboards                              → PR

═══════════════════════════════════════════════════════════════
WEEK 2 — Core Subsystems (Vibe + Autonomous)
═══════════════════════════════════════════════════════════════
☐ Spec 005: AI Models Registry (3 карточки)        → PR (Vibe)
☐ Spec 006: Decision Frameworks                     → PR (Vibe)
☐ Spec 007: Agent Framework + 3 примера            → PR (Vibe)
☐ Spec 009: Monetization Canvas                     → PR (Vibe)

═══════════════════════════════════════════════════════════════
WEEK 3 — Population (Autonomous режим)
═══════════════════════════════════════════════════════════════
☐ Bulk fill: 20+ моделей в Atlas                   → PR (Autonomous)
☐ Bulk fill: 30+ промптов в Forge                  → PR (Autonomous)
☐ Spec 008: Knowledge Capture Pipeline             → PR
☐ Spec 010: Learning Roadmaps (2 заполненных)      → PR

═══════════════════════════════════════════════════════════════
WEEK 4 — Operations (Vibe)
═══════════════════════════════════════════════════════════════
☐ Spec 011: Periodic Reviews (3 шаблона)           → PR
☐ Spec 012: Onboarding & Bootstrap                  → PR
☐ Первый Weekly Radar Review (по живым данным)
☐ Audit-промпт F1 → отчёт о состоянии vault

═══════════════════════════════════════════════════════════════
ONGOING — Maintenance
═══════════════════════════════════════════════════════════════
- Weekly Radar Review (15 мин)
- Monthly Atlas Review (45 мин)
- Quarterly Strategy Review (90 мин)
- Раз в квартал: meta-prompting сессия — обновить MASTER_PROMPT.md
```

---

## 10. Frontend visibility & PR-обёртка

Поскольку ты работаешь в Kiro Web (нет локального файлового редактора у тебя):

- Все артефакты создаются в репозитории.
- Ветка пушится в GitHub отдельным feature-бранчем.
- Ревью — на GitHub (там видно diff и можно комментировать построчно).
- Мердж — после твоего ревью.

**Каждая Spec ≈ один PR.** Это даёт:
- Обозримые изменения (≤ 1000 строк на PR).
- Журнал эволюции vault (история PR = история архитектурных решений).
- Возможность откатить плохую идею целиком.

---

## 11. Обязательные правила взаимодействия с Kiro в этом проекте

R1. Каждая большая задача начинается с `context-gatherer` (если контекст не полностью в steering).
R2. Каждая Spec проходит цикл requirements → design → tasks → execute. Никаких "сразу делай".
R3. После создания / изменения steering — Kiro подтверждает прочтение в следующем запросе ("учёл правило X из 02-vault-conventions").
R4. При любом изменении YAML-схемы — обязательный аудит существующих заметок и Dataview-запросов на совместимость (sub-agent semantic-reviewer).
R5. Web Search MCP вызывается только для AI-знаний (хард-правило из `03-mcp-rules.md`).
R6. Каждый PR имеет описание: какой Spec реализован, какие файлы добавлены/изменены, как это тестируется (визуальный чек в Obsidian).
R7. Master Prompt — единственный source-of-truth для архитектурных решений. Расхождение — повод обновить промпт, не код.

---

## 12. Чек-лист готовности к запуску

```
[ ] Ветка с MASTER_PROMPT.md и KIRO_WORKFLOW.md создана и доступна на GitHub
[ ] Целевой репозиторий для самого vault определён (этот же или отдельный)
[ ] .kiro/steering/01-project.md создан
[ ] .kiro/steering/02-vault-conventions.md создан
[ ] .kiro/steering/03-mcp-rules.md создан
[ ] .kiro/steering/04-output-style.md создан
[ ] Obsidian-плагины установлены (Dataview, Templater, QuickAdd, Tasks как минимум)
[ ] Папка для vault определена на диске
[ ] Решение принято: vault и Kiro-проект в одном репо или в разных
[ ] Spec 001 создан и запущен
```

После всех галочек — открывай новую Vibe-сессию с прикреплённым `@ai-vault-design/MASTER_PROMPT.md` и пиши:

> Запусти Spec `001-folder-structure-and-yaml-schemas`. Создай requirements.md по deliverables D1 и D4. Использовать `@ai-vault-design/MASTER_PROMPT.md` как primary input.

Поехали.

---

## Приложение A. Шпаргалка команд для Kiro

| Намерение | Формулировка |
|---|---|
| Запустить новую Spec | "Создай Spec `<slug>` на основе deliverable D{n} из MASTER_PROMPT.md. Начни с requirements.md." |
| Прогнать аудит | "Запусти sub-agent `semantic-reviewer` на текущей ветке. Найди рассинхрон YAML/Dataview." |
| Параллелить заполнение | "Запусти 3 sub-agent'а `general-task-execution`. Агент A — модели OpenAI, B — Anthropic, C — Google. Схема — `@templates/template_ai_model.md`." |
| Обновить steering | "На основе решений из этого чата обнови `.kiro/steering/02-vault-conventions.md`. Добавь правило: …" |
| Эволюция промпта | "Обнови MASTER_PROMPT.md: добавь deliverable D15 — `cost_tracking_dashboard`. Обнови self-verification и output contract." |
| Создать собственный power | "Используй `custom-agent-creator`. Создай power `ai-vault-standard` со steering-гайдами для adding-new-model, creating-agent, quarterly-review." |

---

## Приложение B. Где что физически лежит

```
<repo-root>/
├── .kiro/
│   ├── steering/
│   │   ├── 01-project.md
│   │   ├── 02-vault-conventions.md
│   │   ├── 03-mcp-rules.md
│   │   └── 04-output-style.md
│   └── specs/
│       ├── 001-folder-structure-and-yaml-schemas/
│       ├── 002-templates-pack/
│       └── …
├── ai-vault-design/
│   ├── MASTER_PROMPT.md       ← архитектурный source-of-truth
│   ├── KIRO_WORKFLOW.md       ← этот документ
│   └── README.md              ← навигатор
└── vault/                      ← (опционально) сам Obsidian-vault внутри репо
    ├── 00_meta/
    ├── 10_radar/
    ├── 20_atlas/
    ├── 30_forge/
    ├── 40_compass/
    ├── 50_wealth/
    ├── 60_learning/
    ├── 70_inbox/
    └── 80_archive/
```

> Решение "vault внутри репо или отдельно" — Open Question. Default-рекомендация: **отдельный репозиторий для vault** (быстрый sync, чистая история заметок), а этот репо оставить как **методологический** (промпт + workflow + steering-стандарты + powers).
