# Диаграммы состояний и компонентов

## Выбор модели

Применяй [общие правила](../../references/diagram-modeling.md), затем только раздел нужного представления.

- **State:** выдели объект, исходное, значимые промежуточные и конечные состояния, события/операции и условия переходов. Если важен порядок действий, а не состояние объекта, выбирай activity. Для примера алгоритма показывай существенные изменения значений.
- **Component:** показывай осмысленные части и ответственность, реальные зависимости и принадлежность. Список всех файлов/классов не заменяет архитектуру. Не приписывай локальным вызовам сетевые протоколы. Для C4 используй отдельные правила уровней.
- **Deployment:** показывай узлы, экземпляры приложений, кластеры/реплики, хранилища, общие ресурсы и инфраструктурные взаимодействия в границах задачи. Различай совместное размещение и связь по сети; при сравнении вариантов сохраняй назначение компонентов. Метрики нужны только если помогают аналитическому вопросу.

Критерий готовности State — понятны изменения и причины переходов; Deployment — размещение, инфраструктурные зависимости и совместно используемые ресурсы.


## Синтаксис диаграмм состояний

Диаграммы состояний описывают конечные автоматы.

### Базовый синтаксис

```plantuml
@startuml
[*] --> Idle
Idle --> Processing : start
Processing --> Complete : finish
Processing --> Error : fail
Error --> Idle : reset
Complete --> [*]
@enduml
```

### Составные состояния

```plantuml
@startuml
[*] --> Active

state Active {
    [*] --> Running
    Running --> Paused : pause
    Paused --> Running : resume
    Running --> [*] : stop
}

Active --> Terminated : shutdown
Terminated --> [*]
@enduml
```

### Параллельные состояния

```plantuml
@startuml
[*] --> Active

state Active {
    state "Поток 1" as t1 {
        [*] --> Idle1
        Idle1 --> Running1
        Running1 --> Idle1
    }
    --
    state "Поток 2" as t2 {
        [*] --> Idle2
        Idle2 --> Running2
        Running2 --> Idle2
    }
}

Active --> [*]
@enduml
```

---

## Синтаксис диаграмм компонентов

Диаграммы компонентов показывают структуру системы.

```plantuml
@startuml
package "Фронтенд" {
    [Веб-приложение] as webapp
    [Мобильное приложение] as mobile
}

package "Бэкенд" {
    [API-шлюз] as api
    [Сервис авторизации] as auth
    [Сервис заказов] as order
    [Сервис пользователей] as user
}

package "Данные" {
    database "PostgreSQL" as db
    database "Redis" as cache
}

webapp --> api
mobile --> api
api --> auth
api --> order
api --> user
auth --> db
order --> db
user --> db
auth --> cache
@enduml
```

---

## Синтаксис диаграмм развёртывания

Диаграммы развёртывания показывают инфраструктуру.

```plantuml
@startuml
node "Веб-сервер" {
    [Nginx] as nginx
    [Приложение Node.js] as app
}

node "Сервер БД" {
    database "PostgreSQL" as db
}

cloud "AWS" {
    [Корзина S3] as s3
    [CloudFront] as cdn
}

nginx --> app
app --> db
app --> s3
cdn --> s3
@enduml
```
