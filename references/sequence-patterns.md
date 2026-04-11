# Sequence: сюжеты и опорные фрагменты

**Агент:** при **generate**, если нужен **похожий** сюжет (OAuth, брокер, шлюз, вложенные `alt`) или формулировка «как в образце». Достаточно одного релевантного фрагмента выдержки и ссылки на её номер; полный файл — только по явному запросу.

Формат ответа пользователю и режимы работы: корневой `SKILL.md`. Ошибки и чеклист: [sequence-troubleshooting.md](sequence-troubleshooting.md). Синтаксис конструкций: [sequence-syntax.md](sequence-syntax.md).

## Соглашения по сюжетам (не синтаксис)

**Ветвления и циклы**

- `opt`: один опциональный побочный фрагмент.
- `alt`: взаимоисключающие исходы.
- `loop`: у каждого уровня ясная подпись; фильтры второй строкой или в `note`. Глубокая вложенность только с подписями.

**Крупные и legacy-схемы**

- Много участников и очередей уместно как архитектурный снимок, не как единственный шаблон для новых фич.
- `return`, самовызовы, экстремальная вложенность часто зеркалят старый код; для новых описаний упрости, вынеси главный поток отдельно.
- Несколько файлов на один сюжет: явная актуальная версия.

**OAuth и редиректы**

- Шаг пользователя (переход, ввод, согласие) отдельным сообщением; обмен code на token и профиль отдельно.
- В схемах плейсхолдеры (`{auth_host}`, `{idp_host}`) или роуты (`/path/to/{id}`), не полные URL.

**Имена файлов на диске**

Схема имён по сценарию, сервису или дате обновления, единообразно в проекте.

**Соответствие корневому `SKILL.md`:** в выдержках ниже есть `autonumber`, `skinparam BoxPadding 10` и `skinparam SequenceMessageAlign center` (кроме намеренно другого стиля в выдержке 2, где добавлены `shadowing`/`backgroundColor` для развёрнутого уровня). Участники без сообщений не оставляем. Активации по возможности закрываются в той же ветке, где открыты. Выдержка **8** заточена под **один модуль** (слои + кэш + «не найдено»), выдержки **3** и **6** ближе к **микросервисам** и брокеру. Выдержки **9** и **10** компактные паттерны из практики: **9** дополняет OAuth (отдельные шаги согласий), **10** условный `opt` перед работой (лимит / класс вызывающего).

---

## Выдержка 1: минимальный интеграционный sequence

Самодостаточный фрагмент: внешний клиент, сервис, OCR/LLM, БД, фазы и активации.

```plantuml
@startuml seq_doc_pipeline_demo
title Иллюстративный конвейер: документ → распознавание → модель → хранение

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

participant "Инициатор (внешняя система)" as Init

box "Сервис обработки документов" #E8F5E9
  participant "Микросервис обработки документов" as MS
end box

box "Облачная платформа провайдера" #E3F2FD
  participant "Сервис OCR" as OCR
  participant "Сервис LLM (генеративная модель)" as LLM
end box

database "Документное хранилище (плейсхолдер)" as DocStore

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

MS -> LLM++: Запрос к модели. Условные шаги подготовки данных\nREST API LLM (completion)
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
Init -> Init: Маппинг ответа
deactivate Init

@enduml
```

---

## Выдержка 2: DELETE через шлюз и объектное хранилище

Развёрнутый стиль: `actor`, `box`, нумерация, цветные `activate`, вложенные `alt`, секции.

```plantuml
@startuml seq_gateway_delete_object

autonumber 1 1 "<color:darkgrey><b>[00]: "
skinparam BoxPadding 10
skinparam shadowing false
skinparam backgroundColor white
skinparam defaultTextAlignment center
skinparam SequenceMessageAlign center
title "Удаление объекта по идентификатору (шлюз и распределённое хранилище)"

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
 Маршрутизация (детали по вашей модели данных):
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
 deactivate StorageNode
 activate GW #ee0d0dff
 GW -[#ee0d0dff]-> Client: 404 Not found
 deactivate GW

 else #dafed4ff File header получен с реплики
 StorageNode --> GW: **200 OK + file header**
 activate GW #58df58
 deactivate DurationOperation
 deactivate StorageNode
 deactivate GW

 end
 end
 end
end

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
GW -> Qin++: Постановка в очередь\nrouting key: `async.accept.v1`
GW --> Ext--: **202** принятие (обработка асинхронно)

== Асинхронная обработка ==

Qin -> GW++: Потребление: создание\nrouting key: `async.accept.v1`
GW -> Cat++: Поиск правила по умолчанию\n**POST** `{api_root}/catalog/resolve-default`
Cat --> GW--: `rule`
GW -> Qout: Публикация следующего шага\nrouting key: `async.dispatch.v2`
deactivate GW

@enduml
```

