---
name: slidev-plantuml
description: PlantUML для UML-диаграмм в Slidev. Использовать для сложных UML, архитектурных схем и технической документации.
---

# PlantUML в Slidev

## Модель перед размещением на слайде

Сначала [общие правила](diagram-modeling.md), затем справочник выбранного типа в [plantuml-syntax](plantuml-syntax.md); для sequence — [правила sequence](plantuml-sequence.md), для C4 — [правила C4](c4-plantuml.md).

Уменьшение диаграммы для слайда не меняет семантику модели и не должно удалять значимые условия, исходы и смысл полос выполнения. Разделяй сложную модель на согласованные представления, сохраняя термины и границы. Activity API по умолчанию — единый алгоритм; дорожки нужны для ответственности ролей процесса. Учебные примеры ниже не задают обязательные технологии и участников.

Проверь семантику и рендер, затем читаемость подписей и связей в размере слайда. Если сборка Slidev недоступна, не заявляй, что размещение проверено. В готовом слайде оставляй содержание о системе без служебных ярлыков режима.


Навык описывает использование PlantUML для UML и технических диаграмм в Slidev. PlantUML сильнее Mermaid там, где нужны классические UML и детальный контроль нотации.

## Когда использовать этот навык

- Стандартные UML-диаграммы
- Сложные диаграммы последовательностей с подробной нотацией
- Диаграммы компонентов и развёртывания
- Диаграммы прецедентов
- Диаграммы деятельности с дорожками
- C4-архитектурные диаграммы

## Подключение PlantUML

PlantUML задаётся блоком кода `plantuml`:


```plantuml
@startuml
Alice -> Bob: Привет
Bob --> Alice: Привет!
@enduml
```


## Диаграммы последовательностей

### Базовая последовательность


```plantuml
@startuml
participant User
participant "Веб-сервер" as WS
participant Database as DB

User -> WS: HTTP-запрос
activate WS
WS -> DB: SQL-запрос
activate DB
DB --> WS: Набор строк
deactivate DB
WS --> User: HTTP-ответ
deactivate WS
@enduml
```


### Типы участников


```plantuml
@startuml
actor User
boundary "API-шлюз" as API
control "Сервис авторизации" as Auth
entity "Сущность пользователя" as UE
database "PostgreSQL" as DB
collections "Кэш" as Cache
queue "Очередь сообщений" as MQ

User -> API: Запрос
API -> Auth: Проверка
Auth -> DB: Запрос
@enduml
```


### Группировка и ветвления

```plantuml
@startuml
actor User
participant Service

User -> Service: Вход

alt Валидные учётные данные
    Service --> User: Успех
else Неверные учётные данные
    Service --> User: Ошибка 401
end

opt Требуется обновить токен
    User -> Service: Обновить токен
    Service --> User: Новый токен
end

loop Проверка здоровья
    Service -> Service: Ping
end
@enduml
```
### Заметки

````markdown
```plantuml
@startuml
participant Alice
participant Bob

Alice -> Bob: Запрос
note left: Заметка\nслева

Bob --> Alice: Ответ
note right: Заметка\nсправа

note over Alice, Bob: Заметка над обоими участниками
@enduml
```
````

## Диаграммы классов

### Базовый класс

````markdown
```plantuml
@startuml
class User {
    -id: Long
    -email: String
    -password: String
    +login(): Boolean
    +logout(): void
}

class Order {
    -id: Long
    -total: BigDecimal
    +addItem(item: Item): void
    +removeItem(id: Long): void
    +checkout(): Boolean
}

User "1" --> "*" Order: оформляет
@enduml
```
````

### Интерфейсы и абстрактные классы

````markdown
```plantuml
@startuml
interface Serializable {
    +serialize(): String
}

abstract class BaseEntity {
    #id: Long
    #createdAt: DateTime
    {abstract} +validate(): Boolean
}

class User extends BaseEntity implements Serializable {
    -name: String
    +serialize(): String
    +validate(): Boolean
}
@enduml
```
````

