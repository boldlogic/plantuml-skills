---
name: c4-plantuml
description: Генерация архитектурной документации по модели C4 в диаграммах PlantUML (stdlib C4-PlantUML). Использовать при запросах диаграмм архитектуры, описании системы, визуализации структуры ПО, C4 context/container/component/deployment. Триггеры: architecture diagram, C4 diagram, system context, container diagram, component diagram, deployment diagram, document architecture, visualize architecture, C4-PlantUML.
---

# Документация архитектуры C4

Генерация архитектурной документации по модели C4 в синтаксисе PlantUML (stdlib C4-PlantUML).

## Рабочий процесс

1. **Понять объём** — какие уровни C4 нужны аудитории
2. **Проанализировать кодовую базу** — найти компоненты, контейнеры и связи
3. **Построить диаграммы** — C4-PlantUML на нужных уровнях абстракции
4. **Задокументировать** — записать в Markdown с поясняющим контекстом

## Уровни диаграмм C4

Выбирайте уровень по цели документации:

| Уровень | Тип диаграммы | Аудитория | Показывает | Когда создавать |
|-------|-------------|----------|-------|----------------|
| 1 | **Context** (`C4_Context.puml`) | Все | Система + внешние акторы | Всегда (обязательно) |
| 2 | **Container** (`C4_Container.puml`) | Технические | Приложения, БД, сервисы | Всегда (обязательно) |
| 3 | **Component** (`C4_Component.puml`) | Разработчики | Внутренние компоненты | Только если добавляет ценность |
| 4 | **Deployment** (`C4_Deployment.puml`) | DevOps | Узлы инфраструктуры | Для продакшен-систем |
| - | **Dynamic** (`C4_Dynamic.puml`) | Технические | Потоки запросов (нумерация) | Для сложных сценариев |

**Главная мысль:** «Context + Container достаточно для большинства команд разработки.» Component/Code — только когда реально добавляют смысл.

## Примеры быстрого старта

### Контекст системы (уровень 1)
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml
title Контекст системы - Трекер тренировок
LAYOUT_WITH_LEGEND()

Person(user, "Пользователь", "Учёт тренировок и упражнений")
System(app, "Трекер тренировок", "Vue PWA для учёта силовых и CrossFit")
System_Ext(browser, "Браузер", "Хранит данные в IndexedDB")

Rel(user, app, "Использует")
Rel(app, browser, "Сохраняет данные в", "IndexedDB")
@enduml
```

### Диаграмма контейнеров (уровень 2)
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title Container Diagram - Трекер тренировок
LAYOUT_WITH_LEGEND()

Person(user, "Пользователь", "Учёт тренировок")

Container_Boundary(app, "Трекер тренировок PWA") {
  Container(spa, "SPA", "Vue 3, TypeScript", "Одностраничное приложение")
  Container(pinia, "State Management", "Pinia", "Состояние приложения")
  ContainerDb(indexeddb, "IndexedDB", "Dexie", "Локальное хранение тренировок")
}

Rel(user, spa, "Использует")
Rel(spa, pinia, "Читает и пишет состояние")
Rel(pinia, indexeddb, "Сохраняет", "Dexie ORM")
@enduml
```

### Диаграмма компонентов (уровень 3)
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml
title Component Diagram - Фича тренировки
LAYOUT_WITH_LEGEND()

Container(views, "Views", "Страницы Vue Router")

Container_Boundary(workout, "Фича тренировки") {
  Component(useWorkout, "useWorkout", "Composable", "Состояние выполнения тренировки")
  Component(useTimer, "useTimer", "Composable", "Автомат таймера")
  Component(workoutRepo, "WorkoutRepository", "Dexie", "Сохранение тренировок")
}

Rel(views, useWorkout, "Использует")
Rel(useWorkout, useTimer, "Управляет")
Rel(useWorkout, workoutRepo, "Сохраняет в")
@enduml
```

### Динамическая диаграмма (поток запроса)
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Dynamic.puml
title Dynamic Diagram - Вход пользователя
LAYOUT_WITH_LEGEND()

ContainerDb(db, "Database", "PostgreSQL", "Учётные данные")
Container(spa, "Single-Page App", "React", "Интерфейс банка")

Container_Boundary(api, "API Application") {
  Component(signIn, "Sign In Controller", "Express", "Эндпоинт входа")
  Component(security, "Security Service", "JWT", "Проверка учётных данных")
}

Rel(spa, signIn, "1. Отправка учётных данных", "JSON/HTTPS")
Rel(signIn, security, "2. Проверить")
Rel(security, db, "3. Запрос пользователя", "SQL")

UpdateRelStyle(spa, signIn, $textColor="blue", $offsetY="-30")
@enduml
```

