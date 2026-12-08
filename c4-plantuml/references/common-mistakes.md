# Типичные ошибки модели C4

Здесь — частые антипаттерны при построении C4-диаграмм и примеры, как лучше.

## Ошибки уровня абстракции

### 1. Путать контейнеры и компоненты

**В чём проблема:**
Контейнеры — **развёртываемые единицы** (приложения, сервисы, БД). Компоненты — **элементы внутри контейнера**, которые отдельно не деплоятся (модули, классы, пакеты).

**Неправильно — Java-класс как контейнер:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title НЕПРАВИЛЬНО: класс как контейнер
LAYOUT_WITH_LEGEND()

Container(userController, "UserController", "Java Class", "Обрабатывает запросы пользователя")
Container(userService, "UserService", "Java Class", "Бизнес-логика")
ContainerDb(db, "Database", "PostgreSQL", "Данные пользователей")

Rel(userController, userService, "Вызывает")
Rel(userService, db, "Запрашивает")
@enduml
```

**Правильно — классы как компоненты внутри контейнера:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml
title ПРАВИЛЬНО: классы как компоненты
LAYOUT_WITH_LEGEND()

ContainerDb(db, "Database", "PostgreSQL", "Данные пользователей")

Container_Boundary(api, "Пользователь API-сервис") {
  Component(userController, "UserController", "Spring MVC", "REST-эндпоинты")
  Component(userService, "UserService", "Spring Bean", "Бизнес-логика")
  Component(userRepo, "UserRepository", "JPA", "Доступ к данным")
}

Rel(userController, userService, "Вызывает")
Rel(userService, userRepo, "Использует")
Rel(userRepo, db, "Запрашивает", "JDBC")
@enduml
```

### 2. Придумывать свои уровни абстракции

**В чём проблема:**
В C4 ровно четыре уровня. Не вводите «subcomponents», «modules» и прочие произвольные уровни.

**Неправильно:**
- Уровень 3.5: «Subcomponents»
- Уровень 2.5: «Microservice groups»
- Свои уровни вроде «packages» или «modules»

**Правильно:**
Оставайтесь в рамках Person, Software System, Container, Component. Если нужно больше детали — это уровень 4 (Code), там уместны UML class diagrams.

### 3. Расплывчатые «подсистемы»

**В чём проблема:**
«Subsystem» двусмысленно: это система, контейнер или компонент?

**Неправильно:**
```
Subsystem(orders, "Order Subsystem", "Handles orders")
```

**Правильно — конкретизируйте:**
```
System(orderSystem, "Order System", "Handles order lifecycle")
# ИЛИ
Container(orderService, "Order Service", "Java", "Order processing API")
# ИЛИ
Component(orderProcessor, "Order Processor", "Spring Bean", "Order business logic")
```

## Общие библиотеки

**В чём проблема:**
Если библиотека нарисована как контейнер, это читается как отдельно работающий сервис. Библиотеки копируются в приложения, а не деплоятся сами по себе.

**Неправильно — библиотека отдельным контейнером:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title НЕПРАВИЛЬНО: библиотека как контейнер
LAYOUT_WITH_LEGEND()

Container(serviceA, "Service A", "Java")
Container(serviceB, "Service B", "Java")
Container(sharedLib, "Shared Utils Library", "Java", "Общие утилиты")

Rel(serviceA, sharedLib, "Использует")
Rel(serviceB, sharedLib, "Использует")
@enduml
```

**Правильно — библиотека внутри каждого сервиса:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml
title ПРАВИЛЬНО: библиотека внутри каждого сервиса
LAYOUT_WITH_LEGEND()

Container_Boundary(serviceA, "Service A") {
  Component(controllerA, "Controller", "Spring MVC")
  Component(utilsA, "Shared Utils", "Java Library", "Встроенная копия")
}

Container_Boundary(serviceB, "Service B") {
  Component(controllerB, "Controller", "Spring MVC")
  Component(utilsB, "Shared Utils", "Java Library", "Встроенная копия")
}
@enduml
```

Или просто не показывайте библиотеку на архитектурных диаграммах — это деталь реализации.

## Брокеры сообщений

### Один «центральный шина»

**В чём проблема:**
Один контейнер «Kafka/RabbitMQ» даёт ложную картину «звезды» и скрывает реальные потоки данных.

**Неправильно — одна шина по центру:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title НЕПРАВИЛЬНО: одна шина сообщений
LAYOUT_WITH_LEGEND()

Container(orderSvc, "Order Service", "Java")
Container(inventorySvc, "Inventory Service", "Java")
Container(paymentSvc, "Payment Service", "Java")
ContainerQueue(kafka, "Kafka", "Поток событий", "Шина сообщений")

