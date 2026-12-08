# Продвинутые паттерны C4

Паттерны для сложных архитектур: микросервисы, события, развёртывание, документирование API.

## Микросервисная архитектура

### Одна команда

Если все микросервисы принадлежат одной команде, моделируйте их как **контейнеры** внутри одной системы:

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title E-commerce Platform - Single Team
LAYOUT_WITH_LEGEND()

Person(customer, "Клиент", "Покупатель")

System_Ext(payment, "Stripe", "Payments")
System_Ext(shipping, "FedEx", "Shipping")

System_Boundary(platform, "E-commerce Platform") {
  Container(gateway, "API Gateway", "Kong", "Routing, auth, rate limiting")

  Container(orderSvc, "Order Service", "Node.js", "Обработка заказов")
  ContainerDb(orderDb, "Order DB", "PostgreSQL", "Orders")

  Container(productSvc, "Product Service", "Go", "Каталог товаров")
  ContainerDb(productDb, "Product DB", "MongoDB", "Products")

  Container(userSvc, "Пользователь Service", "Java", "Аутентификация")
  ContainerDb(userDb, "Пользователь DB", "PostgreSQL", "Users")
  ContainerDb(cache, "Cache", "Redis", "Sessions")
}

Rel(customer, gateway, "API requests", "HTTPS")
Rel(gateway, orderSvc, "Маршрутизирует", "HTTP")
Rel(gateway, productSvc, "Маршрутизирует", "HTTP")
Rel(gateway, userSvc, "Маршрутизирует", "HTTP")

Rel(orderSvc, orderDb, "Сохраняет", "SQL")
Rel(productSvc, productDb, "Сохраняет", "MongoDB")
Rel(userSvc, userDb, "Сохраняет", "SQL")
Rel(userSvc, cache, "Кэширует", "Redis")

Rel(orderSvc, payment, "Списывает", "REST")
Rel(orderSvc, shipping, "Отгружает", "REST")
@enduml
```

### Разные команды

Если микросервисы принадлежат разным командам, **выносите каждый на уровень программной системы**:

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml
title E-commerce Platform - Multi-Team
LAYOUT_WITH_LEGEND()

Person(customer, "Клиент", "Покупатель")
Person(admin, "Админ", "Менеджер магазина")

Enterprise_Boundary(company, "Acme Corp") {
  System(orderSystem, "Order System", "Team Alpha - Order lifecycle")
  System(productSystem, "Product System", "Team Beta - Catalog management")
  System(userSystem, "Пользователь System", "Team Gamma - Identity & auth")
  System(analyticsSystem, "Analytics System", "Team Delta - BI")
}

System_Ext(payment, "Stripe", "Обработка платежей")
System_Ext(warehouse, "Warehouse System", "Партнёр исполнения")

Rel(customer, orderSystem, "Оформляет заказы")
Rel(customer, productSystem, "Просматривает products")
Rel(admin, productSystem, "Управляет catalog")
Rel(admin, analyticsSystem, "Смотрит отчёты")

Rel(orderSystem, userSystem, "Аутентифицирует")
Rel(orderSystem, productSystem, "Проверяет остатки")
Rel(orderSystem, payment, "Обрабатывает платежи")
Rel(orderSystem, warehouse, "Исполняет заказы")
Rel(analyticsSystem, orderSystem, "Агрегирует данные")
@enduml
```

Дальше каждая команда делает свою диаграмму контейнеров:

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title Order System - Team Alpha
LAYOUT_WITH_LEGEND()

System_Ext(productSystem, "Product System", "Проверка остатков")
System_Ext(userSystem, "Пользователь System", "Аутентификация")
System_Ext(payment, "Stripe", "Payments")

Container_Boundary(orderSystem, "Order System") {
  Container(orderApi, "Order API", "Spring Boot", "REST-эндпоинты")
  Container(orderWorker, "Order Worker", "Spring Boot", "Асинхронная обработка")
  ContainerDb(orderDb, "Order DB", "PostgreSQL", "Данные заказов")
  ContainerQueue(orderQueue, "Order Queue", "RabbitMQ", "Очередь обработки")
}

Rel(orderApi, orderDb, "Читает и пишет", "JDBC")
Rel(orderApi, orderQueue, "Публикует", "AMQP")
Rel(orderWorker, orderQueue, "Потребляет", "AMQP")
Rel(orderWorker, orderDb, "Обновляет", "JDBC")