### Диаграмма развёртывания
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Deployment.puml
title Deployment Diagram - Production
LAYOUT_WITH_LEGEND()

Deployment_Node(browser, "Браузер клиента", "Chrome/Firefox") {
  Container(spa, "SPA", "React", "Веб-приложение")
}

Deployment_Node(aws, "AWS Cloud", "us-east-1") {
  Deployment_Node(ecs, "ECS Cluster", "Fargate") {
    Container(api, "API-сервис", "Node.js", "REST API")
  }
  Deployment_Node(rds, "RDS", "db.r5.large") {
    ContainerDb(db, "Database", "PostgreSQL", "Данные приложения")
  }
}

Rel(spa, api, "Вызовы API", "HTTPS")
Rel(api, db, "Читает и пишет", "JDBC")
@enduml
```

## Синтаксис элементов

### Люди и системы
```
Person(alias, "Label", "Description")
Person_Ext(alias, "Label", "Description")       # Внешний человек
System(alias, "Label", "Description")
System_Ext(alias, "Label", "Description")       # Внешняя система
SystemDb(alias, "Label", "Description")         # Система-БД
SystemQueue(alias, "Label", "Description")      # Система-очередь
```

### Контейнеры
```
Container(alias, "Label", "Technology", "Description")
Container_Ext(alias, "Label", "Technology", "Description")
ContainerDb(alias, "Label", "Technology", "Description")
ContainerQueue(alias, "Label", "Technology", "Description")
```

### Компоненты
```
Component(alias, "Label", "Technology", "Description")
Component_Ext(alias, "Label", "Technology", "Description")
ComponentDb(alias, "Label", "Technology", "Description")
```

### Границы
```
Enterprise_Boundary(alias, "Label") { ... }
System_Boundary(alias, "Label") { ... }
Container_Boundary(alias, "Label") { ... }
Boundary(alias, "Label", "type") { ... }
```

### Связи
```
Rel(from, to, "Label")
Rel(from, to, "Label", "Technology")
BiRel(from, to, "Label")                        # Двунаправленная
Rel_U(from, to, "Label")                        # Вверх
Rel_D(from, to, "Label")                        # Вниз
Rel_L(from, to, "Label")                        # Влево
Rel_R(from, to, "Label")                        # Вправо
```

### Узлы развёртывания
```
Deployment_Node(alias, "Label", "Type", "Description") { ... }
Node(alias, "Label", "Type", "Description") { ... }  # Краткая форма
```

## Стили и компоновка

### Настройка раскладки
```
LAYOUT_TOP_DOWN()
LAYOUT_LEFT_RIGHT()
LAYOUT_WITH_LEGEND()
Lay_U(from, to)
Lay_D(from, to)
Lay_L(from, to)
Lay_R(from, to)
```
- `LAYOUT_TOP_DOWN()` / `LAYOUT_LEFT_RIGHT()` — направление раскладки
- `LAYOUT_WITH_LEGEND()` — легенда типов элементов
- `Lay_*` — подсказки взаимного положения без связи

### Стиль элементов
```
UpdateElementStyle(alias, $fontColor="red", $bgColor="grey", $borderColor="red")
```

### Стиль связей
```
UpdateRelStyle(from, to, $textColor="blue", $lineColor="blue", $offsetX="5", $offsetY="-10")
```
Используйте `$offsetX` и `$offsetY`, чтобы развести перекрывающиеся подписи связей.

## Лучшие практики

### Обязательные правила

1. **У каждого элемента**: имя, тип, технология (если уместно), описание
2. **Только однонаправленные стрелки** — двунаправленные дают двусмысленность
3. **Подписи связей — глаголы действия** — «отправляет письмо через», «читает из», а не просто «uses»
4. **Указывайте технологии на связях** — «JSON/HTTPS», «JDBC», «gRPC»
5. **Не больше ~20 элементов на диаграмму** — дробите сложные системы

### Ясность

1. **Начинайте с уровня 1** — контекст задаёт границы системы
2. **Одна диаграмма — один файл** — один уровень абстракции
3. **Понятные alias** — например `orderService`, а не `s1`
4. **Краткие описания** — по возможности до ~50 символов
5. **Всегда заголовок** — например «Контекст системы для [Имя системы]»

### Чего избегать

См. [references/common-mistakes.md](references/common-mistakes.md) — антипаттерны:
- Путать контейнеры (развёртываемые) и компоненты (неразвёртываемые)
- Моделировать общие библиотеки как контейнеры
- Показывать брокер сообщений одним блоком вместо отдельных топиков
- Вводить нестандартные уровни вроде «subcomponents»
- Убирать типы элементов «для упрощения»

Антипаттерны применяют при сборке диаграммы. В текст рядом с рисунком их не пересказывают: не объяснять читателю, какой уровень «достаточно» и как «правильно» обозначать шину. В сопроводительном абзаце — что за контейнер, какой вариант отвергнут, какое следствие для системы.

## Рекомендации для микросервисов

### Одна команда владеет всем
Каждый микросервис — **контейнер** (или группа контейнеров):
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title Microservices - Single Team
LAYOUT_WITH_LEGEND()

System_Boundary(platform, "E-commerce Platform") {
  Container(orderApi, "Order Service", "Spring Boot", "Обработка заказов")
  ContainerDb(orderDb, "Order DB", "PostgreSQL", "Данные заказов")
  Container(inventoryApi, "Inventory Service", "Node.js", "Stock management")
  ContainerDb(inventoryDb, "Inventory DB", "MongoDB", "Stock data")
}
@enduml
```