Rel(orderSvc, kafka, "Публикует/Subscribes")
Rel(inventorySvc, kafka, "Публикует/Subscribes")
Rel(paymentSvc, kafka, "Публикует/Subscribes")
@enduml
```

**Правильно — отдельные топики:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title ПРАВИЛЬНО: отдельные топики
LAYOUT_WITH_LEGEND()

Container(orderSvc, "Order Service", "Java", "Создаёт заказы")
Container(inventorySvc, "Inventory Service", "Java", "Управляет stock")
Container(paymentSvc, "Payment Service", "Java", "Обрабатывает платежи")

ContainerQueue(orderCreated, "order.created", "Kafka", "Новые заказы")
ContainerQueue(stockReserved, "stock.reserved", "Kafka", "События остатков")
ContainerQueue(paymentComplete, "payment.complete", "Kafka", "События платежей")

Rel(orderSvc, orderCreated, "Публикует")
Rel(inventorySvc, orderCreated, "Потребляет")
Rel(inventorySvc, stockReserved, "Публикует")
Rel(paymentSvc, stockReserved, "Потребляет")
Rel(paymentSvc, paymentComplete, "Публикует")
Rel(orderSvc, paymentComplete, "Потребляет")
@enduml
```

**Альтернатива — топики в подписях связей:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title АЛЬТЕРНАТИВА: топики в подписях связей
LAYOUT_WITH_LEGEND()

Container(orderSvc, "Order Service", "Java")
Container(inventorySvc, "Inventory Service", "Java")
Container(paymentSvc, "Payment Service", "Java")

Rel(orderSvc, inventorySvc, "order.created", "Kafka")
Rel(inventorySvc, paymentSvc, "stock.reserved", "Kafka")
Rel(paymentSvc, orderSvc, "payment.complete", "Kafka")
@enduml
```

## Внешние системы

### Внутренности внешней системы

**В чём проблема:**
Внешние системы вы не контролируете. Внутренности на диаграмме дают ложную связность и быстро устаревают.

**Неправильно — внутри Stripe и т.п.:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title НЕПРАВИЛЬНО: внутренности внешней системы
LAYOUT_WITH_LEGEND()

Container(myApp, "My App", "Node.js")

System_Boundary(stripe, "Stripe") {
  Container(stripeApi, "Stripe API", "Ruby")
  Container(stripeWorker, "Payment Worker", "Java")
  ContainerDb(stripeDb, "Payment DB", "MySQL")
}

Rel(myApp, stripeApi, "Списывает карту")
@enduml
```

**Правильно — внешняя система как чёрный ящик:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml
title ПРАВИЛЬНО: внешняя система как чёрный ящик
LAYOUT_WITH_LEGEND()

Container(myApp, "My App", "Node.js", "Бэкенд магазина")
System_Ext(stripe, "Stripe", "Обработка платежей platform")

Rel(myApp, stripe, "Обрабатывает платежи", "REST API")
@enduml
```

## Метаданные и документация на диаграмме

### 1. Убрать типы элементов

**В чём проблема:**
Убрать подписи типа Container/Component/System «для простоты» — значит добавить неоднозначность.

**Неправильно:**
```
Box(api, "API")  # Это что? System? Container? Component?
```

**Правильно:**
```
Container(api, "API Application", "Spring Boot", "REST API backend")
```

### 2. Нет описаний

**В чём проблема:**
Без описания зритель гадает о назначении.

**Неправильно:**
```
Container(svc, "Service", "Java")
```

**Правильно:**
```
Container(orderSvc, "Order Service", "Spring Boot", "Manages order lifecycle and fulfillment")
```

### 3. Общие подписи на связях

**В чём проблема:**
«Uses» / «communicates with» не говорят, какие данные и зачем.

**Неправильно:**
```
Rel(frontend, api, "Uses")
Rel(api, db, "Accesses")
```

**Правильно:**
```
Rel(frontend, api, "Fetches products, submits orders", "JSON/HTTPS")
Rel(api, db, "Reads/writes order data", "JDBC")
```

## Масштаб диаграммы

### 1. Не подстроить под аудиторию

**В чём проблема:**
Показать код уровня 4 руководству или только контекст разработчикам, которым нужна реализация.

| Аудитория | Подходящие уровни |
|----------|-------------------|
| Руководство | только уровень 1 (Context) |
| Product | уровни 1–2 |
| Архитекторы | уровни 1–3 |
| Разработчики | по необходимости все |
| DevOps | уровень 2 + Deployment |

### 2. Всегда все четыре уровня

**В чём проблема:**
Не каждой системе нужны все уровни. Уровни 3 (Component) и 4 (Code) часто не дают выгоды.

**Ориентир:**
- **Всегда:** Context (L1) и Container (L2)
- **Если полезно:** Component (L3) для сложных контейнеров
- **Редко:** Code (L4) — часто достаточно IDE

### 3. Слишком много элементов

**В чём проблема:**
20+ элементов — диаграмма нечитаема.

**Совет Simon Brown:** «Если с дюжиной блоков тяжело, не рисуйте дюжину блоков!»

**Что делать:**
- Разбить по bounded context / домену
- Отдельные диаграммы по сервисам
- Один сервис + прямые зависимости
- Несколько узких диаграмм вместо одной «всё в одном»

## Ошибки со стрелками

### 1. Двунаправленные стрелки

**В чём проблема:**
Неясно, кто инициатор и что в какую сторону течёт.

**Неправильно:**
```
BiRel(frontend, api, "Data")  # Ambiguous direction
```

**Правильно:**
```
Rel(frontend, api, "Requests products", "JSON/HTTPS")
Rel(api, frontend, "Returns product data", "JSON/HTTPS")
```

Или с точки зрения инициатора:
```
Rel(frontend, api, "Fetches products", "JSON/HTTPS")
```

### 2. Стрелки без подписей

**В чём проблема:**
Читатель гадает, что передаётся.

**Неправильно:**
```
Rel(orderSvc, paymentSvc)
```

**Правильно:**
```
Rel(orderSvc, paymentSvc, "Requests payment authorization", "gRPC")
```

## Диаграммы развёртывания

### 1. Инфраструктура на контейнерной диаграмме

**В чём проблема:**
Контейнеры — логическая архитектура, не детали инфраструктуры.

**Неправильно — инфраструктура на container-диаграмме:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title НЕПРАВИЛЬНО: инфраструктура на container-диаграмме
LAYOUT_WITH_LEGEND()

Container(api1, "API (Instance 1)", "Java", "Primary")
Container(api2, "API (Instance 2)", "Java", "Replica")
Container(api3, "API (Instance 3)", "Java", "Replica")
Container(lb, "Load Balancer", "HAProxy", "Распределяет трафик")
ContainerDb(primary, "Primary DB", "PostgreSQL", "Write")
ContainerDb(replica, "Read Replica", "PostgreSQL", "Read")
@enduml
```