Rel(orderApi, userSystem, "Проверяет токены", "REST")
Rel(orderApi, productSystem, "Резервирует остаток", "REST")
Rel(orderWorker, payment, "Списывает", "REST")
@enduml
```

## Событийная архитектура

### Отдельные топики

Топики/очереди всегда — отдельные контейнеры:

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title Order Processing - Event-Driven
LAYOUT_WITH_LEGEND()

Container(orderSvc, "Order Service", "Java", "Создаёт заказы")
Container(inventorySvc, "Inventory Service", "Go", "Управляет stock")
Container(paymentSvc, "Payment Service", "Node.js", "Обрабатывает платежи")
Container(shippingSvc, "Shipping Service", "Python", "Создаёт отправления")
Container(notificationSvc, "Notification Service", "Python", "Шлёт оповещения")

ContainerQueue(orderCreated, "order.created", "Kafka", "События новых заказов")
ContainerQueue(stockReserved, "inventory.reserved", "Kafka", "События резерва")
ContainerQueue(paymentComplete, "payment.completed", "Kafka", "События платежей")
ContainerQueue(orderShipped, "order.shipped", "Kafka", "События отгрузки")

Rel(orderSvc, orderCreated, "Публикует", "Avro")

Rel(inventorySvc, orderCreated, "Потребляет", "Avro")
Rel(inventorySvc, stockReserved, "Публикует", "Avro")

Rel(paymentSvc, stockReserved, "Потребляет", "Avro")
Rel(paymentSvc, paymentComplete, "Публикует", "Avro")

Rel(shippingSvc, paymentComplete, "Потребляет", "Avro")
Rel(shippingSvc, orderShipped, "Публикует", "Avro")

Rel(notificationSvc, orderCreated, "Потребляет", "Avro")
Rel(notificationSvc, paymentComplete, "Потребляет", "Avro")
Rel(notificationSvc, orderShipped, "Потребляет", "Avro")

Rel(orderSvc, paymentComplete, "Потребляет", "Avro")
Rel(orderSvc, orderShipped, "Потребляет", "Avro")

@enduml
```

### Поток событий на Dynamic

Для последовательности событий используйте Dynamic (`C4_Dynamic.puml`):

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Dynamic.puml
title Order Processing Flow
LAYOUT_WITH_LEGEND()

Container(orderSvc, "Order Service", "Java")
Container(inventorySvc, "Inventory Service", "Go")
Container(paymentSvc, "Payment Service", "Node.js")
Container(shippingSvc, "Shipping Service", "Python")

ContainerQueue(orderCreated, "order.created", "Kafka")
ContainerQueue(stockReserved, "inventory.reserved", "Kafka")
ContainerQueue(paymentComplete, "payment.completed", "Kafka")

Rel(orderSvc, orderCreated, "1. Публикует order", "Avro")
Rel(inventorySvc, orderCreated, "2. Потребляет order", "Avro")
Rel(inventorySvc, stockReserved, "3. Публикует reservation", "Avro")
Rel(paymentSvc, stockReserved, "4. Потребляет reservation", "Avro")
Rel(paymentSvc, paymentComplete, "5. Публикует payment", "Avro")
Rel(shippingSvc, paymentComplete, "6. Потребляет payment", "Avro")
@enduml
```

### Паттерн CQRS

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title CQRS Architecture
LAYOUT_WITH_LEGEND()

Person(user, "Пользователь", "Пользователь приложения")

Container_Boundary(app, "Application") {
  Container(commandApi, "Command API", "Java", "Операции записи")
  Container(queryApi, "Query API", "Node.js", "Операции чтения")

  ContainerDb(writeDb, "Write DB", "PostgreSQL", "Источник истины")
  ContainerDb(readDb, "Read DB", "Elasticsearch", "Оптимизировано под чтение")

  ContainerQueue(events, "Domain Events", "Kafka", "Изменения состояния")
  Container(projector, "Projector", "Java", "Обновляет read-модель")
}

Rel(user, commandApi, "Commands", "HTTPS")
Rel(user, queryApi, "Запрашивает", "HTTPS")

Rel(commandApi, writeDb, "Пишет", "JDBC")
Rel(commandApi, events, "Публикует", "Avro")

Rel(projector, events, "Потребляет", "Avro")
Rel(projector, readDb, "Обновляет", "REST")

Rel(queryApi, readDb, "Запрашивает", "REST")
@enduml
```

## Паттерны развёртывания

### Продакшен в AWS

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Deployment.puml
title Production - AWS us-east-1
LAYOUT_WITH_LEGEND()