### Разные команды
При разделении владения выносите микросервисы на уровень **программных систем**:
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml
title Microservices - Multi-Team
LAYOUT_WITH_LEGEND()

Person(customer, "Клиент", "Оформляет заказы")
System(orderSystem, "Order System", "Team Alpha")
System(inventorySystem, "Inventory System", "Team Beta")
System(paymentSystem, "Payment System", "Team Gamma")

Rel(customer, orderSystem, "Оформляет заказы")
Rel(orderSystem, inventorySystem, "Checks stock")
Rel(orderSystem, paymentSystem, "Обрабатывает payment")
@enduml
```

### Событийная архитектура
Топики/очереди — отдельные контейнеры, а не один ящик «Kafka»:
```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
title Event-Driven Architecture
LAYOUT_WITH_LEGEND()

Container(orderService, "Order Service", "Java", "Создаёт заказы")
Container(stockService, "Stock Service", "Java", "Управляет inventory")
ContainerQueue(orderTopic, "order.created", "Kafka", "Order events")
ContainerQueue(stockTopic, "stock.reserved", "Kafka", "События остатков")

Rel(orderService, orderTopic, "Публикует to")
Rel(stockService, orderTopic, "Subscribes to")
Rel(stockService, stockTopic, "Публикует to")
Rel(orderService, stockTopic, "Subscribes to")
@enduml
```

## Куда писать вывод

Диаграмму собирают по правилам этого скилла. Сопроводительный текст — про систему, не про скилл и не про нотацию.

Архитектурная документация — в `docs/architecture/` с именами:
- `c4-context.md` — контекст системы
- `c4-containers.md` — контейнеры
- `c4-components-{feature}.md` — компоненты по фичам
- `c4-deployment.md` — развёртывание
- `c4-dynamic-{flow}.md` — динамика по конкретным потокам

## Детализация под аудиторию

| Аудитория | Рекомендуемые диаграммы |
|----------|---------------------|
| Руководство | только System Context |
| Product | Context + Container |
| Архитекторы | Context + Container + ключевые Components |
| Разработчики | все уровни по необходимости |
| DevOps | Container + Deployment |

## Ссылки

- [references/c4-syntax.md](references/c4-syntax.md) — полный синтаксис C4-PlantUML
- [references/common-mistakes.md](references/common-mistakes.md) — антипаттерны
- [references/advanced-patterns.md](references/advanced-patterns.md) — микросервисы, события, развёртывание
