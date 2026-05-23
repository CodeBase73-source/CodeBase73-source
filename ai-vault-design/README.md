# AI-Vault Design Kit

> Методологический комплект для проектирования AI-First Knowledge Operating System (AgenticOS) в Obsidian, рассчитанный на работу через Kiro.

## Что здесь

| Файл | Назначение | Когда использовать |
|---|---|---|
| [`MASTER_PROMPT.md`](./MASTER_PROMPT.md) | Готовый промпт-документ для Claude Opus 4.x. Десятислойная архитектура (Identity → Open Questions), 14 обязательных deliverables, thinking protocol, self-verification checklist. | Запускается одним сообщением в Claude — выдаёт полную архитектуру vault. Также используется как input для requirements первой Spec в Kiro. |
| [`KIRO_WORKFLOW.md`](./KIRO_WORKFLOW.md) | Операционная инструкция по использованию всех слоёв Kiro: steering rules, Spec-Driven Development, sub-agents, meta-prompting, context engineering, MCP. | Дорожная карта: от bootstrap до зрелого vault за ~4 недели. |

## Как этим пользоваться

```
1. Прочитай KIRO_WORKFLOW.md — секция §0 (TL;DR).
2. Создай 4 steering-файла из §2.2 KIRO_WORKFLOW.md в .kiro/steering/.
3. Запусти Spec 001 (см. §4.3 KIRO_WORKFLOW.md), используя MASTER_PROMPT.md как input.
4. Дальше — по карте Specs из §4.4.
```

## Принципы, по которым собран комплект

- **Promptware as code** — промпт хранится в репозитории, версионируется, проходит ревью.
- **Spec-Driven Development** — большой проект декомпозируется на 12 Specs с зависимостями.
- **Steering as policy** — постоянные правила живут в `.kiro/steering/`, а не в head'ах чатов.
- **Master Prompt = source of truth** — расхождение между кодом vault и промптом разрешается обновлением промпта, а не отклонением от него.
- **MCP scope discipline** — Web Search MCP только для AI-знаний, MCPvault/PKM для всего vault-специфичного.

## Открытые архитектурные вопросы

Default-решения принимаются по умолчанию, но требуют твоего подтверждения:

| Вопрос | Default-решение | Когда пересмотреть |
|---|---|---|
| Vault внутри этого репо или в отдельном? | Отдельный репо для vault, текущий — методологический (промпты + workflow + steering). | Если хочешь единое место для всего — оставь в одном. |
| Целевой репо для vault | TBD | Создай новый репо `ai-vault` или укажи существующий. |
| Bulk population — Autonomous mode | Да, начиная с Spec 005 | Если предпочитаешь полный контроль — оставайся в Vibe. |

## Версионирование комплекта

| Версия | Дата | Состав |
|---|---|---|
| 1.0 | 2026-05-23 | MASTER_PROMPT.md v1.0 + KIRO_WORKFLOW.md v1.0 |

## Связанные сущности (для будущей экосистемы)

- `.kiro/steering/` — твои постоянные правила (создаются по §2.2 KIRO_WORKFLOW.md).
- `.kiro/specs/` — формализованные фичи (создаются по §4.4 KIRO_WORKFLOW.md).
- `vault/` — собственно Obsidian-хранилище (создаётся в рамках Spec 001).
- `powers/ai-vault-standard/` — будущий собственный Power (когда vault достигнет зрелости).