### Связи

````markdown
```plantuml
@startuml
class A
class B
class C
class D
class E
class F

A --|> B : extends
C ..|> D : implements
E --* F : composition
G --o H : aggregation
I --> J : association
K ..> L : dependency
@enduml
```
````

### Пакеты

````markdown
```plantuml
@startuml
package "Слой домена" {
    class User
    class Order
}

package "Слой инфраструктуры" {
    class UserRepository
    class OrderRepository
}

package "Слой приложения" {
    class UserService
    class OrderService
}

UserService --> User
UserService --> UserRepository
@enduml
```
````

## Диаграммы прецедентов

````markdown
```plantuml
@startuml
left to right direction

actor Customer
actor Admin

rectangle "Система электронной коммерции" {
    usecase "Просмотр товаров" as UC1
    usecase "Добавить в корзину" as UC2
    usecase "Оформление заказа" as UC3
    usecase "Управление товарами" as UC4
    usecase "Обработка заказов" as UC5
}

Customer --> UC1
Customer --> UC2
Customer --> UC3
Admin --> UC4
Admin --> UC5

UC3 ..> UC2 : <<include>>
@enduml
```
````

## Диаграммы деятельности

### Базовый поток

````markdown
```plantuml
@startuml
start
:Получить заказ;
if (Оплата валидна?) then (да)
    :Обработать заказ;
    :Отгрузить позиции;
else (нет)
    :Уведомить клиента;
    :Отменить заказ;
endif
stop
@enduml
```
````

### Дорожки

````markdown
```plantuml
@startuml
|Клиент|
start
:Отправить заказ;
|Продажи|
:Проверить заказ;
if (Валиден?) then (да)
    |Склад|
    :Собрать позиции;
    :Упаковать;
    |Доставка|
    :Отправить посылку;
    |Клиент|
    :Получить посылку;
else (нет)
    |Продажи|
    :Отклонить заказ;
    |Клиент|
    :Получить уведомление;
endif
stop
@enduml
```
````

### Параллельная обработка

````markdown
```plantuml
@startuml
start
:Инициализация;
fork
    :Процесс A;
fork again
    :Процесс B;
fork again
    :Процесс C;
end fork
:Слияние результатов;
stop
@enduml
```
````

## Диаграммы компонентов

````markdown
```plantuml
@startuml
package "Фронтенд" {
    [React-приложение] as Web
    [Мобильное приложение] as Mobile
}

package "Бэкенд" {
    [API-шлюз]
    [Сервис авторизации]
    [Сервис пользователей]
    [Сервис заказов]
}

package "Слой данных" {
    database "PostgreSQL" as DB
    database "Redis" as Cache
    queue "RabbitMQ" as MQ
}

Web --> [API-шлюз]
Mobile --> [API-шлюз]
[API-шлюз] --> [Сервис авторизации]
[API-шлюз] --> [Сервис пользователей]
[API-шлюз] --> [Сервис заказов]
[Сервис пользователей] --> DB
[Сервис заказов] --> DB
[Сервис заказов] --> MQ
[Сервис авторизации] --> Cache
@enduml
```
````

## Диаграммы развёртывания

````markdown
```plantuml
@startuml
node "Облако AWS" {
    node "VPC" {
        node "Публичная подсеть" {
            [Балансировщик нагрузки] as LB
        }

        node "Приватная подсеть" {
            node "Кластер ECS" {
                [Контейнер API] as API
                [Контейнер воркера] as Worker
            }
        }

        node "Подсеть данных" {
            database "RDS PostgreSQL" as DB
            database "ElastiCache Redis" as Cache
        }
    }
}

actor User
User --> LB
LB --> API
API --> DB
API --> Cache
Worker --> DB
@enduml
```
````

## Диаграммы состояний

