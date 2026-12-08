---
name: plantuml-syntax
description: Авторитетный справочник по синтаксису диаграмм PlantUML. Типы UML и не-UML, шаблоны синтаксиса, примеры и настройка для точной генерации диаграмм.
allowed-tools: Read, Glob, Grep
---

# Справочник по синтаксису PlantUML

Сначала [общие правила моделирования](../references/diagram-modeling.md): задача, предмет, абстракция, существенное, обобщение, проверка смысла, достаточность, выбор вида, AS-IS/TO-BE. Этот файл даёт синтаксис PlantUML после выбора представления. Специальные правила загружай только для выбранного типа.

| Вопрос / тип | Правила модели | Синтаксис |
| --- | --- | --- |
| Взаимодействия, слои, алгоритм на sequence | [sequence](../SKILL.md) | [sequence.md](references/sequence.md) |
| Алгоритм API или функции | [activity.md](references/activity.md) | тот же файл |
| C4 L1–L3, deployment, dynamic | [c4-plantuml](../c4-plantuml/SKILL.md) | [c4.md](references/c4.md) |
| ER | [special-diagrams.md](references/special-diagrams.md) | тот же файл |
| State, component, deployment UML | [state-component.md](references/state-component.md) | тот же файл |
| Сеть, DFD, BPMN | [process-network.md](references/process-network.md) | при необходимости state-component |
| Оформление, JAR, сервер | [plantuml-setup](../references/plantuml-setup.md) | [styling-setup.md](references/styling-setup.md) |

## Краткий указатель типов диаграмм

### Диаграммы UML

| Тип | Ключевые слова | Когда уместно |
| --- | --- | --- |
| Последовательности | `@startuml` | Взаимодействия, потоки API, протоколы |
| Прецедентов | `@startuml` | Требования, пользовательские истории |
| Классов | `@startuml` | ООП-проектирование, доменные модели |
| Деятельности | `@startuml` | Процессы, рабочие потоки |
| Компонентов | `@startuml` | Структура системы |
| Развёртывания | `@startuml` | Инфраструктура, развёртывание |
| Состояний | `@startuml` | Конечные автоматы |

### Не-UML диаграммы

| Тип | Ключевые слова | Когда уместно |
| --- | --- | --- |
| JSON | `@startjson` | Визуализация структуры JSON |
| YAML | `@startyaml` | Визуализация структуры YAML |
| Вайрфрейм | `@startsalt` | Макеты UI |
| Ганта | `@startgantt` | Сроки проектов |
| Mind map | `@startmindmap` | Иерархия идей |
| WBS | `@startwbs` | Декомпозиция работ |
| ER | `@startuml` | Схемы БД |
| C4 | `@startuml` с include C4 | Архитектура ПО |

---

## Базовый синтаксис

Любая диаграмма PlantUML оборачивается в пару тегов начала/конца:

```plantuml
@startuml
' код диаграммы здесь
@enduml
```

**Комментарии:**

- Однострочный: `' это комментарий`
- Блочный: `/' это блочный комментарий '/`

**Заголовок и подписи:**

```plantuml
@startuml
title Заголовок диаграммы
caption Подпись под диаграммой
header Колонтитул сверху
footer Колонтитул снизу

' содержимое диаграммы
@enduml
```

---

## Шпаргалка

### Последовательности

```plantuml
@startuml
participant A
participant B
A -> B: Сообщение
A <-- B: Ответ
@enduml
```

### Классы

```plantuml
@startuml
class Name {
    - private
    + public
    + method()
}
A <|-- B : extends
A *-- B : contains
@enduml
```

### Деятельности

```plantuml
@startuml
start
:Действие;
if (условие?) then (да)
    :Ветка да;
else (нет)
    :Ветка нет;
endif
stop
@enduml
```

### Состояний

```plantuml
@startuml
[*] --> State1
State1 --> State2 : событие
State2 --> [*]
@enduml
```

### Компонентов

```plantuml
@startuml
[Component1] --> [Component2]
database DB
Component2 --> DB
@enduml
```

---

## Ссылки на детали

Подробный синтаксис и полные примеры:

| Файл | Содержание | Когда подгружать |
| --- | --- | --- |
| [sequence.md](references/sequence.md) | Участники, стрелки, активация, группы, заметки | Диаграммы последовательностей |
| [class.md](references/class.md) | Классы, видимость, связи, мощности | Диаграммы классов |
| [activity.md](references/activity.md) | Условия, дорожки, fork/join | Диаграммы деятельности |
| [state-component.md](references/state-component.md) | Автоматы состояний, компоненты, развёртывание | Состояния / компоненты / развёртывание |
| [c4.md](references/c4.md) | C4 context, container, component | Архитектурные C4-диаграммы |
| [special-diagrams.md](references/special-diagrams.md) | ER, JSON, MindMap, Gantt | Не-UML диаграммы |
| [styling-setup.md](references/styling-setup.md) | Skinparam, темы, установка | Оформление и установка PlantUML |

---

## Расширения файлов

| Расширение | Описание |
| --- | --- |
| `.puml` | Стандартный файл PlantUML |
| `.plantuml` | Альтернативное расширение |
| `.pu` | Короткое расширение |
| `.iuml` | Файл для include |

---

Для установки и рендера см. [styling-setup.md](references/styling-setup.md) и [plantuml-setup](../references/plantuml-setup.md).