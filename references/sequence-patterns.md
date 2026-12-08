# Sequence: сюжеты и опорные фрагменты

Готовые фрагменты `.puml` для **generate**, когда нужен похожий сюжет. Обычно хватает одной выдержки по номеру.

## Соглашения по сюжетам

**Ветвления и циклы**

- `opt`: один опциональный побочный фрагмент.
- `alt`: взаимоисключающие исходы.
- `loop`: у каждого уровня ясная подпись; фильтры второй строкой или в `note`. Глубокая вложенность только с подписями.

**Крупные и legacy-схемы**

- Много участников и очередей уместно как архитектурный снимок без детализации всех исключений, а не как единственный шаблон для новых фич.
- `return`, самовызовы, экстремальная вложенность часто зеркалят старый код; для новых описаний упрости, вынеси главный поток отдельно.
- Несколько файлов на один сюжет: явная актуальная версия.

**OAuth и редиректы**

- Шаг пользователя отдельным сообщением; обмен code на token и профиль отдельно.
- В схемах предпочтительнее роуты (`/path/to/{id}`), не полные URL.

**Имена файлов на диске**

Схема имён по сценарию, сервису или дате обновления, единообразно в проекте.

**Преамбула в выдержках:** обычно есть `autonumber`, `skinparam BoxPadding 10` и `skinparam sequenceMessageAlign center` (кроме намеренно другого стиля). Для подписей на стрелках в новых схемах предпочтителен **`sequenceMessageAlign`** в нижнем регистре; если рендер игнорирует выравнивание, проверь регистр в `skinparam`. 

Участников без сообщений не оставляем. Активации по возможности закрываются в той же ветке, где открыты. 

---

## Выдержка 1: интеграционный sequence

Самодостаточный фрагмент: внешний клиент, сервис, OCR/LLM, БД, фазы и активации.

```plantuml
@startuml seq_doc_pipeline_demo
title Иллюстративный конвейер: документ → распознавание → модель → хранение

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

participant "Инициатор (система)" as Init

box "Сервис обработки документов" #E8F5E9
  participant "Микросервис обработки документов" as MS
end box

box "Облачная платформа провайдера" #E3F2FD
  participant "Сервис OCR" as OCR
  participant "Сервис LLM" as LLM
end box

database "Документное хранилище" as DocStore

== Инициация процесса обработки документа ==

activate Init
Init -> Init: Инициация процесса проверки документа

Init -> Init: Перевод PDF в BASE 64

Init -> MS: POST Запрос на обработку документа
activate MS

== Отправка файлов на конвертацию в txt ==

MS -> MS: Валидация запроса

MS -> OCR: Отправка запроса на конвертацию pdf(base64)->txt\nREST API OCR (асинхронное распознавание)
activate OCR
OCR --> MS--: 200. OK. Сохраняем значение id из ответа
MS -> OCR++: Запрос результата конвертации\nREST API OCR (получение результата по operationId)
OCR --> MS: Результат конвертации
deactivate OCR
MS -> MS: Обработка ответа

== Определение типа документа ==

MS -> LLM: Запрос с вопросом 'Тип документа'
activate LLM
LLM --> MS--: Получение результата
MS -> MS: Обработка ответа

== Анализ документа ==

MS -> LLM++: Запрос к модели. Условные шаги подготовки данных\nREST API LLM
LLM --> MS: Получение результата
deactivate LLM
MS -> MS: Обработка результата

MS -> DocStore: Сохранение результата обработки в БД
activate DocStore
DocStore --> MS: …
deactivate DocStore

== Ответ инициатору ==

MS --> Init: Ответ. В body результат обработки документа
deactivate MS
Init -> Init--: Маппинг ответа

@enduml
```

---

## Выдержка 2: Операция через шлюз и объектное хранилище

Развёрнутый стиль: `actor`, `box`, нумерация, цветные `activate` для неудачных веток alt, вложенные `alt`, секции.