Deployment_Node(route53, "Route 53", "DNS") {
  Container(dns, "DNS", "AWS", "api.example.com")
}

Deployment_Node(cloudfront, "CloudFront", "CDN") {
  Container(cdn, "CDN", "AWS", "Static asset caching")
}

Deployment_Node(vpc, "VPC", "10.0.0.0/16") {

  Deployment_Node(public, "Public Subnets", "Multi-AZ") {
    Deployment_Node(alb, "ALB", "Application LB") {
      Container(lb, "Load Balancer", "AWS ALB", "TLS termination, routing")
    }
  }

  Deployment_Node(private, "Private Subnets", "Multi-AZ") {

    Deployment_Node(ecs, "ECS Cluster", "Fargate") {
      Container(api1, "API", "Node.js", "Instance 1")
      Container(api2, "API", "Node.js", "Instance 2")
      Container(worker1, "Worker", "Python", "Instance 1")
    }

    Deployment_Node(rds, "RDS", "db.r5.xlarge") {
      ContainerDb(primary, "Primary", "PostgreSQL 14", "Multi-AZ")
    }

    Deployment_Node(elasticache, "ElastiCache", "cache.r5.large") {
      ContainerDb(redis, "Redis", "Redis 7", "Cluster mode")
    }
  }
}

Rel(dns, cdn, "Маршрутизирует", "HTTPS")
Rel(cdn, lb, "Пересылает", "HTTPS")
Rel(lb, api1, "Маршрутизирует", "HTTP")
Rel(lb, api2, "Маршрутизирует", "HTTP")
Rel(api1, primary, "Запрашивает", "JDBC")
Rel(api2, primary, "Запрашивает", "JDBC")
Rel(api1, redis, "Кэширует", "Redis")
Rel(worker1, primary, "Обрабатывает", "JDBC")
@enduml
```

### Развёртывание в Kubernetes

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Deployment.puml
title Production - Kubernetes
LAYOUT_WITH_LEGEND()

Deployment_Node(ingress, "Ingress Controller", "nginx") {
  Container(nginx, "Nginx", "nginx-ingress", "TLS, routing")
}

Deployment_Node(cluster, "Kubernetes Cluster", "EKS 1.28") {

  Deployment_Node(nsApp, "app namespace", "Application") {

    Deployment_Node(apiDeploy, "api-deployment", "3 replicas") {
      Container(api, "API Pod", "Node.js 20", "REST API")
    }

    Deployment_Node(workerDeploy, "worker-deployment", "2 replicas") {
      Container(worker, "Worker Pod", "Python 3.11", "Background jobs")
    }
  }

  Deployment_Node(nsData, "data namespace", "Databases") {

    Deployment_Node(pgStateful, "postgres-statefulset", "HA") {
      ContainerDb(pg, "PostgreSQL", "PostgreSQL 15", "Primary + Replica")
    }

    Deployment_Node(redisStateful, "redis-statefulset", "Cluster") {
      ContainerDb(redis, "Redis", "Redis 7", "3 node cluster")
    }
  }
}

Rel(nginx, api, "Маршрутизирует /api/*", "HTTP")
Rel(api, pg, "Запрашивает", "JDBC")
Rel(api, redis, "Кэширует", "Redis")
Rel(worker, pg, "Обрабатывает", "JDBC")
@enduml
```

### Мультирегион

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Deployment.puml
title Multi-Region Active-Active
LAYOUT_WITH_LEGEND()

Deployment_Node(globalLB, "Global Load Balancer", "AWS Global Accelerator") {
  Container(glb, "GLB", "AWS", "Geographic routing")
}

Deployment_Node(usEast, "US-East-1", "Primary Region") {
  Deployment_Node(usEcs, "ECS Cluster", "Fargate") {
    Container(usApi, "API", "Node.js", "US instances")
  }
  Deployment_Node(usRds, "RDS", "Multi-AZ") {
    ContainerDb(usPrimary, "Primary DB", "PostgreSQL", "Write leader")
  }
}

Deployment_Node(euWest, "EU-West-1", "Secondary Region") {
  Deployment_Node(euEcs, "ECS Cluster", "Fargate") {
    Container(euApi, "API", "Node.js", "EU instances")
  }
  Deployment_Node(euRds, "RDS", "Read Replica") {
    ContainerDb(euReplica, "Replica DB", "PostgreSQL", "Read replica")
  }
}

