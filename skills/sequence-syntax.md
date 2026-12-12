---
name: sequence-syntax
description: "Синтаксис PlantUML sequence: участники, стрелки, activate/++, alt/loop/opt/par, note, autonumber. Use when: явный вопрос как записать конструкцию sequence или отладка синтаксиса sequence. Do not use: обычная генерация sequence без синтаксического вопроса (тогда plantuml-sequence)."
---

# Sequence в PlantUML: синтаксис

## Моделирование

Применяй [правила sequence](plantuml-sequence.md) и раздел активаций в том же скилле. Это справочник синтаксиса, а не обязательный набор участников.

Норматив по **форме** конструкций: участник, стрелка, `alt`, `++`/`--`, `par`, `note`, `autonumber`, … Фрагменты ниже учебные, без полной преамбулы и не всегда с `autonumber`. Итоговую диаграмму собирай по контракту в [plantuml-sequence](plantuml-sequence.md) и по модели [активаций](plantuml-sequence.md). [Паттерны](sequence-patterns.md) - опциональные иллюстрации приёмов, не обязательный источник сюжета.

## Участники

| Ключевое слово | Вид на диаграмме |
| --- | --- |
| `participant` | прямоугольник (по умолчанию) |
| `actor` | человечек |
| `boundary` | круг с границей |
| `control` | круг со стрелкой |
| `entity` | круг с подчёркиванием |
| `database` | цилиндр |
| `collections` | несколько блоков |
| `queue` | очередь |

```plantuml
@startuml
actor Client
participant "Сервис" as Svc
queue "Брокер" as Q
database "БД" as DB
@enduml
```

## Рамки и фазы

Группировка участников и горизонтальные разделители потока.

```plantuml
@startuml
box "Контур A" #E8F5E9
  participant MS
end box
participant Ext

== Фаза 1 ==
Ext -> MS: вызов
== Фаза 2 ==
MS --> Ext: ответ
@enduml
```

## Стрелки

```plantuml
@startuml
Alice -> Bob: сплошная, синхронный вызов
Alice --> Bob: пунктир, ответ
Alice ->> Bob: тонкая стрелка
Alice -\ Bob: полустрелка сверху
Alice -/ Bob: полустрелка снизу
Alice ->x Bob: потерянное сообщение
Alice -[#red]> Bob: цвет линии
@enduml
```

## Активации

Явно: `activate` / `deactivate`. Кратко: `++` у цели стрелки включает полосу у получателя, `--` в суффиксе сообщения гасит полосу у отправителя (даже когда записан после имени получателя).

```plantuml
@startuml
participant C
participant S
C -> S ++: запрос
S --> C --: ответ
C -> S ++: внешний
S -> S ++: внутренний
S --> S --: конец внутреннего
S --> C --: конец внешнего
@enduml
```

## Ветвления, циклы, опциональный шаг

`alt` / `else` / `end`, `loop` / `end`, `opt` / `end`, при необходимости `break` / `end`. Комбинируй фрагменты по смыслу сценария, проверяя вложенность и пути выполнения. Не оставляй `break` без сообщений и без входа из ветки ошибки; для продолжения пайплайна после успеха удобен `opt` с условием. Семантика: [plantuml-sequence](plantuml-sequence.md).

```plantuml
@startuml
participant U as "Клиент"
participant A as "API"
participant D as "БД"

U -> A: запрос
alt успех
  A -> D: чтение
  D --> A: данные
  A --> U: 200
else ошибка
  A --> U: 500
end

loop "каждые N сек"
  A -> D: ping
end

opt аудит
  A -> A: лог
end
@enduml
```

## Параллель и critical

`par` / `else` / `end`, затем `critical` / `end`.

```plantuml
@startuml
participant A as "Сервис"
participant D as "БД"
participant X as "Узел X"
participant Y as "Узел Y"

par шаг 1
  A -> X: 1
else шаг 2
  A -> Y: 2
end

critical транзакция
  A -> D: BEGIN ... COMMIT
end
@enduml
```

## Заметки

```plantuml
@startuml
participant A
participant B
A -> B: msg
note left of A: слева
note right of B: справа
note over A: над одним
note over A, B: над двумя
@enduml
```

## Нумерация шагов

```plantuml
@startuml
autonumber
Alice -> Bob: первый
Bob --> Alice: второй
@enduml
```

Формат номеров задаётся аргументами autonumber; оформление выбирай по соглашениям проекта.

## Сквозной мини-пример

`alt` и симметричное закрытие полос.

```plantuml
@startuml
autonumber
actor User
participant FE
participant API
User -> FE++: Войти
FE -> API++: Проверить учётные данные
alt ок
  API --> FE: 200
else нет
  API --> FE: 401
end
deactivate API
FE --> User--: Результат входа
@enduml
```

## Полный учебный пример (явные activate)

```plantuml
@startuml
title Поток аутентификации
autonumber

actor User
participant "Фронтенд" as FE
participant "API-шлюз" as API
participant "Сервис авторизации" as Auth
database "БД пользователей" as DB

User -> FE: Ввод учётных данных
activate FE

FE -> API: POST /login
activate API

API -> Auth: Проверка учётных данных
activate Auth

Auth -> DB: Запрос пользователя
activate DB
DB --> Auth: Запись пользователя
deactivate DB

alt Валидные учётные данные
    Auth --> API: JWT
else Неверные учётные данные
    Auth --> API: Не авторизован
end

deactivate Auth
alt Авторизация успешна
    API --> FE: 200 OK + токен
else Отказ
    API --> FE: 401
end
deactivate API
FE --> User: Результат входа
deactivate FE
@enduml
```

## Связанные скиллы

- [plantuml-sequence](plantuml-sequence.md), [sequence-patterns](sequence-patterns.md), [plantuml-syntax](plantuml-syntax.md)