```plantuml
@startuml seq_gateway_delete_object

autonumber 1 1 "<color:darkgrey><b>[00]: "
skinparam BoxPadding 10
skinparam shadowing false
skinparam backgroundColor white
skinparam defaultTextAlignment center
skinparam SequenceMessageAlign center
title "Удаление объекта по идентификатору"

actor Client

box "API-шлюз" #honeydew
participant GW
end box

box "Контур распределённого хранения" #aliceblue
participant StorageNode as "Узел распределённого хранения"
collections Replicas as "Реплики хранилища"
end box

box Metrics
database DurationOperation as "Метрики длительности операций I/O"
end box

== DELETE /{id}/{file_name}==

Client -> GW: DELETE /{id}/{file_name}
activate GW #58df58

GW -> GW: Проверить путь: id, file_name
note over GW
 Проверка корректности пути:
 * Идентификатор сущности должен быть положительным числом
 * Должно быть заполнено имя файла
end note

alt Некорректный путь
 activate GW #ee0d0dff
 GW -[#ee0d0dff]-> Client: 400 Bad Request
 deactivate GW #ee0d0dff

else Корректный путь

 == Получение метаданных ресурса ==
 GW -> GW: Определить целевой узел хранения по идентификатору
 note over GW, Replicas
 Маршрутизация:
 * по идентификатору выбирается логический сегмент и конкретный узел;
 * на узле известен набор реплик; выбор реплики по согласованному правилу.
 end note

 alt Маршрут не определён
 activate GW #ee0d0dff

 GW -[#ee0d0dff]-> Client: 500 Internal Server Error
 deactivate GW

 else Маршрут определён
 GW -> GW: Найти доступные реплики узла

 alt Нет доступных реплик
 activate GW #ee0d0dff
 GW -[#ee0d0dff]-> Client: 500 Internal Server Error
 deactivate GW

 else Есть доступные реплики
 GW -> GW: Выбрать реплику по правилу балансировки

 GW -> StorageNode: GET {bucket}/info/file_header/{node_id}/{id}/{file_name}
 deactivate GW
 activate StorageNode #446af4
 activate DurationOperation #01afff

 alt Файл не найден
 StorageNode -[#ee0d0dff]-> GW: 404 Not found
 deactivate DurationOperation

 activate GW #ee0d0dff
 GW -[#ee0d0dff]-> Client: 404 Not found
 deactivate GW

 else #dafed4ff File header получен с реплики
 StorageNode --> GW: **200 OK + file header**
  deactivate StorageNode
 activate GW #58df58

 deactivate GW
  deactivate DurationOperation
 end
 end
 end

end
== Шаги удаления с реплики опущены==

@enduml
```

---

## Выдержка 3: синхронный приём и асинхронная обработка (202 + очередь)

```plantuml
@startuml sync_accept_async_process
title Создание сущности через шлюз и брокер

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

actor "Внешняя система" as Ext
participant "Сервис-шлюз" as GW
queue "Входящая очередь" as Qin
participant "Справочник программ / продуктов" as Cat
queue "Исходящие доменные события" as Qout

== Синхронный приём ==
Ext -> GW++: Создание сущности\n**POST** `{api_root}/resources`\nтело: `payload`
activate Ext
GW -> Qin++: Постановка в очередь\nrouting key: `async.accept.v1`
GW --> Ext: **202** принятие (обработка асинхронно)
deactivate Ext

== Асинхронная обработка ==

Qin -> GW: Потребление: создание\nrouting key: `async.accept.v1`
GW -> Cat++: Поиск правила по умолчанию\n**POST** `{api_root}/catalog/resolve-default`
Cat --> GW--: `rule`
GW -> Qout: Публикация следующего шага\nrouting key: `async.dispatch.v2`
deactivate GW

@enduml
```

---

## Выдержка 4a: два способа вызова одного API (`alt`)
Порядок расстановки: внешний по отношению к системе инициатор всегда отображается слева.  

