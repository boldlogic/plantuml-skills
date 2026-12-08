# Диаграммы состояний и компонентов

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
