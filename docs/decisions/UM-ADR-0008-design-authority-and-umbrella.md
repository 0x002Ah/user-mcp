# UM-ADR-0008 — `docs/design/` как текущий источник архитектуры; ADR как genealogy; отказ от монолитного design-дока

- **Статус:** Proposed
- **Дата:** 2026-05-26
- **Тип:** Documentation architecture / authority model
- **Уровень:** системный для документации USER.MCP
- **Затрагивает:** `user-mcp-design.md`, будущий `docs/design/`, `docs/decisions/`, будущие инструкции исполнителям
- **Причина появления:** первый синтез `user-mcp-design.md` показал, что один “единый дизайн-документ” больше не подходит ширине USER.MCP и одновременно теряет глубину в зонах, где PKMS-design уже был детален.

---

## Контекст

USER.MCP вырос из PKMS, но больше не является просто системой управления личными знаниями. Центр тяжести сместился к **Self model**: пользовательской модели себя и мира, предоставляемой агентам и человеку под ответственностью пользователя.

Для переноса из PKMS был собран первый `user-mcp-design.md`. Он сделал полезную структурную работу: ввёл верхний вход, словарь USER.MCP / Self model / My Context / USER.MCP Exchange, попытался объединить ADR и архитектурную основу PKMS-design в одну связную картину.

Но сам формат “единый дизайн-документ” оказался неправильным.

Документ пытается одновременно быть:

1. входной картой проекта;
2. текущей архитектурой;
3. пересказом происхождения решений;
4. спецификацией Self model;
5. спецификацией capture/raw/sidecar;
6. спецификацией command contour;
7. спецификацией Exchange;
8. спецификацией My Context;
9. спецификацией storage topology;
10. roadmap;
11. шпаргалкой исполнителя.

Для USER.MCP это слишком много для одного файла.

---

## Проблема

### 1. Монолит пытается объять всю ширину проекта

USER.MCP уже состоит из нескольких разных архитектурных зон с разными темпами зрелости:

- Self model and responsibility;
- system products: My Context / USER.MCP Exchange;
- canon architecture;
- capture/raw/sidecar;
- command contour;
- Exchange and access policy;
- My Context views and round-trip;
- storage topology;
- milestones / execution discipline.

Один файл не может быть одновременно коротким входом, полным current design и глубокой спецификацией каждой зоны. Если пытаться сделать это в одном документе, он либо становится нечитаемым, либо начинает сглаживать важные детали.

Первый `user-mcp-design.md` попал именно в это промежуточное плохое состояние: структурно он лучше старого PKMS-design, но как самостоятельный current design всё ещё ощущается производным от PKMS-design и не до конца читается без знания происхождения.

### 2. ADR ошибочно конкурируют с design за authority

ADR фиксируют, **откуда выросли решения**: rationale, rejected alternatives, историю ошибок, контекст появления инвариантов.

Но после сборки текущей архитектуры исполнитель не должен восстанавливать систему, бегая по ADR. Текущая архитектура должна жить в design-документах.

Иначе возникает split-brain:

- ADR говорят “почему и откуда”;
- design говорит “как сейчас устроено”;
- но если design неполон, ADR фактически остаются скрытым источником истины.

Для USER.MCP это неправильно. ADR должны быть genealogy/rationale, а не primary operational canon.

### 3. Глубина механических зон была потеряна при синтезе

Старый PKMS-design был особенно детален в зонах:

- raw / sidecar;
- payload manifest / body hash;
- semantic vs storage fields;
- idempotency / dedupe;
- source_ref;
- atomic capture;
- command contour;
- verification levels;
- storage topology;
- Fast/Slow-Path.

Первый `user-mcp-design.md` перенёс эти зоны, но сжал их. В результате часть implementable-глубины была потеряна.

Это не просто стилистическая проблема. Эти зоны уже были достаточно зрелыми, чтобы служить будущей технической спецификацией. При переносе в USER.MCP их нельзя “обобщать до уровня overview”. Их нужно сохранить в отдельных zone-docs с полной глубиной.

### 4. Одновременно другие зоны менее зрелые

Exchange, My Context, least privilege, agent-dialog return, policy delegation и memory/provider boundary пока во многом находятся на уровне архитектурных ограничений и future design requirements.

Это нормально. Но в одном монолите рядом с детальной raw/capture-спецификацией это создаёт ложную равномерность зрелости: кажется, что все зоны одинаково специфицированы, хотя это не так.

---

## Решение

### 1. Отказаться от монолитного `user-mcp-design.md` как current baseline

`user-mcp-design.md` не должен становиться единственным baseline-документом.

Его правильный статус:

> draft synthesis / decomposition source

То есть это сырьё для распила, а не финальная форма архитектуры.

### 2. Сделать `docs/design/` текущим источником архитектуры USER.MCP

Текущая архитектура USER.MCP должна определяться зонтиком документов в `docs/design/`.

Authority model:

```text
docs/design/      = current architecture / what the system is now
docs/decisions/   = ADR / genealogy / rationale / rejected alternatives / historical trail
docs/plans/       = execution plans / gates / implementation sequencing
```

Короткая формула:

```text
ADR = why / where it came from.
Design = what is true now.
Plans = how we execute next.
```

Исполнитель должен понимать, что строить, из `docs/design/`, не реконструируя систему по ADR.

ADR можно читать для понимания происхождения и причин решений, но после интеграции активных решений в design они не должны быть primary operational source.

### 3. Разложить текущий design на зональные документы

Создать структуру:

```text
docs/design/
  00-overview.md
  01-self-model-and-responsibility.md
  02-system-products.md
  03-canon-architecture.md
  04-capture-and-raw.md
  05-command-contour.md
  06-exchange.md
  07-my-context.md
  08-storage-topology.md
  09-milestones.md
  10-executor-cheatsheet.md
```

Назначение:

- `00-overview.md` — короткий вход и карта проекта, не спецификация всего.
- `01-self-model-and-responsibility.md` — Self model, ответственность, граница с памятью агента.
- `02-system-products.md` — My Context и USER.MCP Exchange как два продукта над одним ядром.
- `03-canon-architecture.md` — high-level архитектура канона: raw / knowledge / graph / policies / versioning.
- `04-capture-and-raw.md` — глубокая спецификация capture/raw/sidecar, без потери деталей PKMS-design.
- `05-command-contour.md` — глубокая спецификация command engine, commands, verification, risk-tier.
- `06-exchange.md` — Exchange, access policy, least privilege, raw dialogue return, secrets boundary.
- `07-my-context.md` — human-facing views, Markdown/PARA, view model, HTML, round-trip, Fast/Slow-Path.
- `08-storage-topology.md` — repo boundaries, raw store, canon repo, inbox, logs, secrets, guards.
- `09-milestones.md` — M0–M5 as dependency chain + USER.MCP obligations.
- `10-executor-cheatsheet.md` — compact operational rules; not a second design.

### 4. Сохранить глубину там, где она уже была достигнута

При распиле нельзя просто распределить краткое содержание текущего `user-mcp-design.md`.

Нужно вернуться к глубине PKMS-design в зрелых механических зонах и перенести её в соответствующие zone-docs:

- `04-capture-and-raw.md`;
- `05-command-contour.md`;
- `07-my-context.md` для Fast/Slow-Path;
- `08-storage-topology.md`.

Цель — не “короче”, а **правильно разложено**.

`00-overview.md` должен быть коротким, но zone-docs могут и должны быть плотными там, где решения уже плотные.

### 5. Не симулировать зрелость менее зрелых зон

Для зон вроде Exchange и My Context, где часть решений пока constraint-level/future-level, design-doc должен честно различать:

- accepted invariant;
- current design;
- future requirement;
- unresolved detail.

Не писать так, будто всё уже implementable, если решение пока является архитектурным ограничением.

---

## Последствия

### Положительные

- USER.MCP получает документационную форму, соответствующую ширине проекта.
- `docs/design/` становится текущей архитектурной поверхностью.
- ADR занимают правильное место: происхождение и rationale, а не скрытый current truth.
- Зоны могут иметь разную глубину без искажения всей системы.
- Зрелые механические части PKMS-design можно сохранить без перегруза overview.
- Исполнитель получает понятный вход: сначала overview, затем нужный zone-doc.

### Отрицательные / цена

- Документов становится больше.
- Нужно поддерживать ссылки между зонами.
- Нужно следить, чтобы `00-overview.md` не распух обратно в монолит.
- Нужно явно разрешать расхождения между ADR и design, чтобы не возник silent split-brain.
- Распил требует больше дисциплины, чем один файл.

### Нейтральные

- ADR не обесцениваются. Они остаются важным audit trail и rationale.
- Старый `user-mcp-design.md` не выбрасывается мгновенно; он используется как decomposition source.
- Разная глубина зон допустима, если она явно отражает зрелость решений.

---

## Правила применения

1. Не принимать текущий `user-mcp-design.md` как final baseline.
2. Не патчить его точечно как основной документ.
3. Использовать его как сырьё для распила.
4. Использовать PKMS-design как источник глубины для зрелых механических зон.
5. Интегрировать активные решения ADR в `docs/design/`, чтобы design был самодостаточен как current architecture.
6. Оставить ADR как genealogy/rationale.
7. Если design и ADR расходятся, не оставлять silent split-brain:
   - либо обновить design;
   - либо пометить ADR как amended/superseded/integrated;
   - либо явно поставить TODO(resolve).
8. `00-overview.md` должен быть картой, не спецификацией.
9. Детальные zone-docs должны сохранять глубину там, где она уже была достигнута.
10. Менее зрелые зоны должны честно маркировать unresolved/future details.

---

## Acceptance criteria

1. Существует `docs/design/` с зональной структурой.
2. `00-overview.md` читается самостоятельно и объясняет USER.MCP без знания PKMS-design.
3. `00-overview.md` не содержит полной спецификации raw/sidecar, command contour или Exchange.
4. `04-capture-and-raw.md` сохраняет глубину PKMS-design по raw/sidecar/capture.
5. `05-command-contour.md` сохраняет глубину PKMS-design по command/verification/risk-tier.
6. `07-my-context.md` сохраняет глубину Fast/Slow-Path и round-trip.
7. `08-storage-topology.md` сохраняет глубину repo/storage/guard boundaries.
8. `06-exchange.md` ясно различает current design, accepted constraints и future requirements.
9. ADR больше не являются primary operational source после интеграции решений в design.
10. Исполнитель может понять, что строить, из `docs/design/` без обязательного чтения ADR.
11. Текущий `user-mcp-design.md` удалён, архивирован или явно помечен как draft/decomposition source, чтобы не конкурировать с `docs/design/`.

---

## Решение

Принять `docs/design/` как текущий источник архитектуры USER.MCP.

Использовать ADR как genealogy/rationale, а не как primary operational canon.

Отказаться от монолитного `user-mcp-design.md` как final design form.

Разложить дизайн на зональные документы, сохранив глубину зрелых механических частей PKMS-design и явно маркируя незрелость зон, которые пока являются constraints/future requirements.