---

## Выдержка 4: редиректы и обмен с внешним IdP

```plantuml
@startuml oauth_placeholders
title Вход через внешний IdP (обзор)

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

actor User
participant Entry as "Точка входа (короткая ссылка или приложение)"
participant Auth as "Сервис авторизации (BFF)"
participant IdP as "Внешний IdP"

User -> Entry++: Переход\n`GET {entry_url}`
Entry --> User--: Редирект на `{auth_host}/login`

User -> Auth++: Открыть страницу входа
Auth --> User--: Редирект на `{idp_host}/authorize`

User -> IdP++: Экран входа и согласий
IdP --> User--: Редирект на `{auth_host}/callback?code=...`

User -> Auth++: Callback с кодом авторизации
Auth -> IdP++: Обмен code → access token
IdP --> Auth--
Auth -> IdP++: **GET** профиль (REST)
IdP --> Auth--
Auth --> User--: Редирект в приложение

@enduml
```

---

## Выдержка 5: два способа вызова одного API (`alt`)

```plantuml
@startuml two_ways_same_api
title Один endpoint, разные способы аутентификации клиента

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

actor Client
participant GW as "API-шлюз"

alt Вызов через прокси
 Client -> GW: **POST** `/upload/{id}`\nAuthorization: {proxy_token}\nX-Delegated-Subject: {subject_id}
else Прямой вызов
 Client -> GW: **POST** `/upload/{id}`\nAuthorization: {user_token}
end

activate GW
GW -> GW: Сопоставить субъекта запроса и политики
deactivate GW

@enduml
```

---

## Выдержка 6: событие из брокера и цепочка HTTP (`opt` + downstream)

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
title Многошаговая оценка (упрощённый каркас)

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

## Выдержка 8: один модуль по слоям (сервис, кэш, БД, «не найдено»)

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
  alt Нет строки\n(`sql.ErrNoRows` → доменная «не найдено»)
    Svc --> Entry--: ошибка «не найдено»
  else Строка есть
    Svc -> Cache++: записать в кэш
    Cache --> Svc--
    Svc -> Svc: разбор / валидация\n(здесь, а не на стрелках к БД)
    Svc --> Entry--: результат (задача)
  end
else Попадание в кэш
  Cache --> Svc--: данные из кэша
  Svc -> Svc: разбор / валидация
  Svc --> Entry--: результат (задача)
end

@enduml
```

---

## Выдержка 9: IdP с явными шагами «вход → согласия»

Расширяет выдержку **4**: не сливай аутентификацию и согласие в одну стрелку, если по продукту они разные действия пользователя. Плейсхолдеры хостов как в других сюжетах.

```plantuml
@startuml oauth_consent_explicit
title Внешний IdP: вход, согласия, callback

autonumber
skinparam BoxPadding 10
skinparam SequenceMessageAlign center

actor User
participant Entry as "Точка входа"
participant Auth as "BFF авторизации"
participant IdP as "Внешний IdP"

User -> Entry++: `GET {entry_url}`
Entry --> User--: редирект `{auth_host}/login`

User -> Auth++: открыть страницу входа
Auth --> User--: редирект `{idp_host}/authorize`

User -> IdP++: экран IdP
IdP --> User--: форма входа

User -> IdP: аутентификация
IdP --> User: запрос согласий (scopes)

User -> IdP: подтверждение согласий

IdP --> User--: редирект `{auth_host}/callback?code=...`

User -> Auth++: callback с кодом
Auth -> IdP++: обмен code → token
IdP --> Auth--
Auth -> IdP++: **GET** профиль
IdP --> Auth--
Auth --> User--: редирект в приложение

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

opt Вызов не из белого списка внутренних сервисов\n(условие задайте в подписи или в `note`)
 Svc -> Lim++: проверить лимит
 alt Лимит исчерпан
  Lim --> Svc--
  Svc --> Caller--: **429** (или иной отказ)
 else Запас есть
  Lim --> Svc--
 end
end

Svc -> Svc: основная логика после preflight
Svc --> Caller--: **200** и полезная нагрузка

@enduml
```
