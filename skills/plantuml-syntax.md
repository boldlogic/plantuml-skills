---
name: plantuml-syntax
description: "Маршрутизатор типов и краткий индекс синтаксиса PlantUML (UML и не-UML) после выбора представления. Use when: вопрос какой тип диаграммы PlantUML взять или где искать синтаксис при невыбранном типе. Do not use: sequence или C4 уже выбраны и идёт генерация по контракту типа."
allowed-tools: Read, Glob, Grep
---

# Справочник по синтаксису PlantUML

Сначала [общие правила моделирования](diagram-modeling.md): порядок работы, выбор представления, источники и объём проверки. Этот файл даёт синтаксис PlantUML после выбора представления. Специальные правила загружай только для выбранного типа.

| Вопрос / тип | Правила модели | Синтаксис |
| --- | --- | --- |
| Взаимодействия, слои, алгоритм на sequence | [plantuml-sequence](plantuml-sequence.md) | [sequence-syntax](sequence-syntax.md) |
| Алгоритм API или функции | [plantuml-activity](plantuml-activity.md) | тот же файл |
| C4 L1–L3, deployment, dynamic | [c4-plantuml](c4-plantuml.md) | [c4-syntax](c4-syntax.md) |
| ER | [plantuml-er](plantuml-er.md) | [plantuml-special](plantuml-special.md) |
| State, component, deployment UML | [plantuml-state-component](plantuml-state-component.md) | тот же файл |
| Сеть, DFD, BPMN | [plantuml-state-component](plantuml-state-component.md) | при необходимости тот же файл |
| Оформление, JAR, сервер | [plantuml-setup](plantuml-setup.md) | тот же файл |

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

| Скилл | Содержание | Когда подгружать |
| --- | --- | --- |
| [sequence-syntax](sequence-syntax.md) | Участники, стрелки, активация, группы, заметки | Диаграммы последовательностей |
| [plantuml-class](plantuml-class.md) | Классы, видимость, связи, мощности | Диаграммы классов |
| [plantuml-activity](plantuml-activity.md) | Условия, дорожки, fork/join | Диаграммы деятельности |
| [plantuml-state-component](plantuml-state-component.md) | Автоматы состояний, компоненты, развёртывание, сети | Состояния / компоненты / развёртывание / сети |
| [c4-syntax](c4-syntax.md) | C4 context, container, component | Архитектурные C4-диаграммы |
| [plantuml-er](plantuml-er.md) | ER по уровням | Модель данных ER |
| [plantuml-special](plantuml-special.md) | entity/JSON/MindMap/Gantt | Синтаксис не-UML |
| [plantuml-setup](plantuml-setup.md) | Skinparam, темы, установка | Оформление и установка PlantUML |

---

## Расширения файлов

| Расширение | Описание |
| --- | --- |
| `.puml` | Стандартный файл PlantUML |
| `.plantuml` | Альтернативное расширение |
| `.pu` | Короткое расширение |
| `.iuml` | Файл для include |

---

Для установки и рендера см. [plantuml-setup](plantuml-setup.md).

## Связанные скиллы

- [diagram-modeling](diagram-modeling.md), [plantuml-sequence](plantuml-sequence.md), [c4-plantuml](c4-plantuml.md)
- [plantuml-activity](plantuml-activity.md), [plantuml-class](plantuml-class.md), [plantuml-state-component](plantuml-state-component.md), [plantuml-er](plantuml-er.md), [plantuml-special](plantuml-special.md)
- [plantuml-setup](plantuml-setup.md), [sequence-syntax](sequence-syntax.md), [c4-syntax](c4-syntax.md)