```plantuml
@startuml two_ways_same_api
title Один endpoint, разные способы аутентификации клиента

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

actor Client
box Система #honeydew
participant Pr as "Прокси"
participant GW as "API-шлюз"
end box

alt Вызов через прокси
 Client -> Pr++: **POST** `/upload/{id}`\nAuthorization: {user_token}
 Pr -> GW--++: **POST** `/upload/{id}`\nAuthorization: {proxy_token}\nX-Delegated-Subject: {subject_id}
else Прямой вызов
 Client -> GW: **POST** `/upload/{id}`\nAuthorization: {user_token}
end


GW -> GW: Сопоставить субъекта запроса и политики
== остальные шаги вашего сценария ==
@enduml
```

---

## Выдержка 4b: один сценарий, разная глубина входа (`alt` + общий сервис)

Тот же приём, что в выдержке 4 (после `end` один `activate` у общего callee), но одна ветка короче (внутренний тик/джоб), другая идёт через входной адаптер, который уже получил `++` от клиента. У **сервиса сценария** не открывать полосу `++` ни в одной ветке до `end`; у **адаптера** во второй ветке не делать `Adapter -> Svc++`, пока полоса адаптера уже открыта (уже активному callee не добавлять `++` на входящей стрелке).

```plantuml
@startuml alt_tick_vs_http_same_service
title Один сценарий: фоновый тик или HTTP

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

actor Client

box Система #aliceblue
participant "HTTP адаптер" as HttpIn
participant "Сервис сценария" as Svc
participant "Планировщик" as Tick
end box

alt внутренний тик
  Tick -> Svc : run()
  activate Tick #446af4 
  activate Svc
else HTTP
  Client -> HttpIn++ #58df58: **POST** /sync
  activate Client
  HttpIn -> Svc : run()
end


Svc -> Svc : общая логика сценария



alt был HTTP
Svc-->HttpIn: результат
HttpIn --> Client-- : **200** `{status: ok}`
deactivate Client
else был внутренний тик
Svc-->Tick: результат
deactivate Svc
deactivate Tick
end

@enduml
```

---

## Выдержка 5: событие из брокера и цепочка HTTP (`opt` + downstream)

```plantuml
@startuml event_enrich_forward
title Реакция на доменное событие

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

queue Q as "Брокер"
participant GW as "Оркестратор"
participant Ref as "Справочник"
participant Out as "Адаптер выгрузки"

Q -> GW++: Событие\nrouting key: `domain.snapshot.changed.v2`\npayload: `payload`
GW -> Ref++: **GET** `{api_root}/catalog/offers/{offerRef}`
Ref --> GW--: `offer`
GW -> Out++: Передать обогащённое сообщение
Out --> GW--

opt Нужна отложенная повторная попытка
 GW -> Q: Публикация в очередь повторов\nrouting key: `async.retry.v1`
end

deactivate GW

@enduml
```

---

## Выдержка 7: оркестрация с вложенными `loop`

```plantuml
@startuml nested_loops_orchestration
title Многошаговая оценка

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

participant API as "Клиент API"
participant Orch as "Оркестратор"
participant Worker as "Исполнитель шагов"
database Store as "Хранилище правил"

API -> Orch++: `evaluate(request)`
Orch -> Store++: Загрузить набор правил
Store --> Orch--

loop Для каждого правила из набора
  Orch -> Worker++: Подготовить контекст
  Worker --> Orch--
  loop Для каждой проверки правила
    Orch -> Worker++: Выполнить проверку
    Worker --> Orch--
  end
  Orch -> Worker++: Агрегировать результат по правилу
  Worker --> Orch--
end

Orch --> API--: Итог

@enduml
```

---

## Выдержка 8: один модуль по слоям (сервис, кэш, репозиторий)

Каркас для **генерации по коду** в одном приложении: вход (планировщик, хендлер, use case), **сервис**, **кэш**, **БД**. Вся ветка «запись есть» после чтения из БД остаётся **внутри** `else`, чтобы шаги не выглядели общими для случая «пусто». Разбор ответа и валидация остаются **у сервиса**, не у участника «БД».

