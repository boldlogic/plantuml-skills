---
name: plantuml-class
description: "Диаграммы классов PlantUML: видимость, связи, мощности, стереотипы для ООП и доменной структуры классов. Use when: class diagram, ООП, модель типов/классов. Do not use: ER/физическая БД (plantuml-special); C4."
---

# Синтаксис диаграмм классов

Диаграммы классов отображают объектно-ориентированную структуру.

## Определение класса

```plantuml
@startuml
class User {
    - id: UUID
    - email: String
    # passwordHash: String
    + name: String
    --
    + authenticate(password: String): Boolean
    + updateProfile(data: ProfileData): void
    - hashPassword(password: String): String
}
@enduml
```

## Модификаторы видимости

| Символ | Значение |
| --- | --- |
| `-` | private |
| `+` | public |
| `#` | protected |
| `~` | package |

## Связи

```plantuml
@startuml
Class01 <|-- Class02 : Наследование
Class03 *-- Class04 : Композиция
Class05 o-- Class06 : Агрегация
Class07 --> Class08 : Ассоциация
Class09 -- Class10 : Связь
Class11 ..> Class12 : Зависимость
Class13 ..|> Class14 : Реализация
Class15 -- Class16 : Ассоциация
@enduml
```

| Символ | Связь |
| --- | --- |
| `<\|--` | Наследование (extends) |
| `*--` | Композиция (содержит, общий жизненный цикл) |
| `o--` | Агрегация (содержит, независимый жизненный цикл) |
| `-->` | Ассоциация (использует) |
| `..>` | Зависимость (временное использование) |
| `..\|>` | Реализация (implements) |

## Мощность (кардинальность)

```plantuml
@startuml
Customer "1" --> "*" Order : оформляет
Order "1" --> "1..*" LineItem : содержит
Product "0..1" --> "*" Review : имеет
@enduml
```

## Стереотипы и заметки

```plantuml
@startuml
class User <<Entity>>
interface UserRepository <<Repository>>
abstract class BaseService <<Service>>

note right of User
    Основная
    сущность пользователя
end note

note "Общая заметка" as N1
User .. N1
UserRepository .. N1
@enduml
```

## Пакеты и пространства имён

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

User --> UserRepository
Order --> OrderRepository
@enduml
```

## Полный пример

```plantuml
@startuml
title Доменная модель электронной коммерции

package "Domain" {
    class User <<Entity>> {
        - id: UUID
        - email: String
        - passwordHash: String
        + name: String
        --
        + authenticate(password): Boolean
        + placeOrder(cart: Cart): Order
    }

    class Order <<Entity>> {
        - id: UUID
        - orderDate: DateTime
        - status: OrderStatus
        --
        + calculateTotal(): Money
        + cancel(): void
        + ship(): void
    }

    class OrderItem <<ValueObject>> {
        - productId: UUID
        - quantity: Integer
        - unitPrice: Money
        --
        + subtotal(): Money
    }

    class Product <<Entity>> {
        - id: UUID
        - name: String
        - price: Money
        - stock: Integer
        --
        + reserve(quantity): Boolean
        + release(quantity): void
    }

    enum OrderStatus {
        PENDING
        CONFIRMED
        SHIPPED
        DELIVERED
        CANCELLED
    }
}

User "1" --> "*" Order : оформляет
Order "1" *-- "*" OrderItem : содержит
OrderItem "*" --> "1" Product : ссылается на
Order --> OrderStatus : статус
@enduml
```

## Связанные скиллы

- [diagram-modeling](diagram-modeling.md), [plantuml-syntax](plantuml-syntax.md)
