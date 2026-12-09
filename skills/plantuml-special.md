---
name: plantuml-special
description: "Не-UML диаграммы PlantUML: ER, JSON, MindMap, Gantt и смежные. Use when: ER/схема данных, JSON, MindMap, Gantt или иной не-UML вид PlantUML. Do not use: class diagram; C4."
---

# Специальные диаграммы PlantUML

## Модель ER

Применяй [общие правила](diagram-modeling.md). Остальные типы этого справочника не наследуют правила ER.

- Концептуальная модель: сущности предметной области и существенные отношения; физические типы и индексы не обязательны.
- Логическая модель: атрибуты, идентификаторы, кратность и ограничения. Составной PK — единый ключ из нескольких атрибутов; одинаковые названия связанных полей не обязательны.
- Физическая модель: сверь таблицы, поля, типы, PK/FK, nullable, уникальность и существенные правила целостности с DDL и миграциями.
- Похожее имя поля не доказывает FK. Различай установленное ограничение, подтверждённое логическое отношение и гипотезу; не выводи кратность без основания.
- При ревью объясняй практическое последствие структуры. Формальная нормализация сама по себе не цель.

Готовность: модель достоверна на выбранном уровне, отношения и ограничения имеют подтверждённое основание.


Не-UML типы диаграмм, поддерживаемые PlantUML.

## Диаграмма «сущность–связь» (ER)

```plantuml
@startuml
entity User {
    * id : UUID <<PK>>
    --
    * email : String <<UK>>
    * password_hash : String
    name : String
    created_at : DateTime
}

entity Post {
    * id : UUID <<PK>>
    --
    * author_id : UUID <<FK>>
    * title : String
    content : Text
    status : String
    published_at : DateTime
}

entity Comment {
    * id : UUID <<PK>>
    --
    * post_id : UUID <<FK>>
    * user_id : UUID <<FK>>
    content : Text
    created_at : DateTime
}

entity Tag {
    * id : UUID <<PK>>
    --
    * name : String <<UK>>
}

entity PostTag {
    * post_id : UUID <<FK,PK>>
    * tag_id : UUID <<FK,PK>>
}

User ||--o{ Post : пишет
User ||--o{ Comment : пишет
Post ||--o{ Comment : имеет
Post ||--o{ PostTag : имеет
Tag ||--o{ PostTag : имеет
@enduml
```

---

## Визуализация JSON

```plantuml
@startjson
{
    "user": {
        "id": "123",
        "name": "John Doe",
        "email": "john@example.com",
        "roles": ["admin", "user"],
        "profile": {
            "avatar": "https://example.com/avatar.png",
            "bio": "Software developer"
        }
    },
    "settings": {
        "theme": "dark",
        "notifications": true
    }
}
@endjson
```

---

## Mind map

```plantuml
@startmindmap
* Проект
** Планирование
*** Требования
*** Проектирование
*** Сроки
** Разработка
*** Бэкенд
**** API
**** База данных
*** Фронтенд
**** Компоненты
**** Стили
** Тестирование
*** Модульные тесты
*** Интеграционные тесты
*** E2E
** Развёртывание
*** Staging
*** Production
@endmindmap
```

---

## Диаграмма Ганта

```plantuml
@startgantt
Project starts 2024-01-01
[Планирование] lasts 14 days
[Проектирование] lasts 21 days
[Проектирование] starts at [Планирование]'s end

[Разработка бэкенда] lasts 42 days
[Разработка бэкенда] starts at [Проектирование]'s end

[Разработка фронтенда] lasts 35 days
[Разработка фронтенда] starts at [Проектирование]'s end

[Интеграция] lasts 14 days
[Интеграция] starts at [Разработка бэкенда]'s end
[Интеграция] starts at [Разработка фронтенда]'s end

[Тестирование] lasts 21 days
[Тестирование] starts at [Интеграция]'s end

[Развёртывание] lasts 7 days
[Развёртывание] starts at [Тестирование]'s end
@endgantt
```

---

## Краткий указатель

### ER

```plantuml
@startuml
entity User {
    * id : UUID <<PK>>
    --
    * email : String <<UK>>
}
entity Post {
    * id : UUID <<PK>>
    * author_id : UUID <<FK>>
}
User ||--o{ Post : пишет
@enduml
```

### JSON

```plantuml
@startjson
{
    "key": "value",
    "array": [1, 2, 3]
}
@endjson
```

### Mind map

```plantuml
@startmindmap
* Корень
** Ветвь 1
*** Лист
** Ветвь 2
@endmindmap
```

### Гант

```plantuml
@startgantt
[Задача 1] lasts 10 days
[Задача 2] starts at [Задача 1]'s end
[Задача 2] lasts 5 days
@endgantt
```

## Связанные скиллы

- [diagram-modeling](diagram-modeling.md), [plantuml-syntax](plantuml-syntax.md)