**Правильно — инфраструктура в Deployment:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Deployment.puml
title ПРАВИЛЬНО: инфраструктура на deployment-диаграмме
LAYOUT_WITH_LEGEND()

Deployment_Node(lb, "Load Balancer", "AWS ALB") {
  Container(alb, "ALB", "AWS", "Распределение трафика")
}

Deployment_Node(ecs, "ECS Cluster", "Fargate") {
  Container(api1, "API Instance 1", "Spring Boot")
  Container(api2, "API Instance 2", "Spring Boot")
  Container(api3, "API Instance 3", "Spring Boot")
}

Deployment_Node(rds, "RDS", "Multi-AZ") {
  ContainerDb(primary, "Primary", "PostgreSQL")
  ContainerDb(replica, "Replica", "PostgreSQL")
}
@enduml
```

### 2. Нет контекста среды

**В чём проблема:**
На deployment-диаграмме нужно явно указать среду: production, staging, dev.

**Неправильно:**
```
title Deployment Diagram
```
(среда не названа)

**Правильно:**
```
title Deployment Diagram - Production (AWS us-east-1)
```

## Согласованность

### 1. Разная нотация в разных диаграммах

**В чём проблема:**
Разные цвета, формы или названия для одного и того же.

**Неправильно:**
- Контекст: «Payment System» (синий)
- Контейнеры: «Payment Service» (зелёный)
- Компоненты: «Payment Module» (красный)

**Правильно:**
Единые имена, цвета, стили. Гайд по стилю для команды.

### 2. Нет легенды

**В чём проблема:**
Считать, что нотация и так очевидна.

**Решение:**
Добавляйте `LAYOUT_WITH_LEGEND()` или явную легенду: цвета, фигуры, типы линий.

## Решения и диаграммы

### Процесс решения на самой диаграмме

**В чём проблема:**
Архитектурная диаграмма показывает **итог** решений, а не ход обсуждения.

**Неправильно:**
Аннотации «вариант A vs B» на диаграмме.

**Правильно:**
- Решения — в ADR отдельно
- Ссылки с диаграмм на ADR
- На диаграмме — выбранная архитектура; в ADR — почему

## Чеклист перед финалом

- [ ] У каждого элемента: имя, тип, технология (если нужно), описание
- [ ] Стрелки однонаправленные, подписи — глаголы действия
- [ ] На связях указаны технология/протокол
- [ ] Ясный конкретный заголовок диаграммы
- [ ] До 20 элементов (лучше до 15)
- [ ] Уровень соответствует аудитории
- [ ] Контейнеры развёртываемы, компоненты — нет
- [ ] Внешние системы — чёрные ящики
- [ ] Топики сообщений по отдельности, не один брокер
- [ ] В контейнерной диаграмме нет деталей инфраструктуры
- [ ] Согласовано с остальным набором диаграмм
