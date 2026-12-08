# plantuml-skills

Навык для ассистентов: **диаграммы последовательности PlantUML** (генерация, ревью, исправление и нормализация).

Позиционирование: это слой визуализации для уже известного сценария. Навык не должен подменять собой reverse engineering по коду.

| Документ | Назначение |
|----------|------------|
| [SKILL.md](SKILL.md) | Таблица справочников, режимы, контракты |
| [Общие правила](references/diagram-modeling.md) | Нотационно-независимый каркас, выбор вида, AS-IS/TO-BE, режимы, четыре проверки |
| [Проверочные сценарии](references/diagram-validation.md) | Покрытие требований и поведенческая проверка |
| [references/sequence-activation-stack.md](references/sequence-activation-stack.md) | Стек `activate` / `++` / `--`, ветки |
| [references/sequence-troubleshooting.md](references/sequence-troubleshooting.md) | Чеклист, парсер, ветки `alt`, сверка с кодом |
| [references/sequence-syntax.md](references/sequence-syntax.md) | Синтаксис конструкций |
| [references/sequence-patterns.md](references/sequence-patterns.md) | Сюжеты и готовые фрагменты |
| [references/plantuml-setup.md](references/plantuml-setup.md) | Рендер, JAR, `-utxt`, UTF-8 |

## Соседние навыки

| Навык | Назначение |
|-------|------------|
| [c4-plantuml/](c4-plantuml/) | C4 (context, container, component, deployment, dynamic) на stdlib C4-PlantUML |
| [plantuml-syntax/](plantuml-syntax/) | Справочник синтаксиса UML и не-UML в PlantUML |
| [plantuml-ascii/](plantuml-ascii/) | Текстовый вывод `-txt` / `-utxt` |
| [slidev-plantuml/](slidev-plantuml/) | PlantUML в слайдах Slidev |
