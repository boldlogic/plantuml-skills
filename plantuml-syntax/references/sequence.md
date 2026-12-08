# Синтаксис диаграмм последовательностей

## Моделирование

Применяй [правила sequence](../../SKILL.md) и [границы активаций](../../references/sequence-activation-stack.md). Это справочник синтаксиса, а не обязательный набор участников. Условия, сообщения, инициаторы и исходы должны соответствовать источнику.


Диаграммы последовательностей показывают взаимодействие участников.

## Участники

```plantuml
@startuml
actor User
participant "Веб-сервер" as WS
entity Database
collections "Очередь сообщений" as MQ
control Controller
boundary API
@enduml
```

| Ключевое слово | Форма |
| --- | --- |
| `participant` | Прямоугольник (по умолчанию) |
| `actor` | Фигурка человека |
| `boundary` | Круг с линией |
| `control` | Круг со стрелкой |
| `entity` | Круг с подчёркиванием |
| `database` | Цилиндр |
| `collections` | Набор прямоугольников |
| `queue` | Форма очереди |

## Типы стрелок

```plantuml
@startuml
Alice -> Bob: Сплошная линия
Alice --> Bob: Пунктир
Alice ->> Bob: Тонкая стрелка
Alice -\ Bob: Полустрелка сверху
Alice -/ Bob: Полустрелка снизу
Alice ->x Bob: Потерянное сообщение
Alice -[#red]> Bob: Цветная
@enduml
```

## Активация и линии жизни

```plantuml
@startuml
participant Client
participant Server

Client -> Server: Запрос
activate Server
Server --> Client: Ответ
deactivate Server

' Краткая запись
Client -> Server ++: Запрос
Server --> Client --: Ответ

' Вложенная активация
Client -> Server ++: Внешний вызов
Server -> Server ++: Внутренний вызов
Server --> Server --: Внутренний завершён
Server --> Client --: Внешний завершён
@enduml
```

## Группы, циклы и ветвления

```plantuml
@startuml
participant User
participant API
participant DB

User -> API: Запрос

alt Успех
    API -> DB: Запрос
    DB --> API: Данные
    API --> User: 200 OK
else Ошибка
    API --> User: 500 Error
end

loop Каждые 5 секунд
    API -> DB: Проверка здоровья
end

opt Опциональный шаг
    API -> API: Логирование запроса
end

par Параллельно
    API -> Service1: Вызов 1
else Второй вызов
    API -> Service2: Вызов 2
end

critical Критическая секция
    API -> DB: Транзакция
end
@enduml
```

## Заметки

```plantuml
@startuml
participant A
participant B

A -> B: Сообщение

note left: Заметка слева
note right: Заметка справа
note over A: Заметка над A
note over A, B: Заметка над A и B
@enduml
```

## Полный пример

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