````markdown
```plantuml
@startuml
[*] --> Draft

Draft --> Submitted : submit()
Submitted --> UnderReview : startReview()
UnderReview --> Approved : approve()
UnderReview --> Rejected : reject()
Rejected --> Draft : revise()
Approved --> Published : publish()
Published --> [*]

Draft : entry / loadDraft()
Draft : exit / saveDraft()

state UnderReview {
    [*] --> Reviewing
    Reviewing --> WaitingForInfo : requestInfo()
    WaitingForInfo --> Reviewing : infoProvided()
}
@enduml
```
````

## Оформление

### Skinparam

````markdown
```plantuml
@startuml
skinparam backgroundColor #f8fafc
skinparam roundCorner 10
skinparam shadowing false

skinparam class {
    BackgroundColor #e0f2fe
    BorderColor #0284c7
    FontColor #0c4a6e
}

skinparam sequence {
    ArrowColor #0284c7
    LifeLineBorderColor #64748b
    ParticipantBackgroundColor #e0f2fe
}

class User {
    +name: String
}
@enduml
```
````

### Темы

````markdown
```plantuml
@startuml
!theme cerulean

class MyClass {
    +attribute: String
}
@enduml
```
````

Доступны темы: `cerulean`, `materia`, `minty`, `sandstone`, `sketchy-outline` и другие.

## Диаграммы C4

### Контекст

````markdown
```plantuml
@startuml
!include <C4/C4_Context>

Person(user, "Клиент", "Пользователь нашей системы")
System(system, "E-Commerce", "Платформа онлайн-продаж")
System_Ext(payment, "Платёжный шлюз", "Обработка платежей")
System_Ext(shipping, "Служба доставки", "Доставка заказов")

Rel(user, system, "Оформляет заказы")
Rel(system, payment, "Платежи через")
Rel(system, shipping, "Доставка через")
@enduml
```
````

### Контейнеры

````markdown
```plantuml
@startuml
!include <C4/C4_Container>

Person(user, "Клиент")

System_Boundary(system, "Платформа E-Commerce") {
    Container(web, "Веб-приложение", "React", "Интерфейс")
    Container(api, "API", "Node.js", "Бизнес-логика")
    ContainerDb(db, "База данных", "PostgreSQL", "Хранение данных")
    Container(queue, "Очередь", "RabbitMQ", "Асинхронная обработка")
}

Rel(user, web, "Оформляет заказ")
Rel(web, api, "Вызовы API")
Rel(api, db, "Чтение/запись")
Rel(api, queue, "Публикация")
@enduml
```
````

## Настройка

### setup/plantuml.ts

```typescript
import { definePlantUmlSetup } from '@slidev/types'

export default definePlantUmlSetup(() => {
  return {
    // URL сервера (по умолчанию — публичный сервер)
    server: 'https://www.plantuml.com/plantuml',
  }
})
```

## Mermaid и PlantUML

| Возможность | Mermaid | PlantUML |
|---------|---------|----------|
| Синтаксис | Проще | Подробнее |
| Соответствие UML | Частичное | Полное |
| Рендеринг | На клиенте | На сервере |
| C4 | Нет | Да |
| Дорожки | Нет | Да |
| Настройка оформления | Ограниченная | Широкая |

## Практические рекомендации

1. **PlantUML** — для классического UML, C4 и сложных схем
2. **Mermaid** — для простых блок-схем и быстрых набросков
3. Добавляйте **skinparam**, чтобы согласовать диаграммы с темой презентации
4. **Одна идея — одна диаграмма**: не перегружайте слайд
5. Соблюдайте **нотацию UML** — так схемы проще читать всей команде

## Формат вывода

Предоставь запрошенный слайд или блок PlantUML. Заголовок описывает предмет; пояснения добавляй, если они помогают аудитории. Отчёт о проверках оставляй вне диаграммы.

## Связанные скиллы

- [diagram-modeling](diagram-modeling.md), [plantuml-syntax](plantuml-syntax.md), [plantuml-sequence](plantuml-sequence.md), [c4-plantuml](c4-plantuml.md)