```plantuml
@startuml layered_service_cache_db
title Один контур: взять сущность с учётом кэша (схематично)

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

participant Entry as "Вход (планировщик / хендлер)"
participant Svc as "Сервис приложения"
participant Cache as "Кэш обращений к данным"
database DB as "БД / репозиторий"

Entry -> Svc++: запрос одной новой задачи\n(имя метода как в коде)
Svc -> Cache++: поиск по ключу
alt Промах кэша
  Cache --> Svc--: нет записи
  Svc -> DB++: выборка (SQL / API слоя данных)
  DB --> Svc--: строка или пусто
  alt Нет строки\n(«не найдено»)
    Svc --> Entry: ошибка «не найдено»
  else Строка есть
    Svc -> Cache++: записать в кэш
    Cache --> Svc--
    Svc -> Svc: разбор / валидация
    Svc --> Entry--: результат
  end
else Попадание в кэш
  Cache --> Svc++: данные из кэша
  Svc -> Svc: разбор / валидация
  Svc --> Entry--: результат
end

@enduml
```

---

## Выдержка 10: условный preflight в `opt` (лимит / класс вызывающего)

Часть проверок — только для части вызывающих (типично: заголовок, allow-list внутренних сервисов, фичефлаг). Внутри `opt` — вложенный `alt` «отказ / продолжить». При отказе в коде основная логика не выполняется; на диаграмме не помещать шаги после `opt`, противоречащие ветке отказа (вторую фазу — отдельным фрагментом).

```plantuml
@startuml opt_preflight_limit
title Условная проверка перед основной работой

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

participant Caller
participant Svc as "Сервис"
participant Lim as "Учёт лимита / очереди"

Caller -> Svc++: **GET** `{path}`

opt Вызов не из белого списка
 Svc -> Lim++: проверить лимит
 alt Лимит исчерпан
  Lim --> Svc
  Svc --> Caller--: **429** (или иной отказ)
 else Запас есть
  Lim --> Svc--++
 end
end
== основная логика ==
Svc -> Svc: основная логика после preflight
Svc --> Caller--: **200** и полезная нагрузка

@enduml
```

---

## Выдержка 11: слои монолита (транспорт → приложение → домен → данные)

`box` по слоям, цепочка до БД и ветка `alt`: неверный ввод → **4xx** с handler, иначе путь через сервис и репозиторий.

```plantuml
@startuml seq_layers_monolith
title Запрос по слоям (handler → БД)

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

actor "Клиент" as C

box "Транспорт" #E8F5E9
  participant H as "HTTP handler"
end box

box "Приложение" #FFF3E0
  participant App as "Точка входа (wiring)"
end box

box "Домен" #E3F2FD
  participant S as "Сервис"
end box

box "Данные" #F3E5F5
  participant R as "Репозиторий"
  database DB as "БД"
end box

== Входящий запрос ==

C -> H++: **GET** `{path}`

alt Входные данные невалидны
  H --> C: **4xx** (схема / параметры)
else Вход валиден
  H -> App++: вызов сценария
  App -> S++: бизнес-операция
  S -> R++: чтение или запись
  R -> DB++: SQL
  DB --> R--: строки
  R --> S--: доменная модель
  S --> App--: результат
  App --> H--: DTO
  H --> C--: **200** JSON
end

@enduml
```

---

## Выдержка 12: два независимых чтения и объединение

Когда до объединения в сервисе нужны два запроса к данным без порядка (или порядок не важен для схемы). Активации намеренно не наращиваются, чтобы не усложнять стек; при добавлении `++` сверяйся с `sequence-activation-stack.md`.

```plantuml
@startuml seq_par_two_reads
title Параллельные чтения перед объединением

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

participant S as "Сервис"
participant R as "Репозиторий"
database DB as "БД"

S -> S++: нужны сущности A и B

== чтение A ==
  S -> R++: select A
  R -> DB++: запрос
  DB --> R--: строки
  R --> S: DTO A
== чтение B ==
  S -> R: select B
  R -> DB++: запрос
  DB --> R--: строки
  R --> S--: DTO B
== объединение==

S -> S: объединить или проверить инварианты

@enduml
```