Rel(glb, usApi, "US traffic", "HTTPS")
Rel(glb, euApi, "EU traffic", "HTTPS")
Rel(usApi, usPrimary, "Читает и пишет", "JDBC")
Rel(euApi, euReplica, "Reads", "JDBC")
Rel(euApi, usPrimary, "Пишет", "JDBC")
Rel(usPrimary, euReplica, "Реплицирует", "Streaming")
@enduml
```

## Паттерны документирования API

### API Gateway

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title API Gateway Architecture
LAYOUT_WITH_LEGEND()

Person(mobile, "Mobile Пользователь", "Пользователь мобильного приложения")
Person(web, "Web Пользователь", "Пользователь в браузере")
Person(partner, "Партнёр", "Внешняя интеграция")

Container(mobileApp, "Mobile App", "React Native", "Мобильный клиент")
Container(webApp, "Web App", "React", "SPA-клиент")

Container_Boundary(apiPlatform, "API Platform") {
  Container(gateway, "API Gateway", "Kong", "Auth, лимиты, маршрутизация")
  Container(bff, "BFF", "Node.js", "BFF")

  Container(userApi, "Пользователь API", "Java", "Управление пользователями")
  Container(orderApi, "Order API", "Go", "Обработка заказов")
  Container(productApi, "Product API", "Python", "Каталог товаров")
}

System_Ext(auth0, "Auth0", "Провайдер идентичности")

Rel(mobile, mobileApp, "Использует")
Rel(web, webApp, "Использует")
Rel(partner, gateway, "Вызовы API", "REST/HTTPS")

Rel(mobileApp, bff, "GraphQL", "HTTPS")
Rel(webApp, bff, "GraphQL", "HTTPS")

Rel(bff, gateway, "REST calls", "HTTP")
Rel(gateway, auth0, "Проверяет токены", "HTTPS")

Rel(gateway, userApi, "Маршрутизирует /users/*", "HTTP")
Rel(gateway, orderApi, "Маршрутизирует /orders/*", "HTTP")
Rel(gateway, productApi, "Маршрутизирует /products/*", "HTTP")
@enduml
```

### Детализация компонентов API

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml
title Order API - Component Diagram
LAYOUT_WITH_LEGEND()

Container(gateway, "API Gateway", "Kong")
ContainerDb(db, "Order DB", "PostgreSQL")
ContainerQueue(events, "Order Events", "Kafka")
System_Ext(payment, "Payment Service", "Stripe")

Container_Boundary(orderApi, "Order API") {
  Component(controller, "Order Controller", "Spring MVC", "REST-эндпоинты")
  Component(validator, "Request Validator", "Bean Validation", "Input validation")
  Component(service, "Order Service", "Spring Service", "Бизнес-логика")
  Component(paymentClient, "Payment Client", "Feign", "Stripe integration")
  Component(repository, "Order Repository", "Spring Data JPA", "Доступ к данным")
  Component(publisher, "Event Publisher", "Spring Kafka", "Event publishing")
}

Rel(gateway, controller, "HTTP requests", "JSON")
Rel(controller, validator, "Проверяет")
Rel(controller, service, "Делегирует")
Rel(service, paymentClient, "Списывает")
Rel(service, repository, "Сохраняет")
Rel(service, publisher, "Публикует events")

Rel(paymentClient, payment, "REST", "HTTPS")
Rel(repository, db, "JDBC", "SQL")
Rel(publisher, events, "Публикует", "Avro")
@enduml
```

## Дополнительные типы диаграмм

### Поток аутентификации (Dynamic)

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Dynamic.puml
title OAuth2 Authorization Code Flow
LAYOUT_WITH_LEGEND()

Container(spa, "SPA", "React", "Веб-приложение")
Container(api, "API", "Node.js", "Resource server")
System_Ext(auth0, "Auth0", "Authorization server")
ContainerDb(db, "Пользователь DB", "PostgreSQL", "Данные пользователей")

Rel(spa, auth0, "1. Redirect to /authorize")
Rel(auth0, spa, "2. Redirect with auth code")
Rel(spa, api, "3. Exchange code for tokens", "HTTPS")
Rel(api, auth0, "4. POST /oauth/token", "HTTPS")
Rel(api, spa, "5. Return access + refresh tokens")
Rel(spa, api, "6. API request with access token", "HTTPS")
Rel(api, db, "7. Fetch user data", "SQL")
@enduml
```

### Обработка ошибок

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Dynamic.puml
title Error Handling - Circuit Breaker
LAYOUT_WITH_LEGEND()

