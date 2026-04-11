# Sequence в PlantUML: синтаксис

**Агент:** открывай этот файл, когда нужно **подтвердить форму** конструкции (участник, стрелка, `alt`, `++`/`--`, `par`, `note`, `autonumber`, …). Не отсюда бери режимы `generate`/`review`/`normalize`, они только в корневом `SKILL.md`.

Если схема не рендерится или логика веток подозрительна: сначала [sequence-troubleshooting.md](sequence-troubleshooting.md). Готовые крупные куски сюжета: [sequence-patterns.md](sequence-patterns.md). Установка и `-utxt`: [plantuml-setup.md](plantuml-setup.md).

Блоки кода ниже — **учебные обрезки** (без полной преамбулы из корневого `SKILL.md`, не всегда с `autonumber`); каждый фрагмент иллюстрирует одну конструкцию. Итоговые диаграммы — по `SKILL.md` и [sequence-patterns.md](sequence-patterns.md).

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

Явно: `activate` / `deactivate`. Кратко: `++` у цели стрелки включает полосу у получателя, `--` у источника на ответе гасит полосу у отправителя.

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

`alt` / `else` / `end`, `loop` / `end`, `opt` / `end`. Один фрагмент на диаграмму надёжнее, чем склеивать всё подряд.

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

`par` / `and` / `end`, затем `critical` / `end`.

```plantuml
@startuml
participant A as "Сервис"
participant D as "БД"
participant X as "Узел X"
participant Y as "Узел Y"

par шаг 1
  A -> X: 1
and шаг 2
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

Формат номеров (цвет, префикс) задаётся аргументами `autonumber`, пример с префиксом см. [sequence-patterns.md](sequence-patterns.md), выдержка 2.

## Сквозной мини-пример

`alt` и симметричное закрытие полос.

```plantuml
@startuml
autonumber
actor User
participant FE
participant API
User -> FE++
FE -> API++
alt ок
  API --> FE: 200
else нет
  API --> FE: 401
end
deactivate API
FE --> User--
deactivate FE
@enduml
```
