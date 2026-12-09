---
name: c4-syntax
description: "Синтаксис C4-PlantUML: макросы Person/System/Container/Component/Rel, include, границы, стили, deployment/dynamic. Use when: нужен конкретный макрос, include или параметр C4. Do not use: выбор уровня C4 и границ системы (тогда c4-plantuml)."
---

# Справочник синтаксиса C4 в PlantUML

Полный справочник синтаксиса диаграмм C4 через stdlib C4-PlantUML.

## Содержание

1. [Типы диаграмм](#типы-диаграмм)
2. [Элементы контекста системы](#элементы-контекста-системы)
3. [Элементы контейнеров](#элементы-контейнеров)
4. [Элементы компонентов](#элементы-компонентов)
5. [Элементы развёртывания](#элементы-развёртывания)
6. [Типы связей](#типы-связей)
7. [Границы](#границы)
8. [Стили](#стили)
9. [Настройка раскладки](#настройка-раскладки)
10. [Синтаксис параметров](#синтаксис-параметров)
11. [Полные примеры](#полные-примеры)
12. [Возможности stdlib](#возможности-stdlib)

## Типы диаграмм

Каждую диаграмму начинайте с `@startuml`, `!include` нужного файла stdlib и заканчивайте `@enduml`:

| Тип | Include | Назначение |
|------|-------------|---------|
| System Context | `C4_Context.puml` | Система в окружении пользователей и внешних систем |
| Container | `C4_Container.puml` | Крупные технические блоки |
| Component | `C4_Component.puml` | Внутренние компоненты контейнера |
| Dynamic | `C4_Dynamic.puml` | Потоки запросов с нумерацией |
| Deployment | `C4_Deployment.puml` | Инфраструктура и узлы развёртывания |

Базовый URL include:

`https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/`

## Элементы контекста системы

### Person (человек)
```
Person(alias, label, ?descr)
Person_Ext(alias, label, ?descr)    # Внешний человек
```

### System (система)
```
System(alias, label, ?descr)
System_Ext(alias, label, ?descr)    # Внешняя система
SystemDb(alias, label, ?descr)      # Система-БД
SystemDb_Ext(alias, label, ?descr)  # Внешняя БД
SystemQueue(alias, label, ?descr)   # Очередь сообщений
SystemQueue_Ext(alias, label, ?descr)
```

## Элементы контейнеров

### Контейнер
```
Container(alias, label, ?techn, ?descr)
Container_Ext(alias, label, ?techn, ?descr)
ContainerDb(alias, label, ?techn, ?descr)
ContainerDb_Ext(alias, label, ?techn, ?descr)
ContainerQueue(alias, label, ?techn, ?descr)
ContainerQueue_Ext(alias, label, ?techn, ?descr)
```

## Элементы компонентов

### Компонент
```
Component(alias, label, ?techn, ?descr)
Component_Ext(alias, label, ?techn, ?descr)
ComponentDb(alias, label, ?techn, ?descr)
ComponentDb_Ext(alias, label, ?techn, ?descr)
ComponentQueue(alias, label, ?techn, ?descr)
ComponentQueue_Ext(alias, label, ?techn, ?descr)
```

## Элементы развёртывания

### Узел развёртывания
```
Deployment_Node(alias, label, ?type, ?descr) { ... }
Node(alias, label, ?type, ?descr) { ... }      # Краткая форма
Node_L(alias, label, ?type, ?descr) { ... }    # Выравнивание влево
Node_R(alias, label, ?type, ?descr) { ... }    # Выравнивание вправо
```

Узлы развёртывания можно вкладывать:
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Deployment.puml
title Nested Deployment Nodes
LAYOUT_WITH_LEGEND()

Deployment_Node(dc, "ЦОД", "Physical") {
  Deployment_Node(server, "Web Server", "Ubuntu 22.04") {
    Container(app, "Application", "Node.js", "Serves API")
  }
}
@enduml
```

## Типы связей

### Базовые связи
```
Rel(from, to, label)
Rel(from, to, label, ?techn)
Rel(from, to, label, ?techn, ?descr)
```

### Двунаправленные
```
BiRel(from, to, label)
BiRel(from, to, label, ?techn)
```

### Подсказки направления
```
Rel_U(from, to, label)    # Вверх
Rel_Up(from, to, label)   # Вверх (синоним)
Rel_D(from, to, label)    # Вниз
Rel_Down(from, to, label) # Вниз (синоним)
Rel_L(from, to, label)    # Влево
Rel_Left(from, to, label) # Влево (синоним)
Rel_R(from, to, label)    # Вправо
Rel_Right(from, to, label)# Вправо (синоним)
Rel_Back(from, to, label) # Обратное направление
```

### Связи на динамической диаграмме
```
RelIndex(index, from, to, label)
```
Примечание: параметр index игнорируется; порядок задаётся порядком объявлений.

## Границы

### Граница предприятия
```
Enterprise_Boundary(alias, label) {
  # Системы и люди
}
```

### Граница системы
```
System_Boundary(alias, label) {
  # Контейнеры
}
```

### Граница контейнера
```
Container_Boundary(alias, label) {
  # Компоненты
}
```

### Общая граница
```
Boundary(alias, label, ?type) {
  # Элементы
}
```

## Стили

### UpdateElementStyle
```
UpdateElementStyle(elementAlias, $bgColor, $fontColor, $borderColor, $shadowing, $shape)
```

Доступные параметры (все опциональны, синтаксис `$name=value`):
- `$bgColor` — цвет фона
- `$fontColor` — цвет текста
- `$borderColor` — цвет границы
- `$shadowing` — тень вкл/выкл
- `$shape` — форма элемента

### UpdateRelStyle
```
UpdateRelStyle(from, to, $textColor, $lineColor, $offsetX, $offsetY)
```

Параметры:
- `$textColor` — цвет подписи связи
- `$lineColor` — цвет линии
- `$offsetX` — сдвиг подписи по X (пиксели)
- `$offsetY` — сдвиг подписи по Y (пиксели)

**Совет:** `$offsetX` и `$offsetY` помогают при перекрывающихся подписях:
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml
LAYOUT_WITH_LEGEND()
Person(user, "Пользователь")
System(api, "API")

Rel(user, api, "Использует", "HTTPS")
UpdateRelStyle(user, api, $offsetY="-20")
@enduml
```

## Настройка раскладки

```
LAYOUT_TOP_DOWN()
LAYOUT_LEFT_RIGHT()
LAYOUT_WITH_LEGEND()
Lay_U(from, to)
Lay_D(from, to)
Lay_L(from, to)
Lay_R(from, to)
```

- `LAYOUT_*` — общее направление и легенда
- `Lay_*` — взаимное положение элементов без стрелки связи

**Пример — легенда и направление:**
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml
title Less Crowded Layout
LAYOUT_WITH_LEGEND()


Person(user, "Пользователь")
System(sys1, "System 1")
System(sys2, "System 2")
@enduml
```

## Синтаксис параметров

Два способа передать опциональные параметры:

### Позиционно (по порядку)
```
Rel(customerA, bankA, "Uses", "HTTPS")
UpdateRelStyle(customerA, bankA, "red", "blue", "-40", "60")
```

### Именованные (префикс `$`, любой порядок)
```
UpdateRelStyle(customerA, bankA, $offsetX="-40", $offsetY="60", $lineColor="blue")
```

## Полные примеры

### Пример Context
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml
title Контекст системы - Интернет-банк
LAYOUT_WITH_LEGEND()

Enterprise_Boundary(b0, "Bank") {
  Person(customer, "Banking Клиент", "Клиент со счетами")
  System(bankingSystem, "Интернет-банк", "Счета и платежи")

  Enterprise_Boundary(b1, "Internal Systems") {
    SystemDb_Ext(mainframe, "Mainframe", "Данные ядра банка")
    System_Ext(email, "E-mail System", "Microsoft Exchange")
  }
}

BiRel(customer, bankingSystem, "Использует")
Rel(bankingSystem, mainframe, "Читает и пишет", "JDBC")
Rel(bankingSystem, email, "Отправляет письма", "SMTP")
Rel(email, customer, "Отправляет письма to")

@enduml
```

### Пример Container
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title Контейнеры - Интернет-банк
LAYOUT_WITH_LEGEND()

Person(customer, "Клиент", "Клиент банка со счетами")
System_Ext(email, "E-Mail System", "Microsoft Exchange")
System_Ext(mainframe, "Mainframe Banking System", "Ядро банка")

Container_Boundary(c1, "Интернет-банк") {
  Container(spa, "Single-Page App", "JavaScript, Angular", "Интерфейс банка")
  Container(mobile, "Mobile App", "C#, Xamarin", "Мобильный банк")
  Container(api, "API Application", "Java, Spring MVC", "Банковский API")
  ContainerDb(db, "Database", "SQL Server", "Данные пользователей, logs")
}

Rel(customer, spa, "Использует", "HTTPS")
Rel(customer, mobile, "Использует")
Rel(spa, api, "Использует", "JSON/HTTPS")
Rel(mobile, api, "Использует", "JSON/HTTPS")
Rel(api, db, "Читает и пишет", "JDBC")
Rel(api, mainframe, "Использует", "XML/HTTPS")
Rel(api, email, "Отправляет письма", "SMTP")
@enduml
```

### Пример Component
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml
title Component diagram for API Application
LAYOUT_WITH_LEGEND()

Container(spa, "Single Page App", "Angular", "Интерфейс банка")
ContainerDb(db, "Database", "SQL Server", "Данные пользователей")
System_Ext(mainframe, "Mainframe", "Ядро банка")

Container_Boundary(api, "API Application") {
  Component(signIn, "Sign In Controller", "Spring MVC", "Аутентификация")
  Component(accounts, "Accounts Controller", "Spring MVC", "Операции со счетами")
  Component(security, "Security Component", "Spring Bean", "Логика auth")
  Component(facade, "Mainframe Facade", "Spring Bean", "Интеграция с mainframe")
}

Rel(spa, signIn, "Использует", "JSON/HTTPS")
Rel(spa, accounts, "Использует", "JSON/HTTPS")
Rel(signIn, security, "Использует")
Rel(accounts, facade, "Использует")
Rel(security, db, "Читает и пишет", "JDBC")
Rel(facade, mainframe, "Использует", "XML/HTTPS")
@enduml
```

### Пример Dynamic
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Dynamic.puml
title Dynamic diagram - Вход пользователя
LAYOUT_WITH_LEGEND()

ContainerDb(db, "Database", "SQL Server", "Учётные данные")
Container(spa, "Single-Page App", "Angular", "Интерфейс банка")

Container_Boundary(api, "API Application") {
  Component(signIn, "Sign In Controller", "Spring MVC", "Эндпоинт аутентификации")
  Component(security, "Security Component", "Spring Bean", "Проверка учётных данных")
}

Rel(spa, signIn, "1. Отправка учётных данных", "JSON/HTTPS")
Rel(signIn, security, "2. Проверить")
Rel(security, db, "3. Запрос пользователя", "JDBC")
@enduml
```

### Пример Deployment
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Deployment.puml
title Deployment Diagram - Production
LAYOUT_WITH_LEGEND()

Deployment_Node(mobile, "Мобильное устройство клиента", "iOS/Android") {
  Container(mobileApp, "Mobile App", "Xamarin", "Мобильный банк")
}

Deployment_Node(browser, "Браузер клиента", "Chrome/Firefox") {
  Container(spa, "SPA", "Angular", "Веб-банк")
}

Deployment_Node(dc, "ЦОД", "AWS") {
  Deployment_Node(web, "Web Tier", "EC2") {
    Container(api, "API", "Spring Boot", "Банковский API")
  }
  Deployment_Node(data, "Data Tier", "RDS") {
    ContainerDb(db, "Database", "PostgreSQL", "Банковские данные")
  }
}

Rel(mobileApp, api, "Вызовы API", "HTTPS")
Rel(spa, api, "Вызовы API", "HTTPS")
Rel(api, db, "Читает и пишет", "JDBC")
@enduml
```

### Пример: микросервисы e-commerce
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title E-commerce Platform - Container Diagram
LAYOUT_WITH_LEGEND()

Person(customer, "Клиент", "Покупатель")
Person(admin, "Админ", "Менеджер магазина")

System_Ext(payment, "Stripe", "Обработка платежей")
System_Ext(shipping, "FedEx API", "Тарифы доставки")

Container_Boundary(platform, "E-commerce Platform") {
  Container(web, "Web App", "React", "Витрина")
  Container(adminApp, "Админ Portal", "React", "Панель управления")
  Container(gateway, "API Gateway", "Kong", "Маршрутизация и auth")

  Container(orderSvc, "Order Service", "Node.js", "Обработка заказов")
  Container(productSvc, "Product Service", "Go", "Каталог товаров")
  Container(userSvc, "Пользователь Service", "Java", "Аутентификация")

  ContainerDb(orderDb, "Order DB", "PostgreSQL", "Orders")
  ContainerDb(productDb, "Product DB", "MongoDB", "Products")
  ContainerDb(userDb, "Пользователь DB", "PostgreSQL", "Users")
  ContainerDb(cache, "Cache", "Redis", "Данные сессий")
}

Rel(customer, web, "Просматривает", "HTTPS")
Rel(admin, adminApp, "Управляет", "HTTPS")
Rel(web, gateway, "Вызовы API", "JSON/HTTPS")
Rel(adminApp, gateway, "Вызовы API", "JSON/HTTPS")

Rel(gateway, orderSvc, "Маршрутизирует", "HTTP")
Rel(gateway, productSvc, "Маршрутизирует", "HTTP")
Rel(gateway, userSvc, "Маршрутизирует", "HTTP")

Rel(orderSvc, orderDb, "Читает и пишет", "SQL")
Rel(productSvc, productDb, "Читает и пишет", "MongoDB")
Rel(userSvc, userDb, "Читает и пишет", "SQL")
Rel(userSvc, cache, "Кэширует сессии", "Redis")

Rel(orderSvc, payment, "Списывает карту", "REST")
Rel(orderSvc, shipping, "Получает тарифы", "REST")

@enduml
```

### Пример: событийная архитектура
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title Event-Driven Order Processing
LAYOUT_WITH_LEGEND()

Container(orderSvc, "Order Service", "Java", "Принимает заказы")
Container(inventorySvc, "Inventory Service", "Go", "Управляет stock")
Container(paymentSvc, "Payment Service", "Node.js", "Обрабатывает платежи")
Container(notificationSvc, "Notification Service", "Python", "Шлёт email/SMS")

ContainerQueue(orderCreated, "order.created", "Kafka", "События новых заказов")
ContainerQueue(paymentProcessed, "payment.processed", "Kafka", "События платежей")
ContainerQueue(orderFulfilled, "order.fulfilled", "Kafka", "События исполнения")

Rel(orderSvc, orderCreated, "Публикует", "Avro")
Rel(inventorySvc, orderCreated, "Потребляет", "Avro")
Rel(paymentSvc, orderCreated, "Потребляет", "Avro")

Rel(paymentSvc, paymentProcessed, "Публикует", "Avro")
Rel(orderSvc, paymentProcessed, "Потребляет", "Avro")

Rel(inventorySvc, orderFulfilled, "Публикует", "Avro")
Rel(notificationSvc, orderFulfilled, "Потребляет", "Avro")

@enduml
```

### Пример: развёртывание в AWS
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Deployment.puml
title Production Deployment - AWS
LAYOUT_WITH_LEGEND()

Deployment_Node(cdn, "CloudFront", "CDN") {
  Container(static, "Static Assets", "S3", "HTML/CSS/JS")
}

Deployment_Node(vpc, "VPC", "10.0.0.0/16") {
  Deployment_Node(publicSubnet, "Public Subnet", "10.0.1.0/24") {
    Deployment_Node(alb, "Application Load Balancer", "ALB") {
      Container(lb, "Load Balancer", "AWS ALB", "Маршрутизирует traffic")
    }
  }

  Deployment_Node(privateSubnet, "Private Subnet", "10.0.2.0/24") {
    Deployment_Node(ecs, "ECS Cluster", "Fargate") {
      Container(api1, "API Instance 1", "Node.js", "REST API")
      Container(api2, "API Instance 2", "Node.js", "REST API")
    }

    Deployment_Node(rds, "RDS", "Multi-AZ") {
      ContainerDb(primary, "Primary DB", "PostgreSQL", "Main database")
      ContainerDb(replica, "Read Replica", "PostgreSQL", "Read scaling")
    }
  }
}

Rel(cdn, alb, "Пересылает requests", "HTTPS")
Rel(lb, api1, "Маршрутизирует", "HTTP")
Rel(lb, api2, "Маршрутизирует", "HTTP")
Rel(api1, primary, "Пишет to", "JDBC")
Rel(api2, replica, "Reads from", "JDBC")
@enduml
```

## Возможности stdlib

В C4-PlantUML доступны приёмы, которых нет в урезанных C4-движках:

- `LAYOUT_WITH_LEGEND()` — автолегенда типов элементов
- `AddElementTag` / `AddRelTag` — стили по тегам
- `sprite` — пользовательские иконки
- `Lay_U` / `Lay_D` / `Lay_L` / `Lay_R` — подсказки раскладки
- `link` у элементов — кликабельные ссылки в HTML-рендере

Сигнатуры берите из stdlib или из уже проверенных примеров этого навыка. Не выдумывать параметры «по памяти».

**Сложные диаграммы:** до ~15–20 элементов; при росте дробите по bounded context.

**Порядок элементов:** переставляйте строки, чтобы влиять на раскладку Graphviz.

## Учебные примеры со stdlib `<C4/...>`

Применяй [правила C4](c4-plantuml.md). Ниже краткие примеры через `!include <C4/C4_*>` (альтернатива raw GitHub URL из справочника выше).

## Правила модели

Применяй [правила C4](c4-plantuml.md): уровни по задаче, согласованные имена и границы, подтверждённые технологии. Deployment — отдельное представление, не L4. Для проверки согласованности используй связанный пример L1–L3 в этом навыке; примеры ниже иллюстрируют отдельные конструкции.


В PlantUML зрелая поддержка C4 через include-файлы.

## Контекстная диаграмма (C4 Context)

```plantuml
@startuml
!include <C4/C4_Context>

title Контекстная диаграмма системы

Person(user, "Пользователь", "Пользователь системы")
System(mySystem, "Моя система", "Основное приложение")
System_Ext(email, "Почта", "Отправка писем")
System_Ext(payment, "Платёжный шлюз", "Обработка платежей")

Rel(user, mySystem, "Использует")
Rel(mySystem, email, "Отправляет письма")
Rel(mySystem, payment, "Обрабатывает платежи")
@enduml
```

## Диаграмма контейнеров (C4 Container)

```plantuml
@startuml
!include <C4/C4_Container>

title Диаграмма контейнеров

Person(user, "Пользователь", "Конечный пользователь")

System_Boundary(boundary, "Моя система") {
    Container(web, "Веб-приложение", "React", "Интерфейс")
    Container(api, "API-сервер", "Node.js", "Бизнес-логика")
    ContainerDb(db, "База данных", "PostgreSQL", "Хранение данных")
    Container(queue, "Очередь сообщений", "RabbitMQ", "Асинхронная обработка")
    Container(worker, "Фоновый воркер", "Node.js", "Обработка задач")
}

Rel(user, web, "Использует", "HTTPS")
Rel(web, api, "Вызовы API", "REST/JSON")
Rel(api, db, "Чтение/запись", "SQL")
Rel(api, queue, "Публикация", "AMQP")
Rel(worker, queue, "Потребление", "AMQP")
Rel(worker, db, "Обновления", "SQL")
@enduml
```

## Диаграмма компонентов (C4 Component)

```plantuml
@startuml
!include <C4/C4_Component>

title Диаграмма компонентов — API-сервер

Container_Boundary(api, "API-сервер") {
    Component(auth, "Контроллер авторизации", "Express", "Аутентификация")
    Component(users, "Контроллер пользователей", "Express", "Управление пользователями")
    Component(orders, "Контроллер заказов", "Express", "Обработка заказов")
    Component(authService, "Сервис авторизации", "TypeScript", "Логика аутентификации")
    Component(userService, "Сервис пользователей", "TypeScript", "Доменная логика пользователей")
    Component(orderService, "Сервис заказов", "TypeScript", "Доменная логика заказов")
    ComponentDb(userRepo, "Репозиторий пользователей", "TypeORM", "Доступ к данным пользователей")
    ComponentDb(orderRepo, "Репозиторий заказов", "TypeORM", "Доступ к данным заказов")
}

Rel(auth, authService, "Использует")
Rel(users, userService, "Использует")
Rel(orders, orderService, "Использует")
Rel(authService, userRepo, "Использует")
Rel(userService, userRepo, "Использует")
Rel(orderService, orderRepo, "Использует")
@enduml
```

## Динамическая диаграмма (C4 Dynamic)

```plantuml
@startuml
!include <C4/C4_Dynamic>

title Динамика - вход пользователя
LAYOUT_WITH_LEGEND()

ContainerDb(db, "База данных", "PostgreSQL", "Учётные данные")
Container(spa, "SPA", "React", "Клиентский UI")

Container_Boundary(api, "API-приложение") {
    Component(signIn, "Контроллер входа", "Express", "Эндпоинт входа")
    Component(security, "Сервис безопасности", "JWT", "Проверка учётных данных")
}

Rel(spa, signIn, "1. Отправка учётных данных", "JSON/HTTPS")
Rel(signIn, security, "2. Проверить")
Rel(security, db, "3. Запрос пользователя", "SQL")
@enduml
```

## Диаграмма развёртывания (C4 Deployment)

```plantuml
@startuml
!include <C4/C4_Deployment>

title Развёртывание - Production
LAYOUT_WITH_LEGEND()

Deployment_Node(browser, "Браузер клиента", "Chrome/Firefox") {
    Container(spa, "SPA", "React", "Веб-приложение")
}

Deployment_Node(cloud, "Облако", "регион") {
    Deployment_Node(compute, "Кластер вычислений", "Fargate") {
        Container(api, "API-сервис", "Node.js", "REST API")
    }
    Deployment_Node(data, "Управляемая БД", "db.r5.large") {
        ContainerDb(db, "База данных", "PostgreSQL", "Данные приложения")
    }
}

Rel(spa, api, "Вызовы API", "HTTPS")
Rel(api, db, "Чтение/запись", "JDBC")
@enduml
```

## Краткая шпаргалка C4

```plantuml
@startuml
!include <C4/C4_Context>
Person(user, "Пользователь")
System(sys, "Система")
Rel(user, sys, "Использует")
@enduml
```

## Полный навык C4

Правила выбора уровня, антипаттерны и расширенные сюжеты: [c4-plantuml/SKILL.md](c4-plantuml.md).

## Связанные скиллы

- [c4-plantuml](c4-plantuml.md), [c4-common-mistakes](c4-common-mistakes.md), [c4-advanced-patterns](c4-advanced-patterns.md)