Container(api, "API", "Node.js")
Container(circuitBreaker, "Circuit Breaker", "Resilience4j")
System_Ext(payment, "Payment Service", "Stripe")
ContainerDb(fallback, "Fallback Cache", "Redis")

Rel(api, circuitBreaker, "1. Request payment")
Rel(circuitBreaker, payment, "2. Forward request", "HTTPS")
Rel(payment, circuitBreaker, "3a. Success response")
Rel(circuitBreaker, api, "4a. Return success")

Rel(payment, circuitBreaker, "3b. Timeout/Error")
Rel(circuitBreaker, fallback, "4b. Check cached response")
Rel(circuitBreaker, api, "5b. Return fallback or error")
@enduml
```

## Связка с ADR

Связывайте C4 с ADR:

### Ссылки на ADR в диаграмме

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title System Architecture
LAYOUT_WITH_LEGEND()
' See ADR-001 for API Gateway selection
' See ADR-002 for database choice
' See ADR-003 for event-driven approach

Container(gateway, "API Gateway", "Kong", "ADR-001: выбран за экосистему плагинов")
Container(api, "Order API", "Spring Boot", "Обработка заказов")
ContainerDb(db, "Order DB", "PostgreSQL", "ADR-002: нужен ACID")
ContainerQueue(events, "Events", "Kafka", "ADR-003: паттерн event sourcing")

Rel(gateway, api, "Маршрутизирует", "HTTP")
Rel(api, db, "Сохраняет", "JDBC")
Rel(api, events, "Публикует", "Avro")
@enduml
```

### Структура каталогов

Организация C4 и ADR:

```
docs/
├── architecture/
│   ├── c4-context.md
│   ├── c4-containers.md
│   ├── c4-components-order-api.md
│   ├── c4-deployment-production.md
│   └── c4-dynamic-auth-flow.md
└── decisions/
    ├── 001-api-gateway-selection.md
    ├── 002-database-selection.md
    ├── 003-event-driven-architecture.md
    └── template.md
```

## Диаграмма ландшафта систем

Обзор уровня предприятия с несколькими системами:

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml
title Enterprise System Landscape
LAYOUT_WITH_LEGEND()

Person(customer, "Клиент", "Внешний клиент")
Person(employee, "Сотрудник", "Сотрудник")
Person(partner, "Партнёр", "Бизнес-партнёр")

Enterprise_Boundary(enterprise, "Acme Corporation") {

  Boundary(customerFacing, "Клиент-Facing", "External") {
    System(ecommerce, "E-commerce Platform", "Интернет-магазин")
    System(mobile, "Mobile App", "Мобильный опыт клиента")
    System(support, "Support Portal", "Клиентский сервис")
  }

  Boundary(internal, "Internal Systems", "Operations") {
    System(erp, "ERP System", "SAP - Финансы и операции")
    System(crm, "CRM System", "Salesforce - Данные клиентов")
    System(analytics, "Analytics Platform", "BI")
  }

  Boundary(integration, "Integration Layer", "Middleware") {
    System(esb, "Integration Hub", "MuleSoft - Управление API")
    System(etl, "Data Pipeline", "Airflow - Обработка данных")
  }
}

System_Ext(payment, "Payment Gateway", "Stripe")
System_Ext(shipping, "Shipping Provider", "FedEx")
System_Ext(warehouse, "Warehouse System", "3PL Партнёр")

Rel(customer, ecommerce, "Покупает онлайн")
Rel(customer, mobile, "Пользуется приложением")
Rel(customer, support, "Обращается в поддержку")
Rel(employee, erp, "Управляет operations")
Rel(employee, crm, "Управляет customers")
Rel(partner, esb, "Интеграция по API")

Rel(ecommerce, esb, "Вызовы API")
Rel(esb, erp, "Синхронизирует заказы")
Rel(esb, crm, "Синхронизирует клиентов")
Rel(esb, payment, "Обрабатывает платежи")
Rel(esb, shipping, "Создаёт отправления")
Rel(etl, analytics, "Подаёт данные")
@enduml
```

## Краткие лучшие практики

1. **Абстракция от владения:** одна команда — контейнеры; несколько команд — системы
2. **Отдельные топики сообщений**, а не один блок «Kafka»/«RabbitMQ»
3. **Инфраструктура** — на deployment; контейнеры остаются логическими
4. **Dynamic** для сложных потоков: вход, оплата, ошибки
5. **Ссылки на ADR** — фиксируйте «почему»
6. **System landscape** для обзора всех систем и связей
7. **Одна диаграмма — одна тема**; при сложности — дробите
