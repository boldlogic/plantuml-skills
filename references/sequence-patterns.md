# Sequence: небольшие смысловые паттерны

Выбирай нужный паттерн, не копируй участников и контракты как факты о системе. Все сценарии ниже учебные. Сохраняй порядок, условия и результаты при адаптации. Полные диаграммы проверяй по [общим правилам](diagram-modeling.md).

## 1. Синхронный вызов и повторное выполнение

Вызывающий продолжает свою операцию после ответа. Оба способа активации допустимы. Ошибка: деактивировать Service на ответе Store или открыть вторую полосу Service без нового выполнения.

```plantuml
@startuml
participant Client
participant Service
database Store
Client -> Service ++: Получить сведения
Service -> Store: Прочитать запись
activate Store
Store --> Service: Запись
deactivate Store
Service -> Service: Подготовить результат
Service --> Client --: Сведения
Client -> Service: Получить обновлённые сведения
activate Service
Service --> Client: Обновлённые сведения
deactivate Service
@enduml
```

## 2. Альтернативные входы

Каждая ветвь показывает полный путь вызова общего сервиса. Ошибка: переносить начало его активации после фактического выполнения только для выравнивания команд.

```plantuml
@startuml
actor Client
participant Adapter
participant Scheduler
participant Service
alt HTTP-запрос
 Client -> Adapter ++: Запустить обработку
 Adapter -> Service ++: Обработать
 Service --> Adapter --: Результат
 Adapter --> Client --: Ответ
else Плановый запуск
 Scheduler -> Service ++: Обработать
 Service --> Scheduler --: Результат
end
@enduml
```

## 3. Приём и фоновая обработка

Принятие сообщения не равно завершению работы. У worker собственное выполнение; очередь не получает бесконечную полосу.

```plantuml
@startuml
actor Client
participant API
queue Queue
participant Worker
Client -> API ++: Создать задание
API -> Queue ++: Опубликовать задание
Queue --> API --: Принято
API --> Client --: 202, идентификатор задания
Queue ->> Worker: Доставить задание
activate Worker
Worker -> Worker: Выполнить задание
Worker ->> Queue: Подтвердить обработку
deactivate Worker
@enduml
```

## 4. Отказ и успешное продолжение

Отказ завершает операцию; успешная логика остаётся в соответствующей альтернативе. Ошибка: выполнять её после end для обоих исходов.

```plantuml
@startuml
actor Client
participant API
participant Limits
Client -> API ++: Выполнить операцию
API -> Limits ++: Проверить доступный лимит
Limits --> API --: Доступность
alt Лимит исчерпан
 API --> Client: 429
else Лимит доступен
 API -> API: Выполнить операцию
 API --> Client: 200, результат
end
deactivate API
@enduml
```

## 5. Вложенные итерации

Каждый loop называет объект перебора. Условия пропуска, выхода из группы и завершения алгоритма добавляй по источнику, не заменяя их одинаковым break.

```plantuml
@startuml
participant Caller
participant Service
participant Worker
Caller -> Service ++: Проверить группы объектов
loop Для каждой группы по приоритету
 loop Для каждого объекта группы
  Service -> Worker ++: Проверить объект
  Worker --> Service --: Результат проверки
  Service -> Service: Добавить результат в итог группы
 end
 Service -> Service: Добавить итог группы
end
Service --> Caller --: Итоги всех групп
@enduml
```

## 6. Слои и кэш

Компоненты сгруппированы по приложению; БД остаётся внешней зависимостью. Общая обработка допустима, поскольку обе ветви дают данные или отсутствие записи. Ошибка: объявлять попадание в кэш новым выполнением уже активного Service.

```plantuml
@startuml
actor Client
box Приложение
 participant Handler
 participant Service
 participant Repository
 collections Cache
end box
database DB
Client -> Handler ++: Получить объект
Handler -> Service ++: Найти объект
Service -> Cache ++: Найти по ключу
Cache --> Service --: Данные или промах
opt Промах кэша
 Service -> Repository ++: Загрузить объект
 Repository -> DB ++: Прочитать запись
 DB --> Repository --: Запись или отсутствие
 Repository --> Service --: Объект или отсутствие
 opt Объект найден
  Service -> Cache ++: Сохранить объект
  Cache --> Service --: Сохранено
 end
end
Service --> Handler --: Объект или отсутствие
alt Объект найден
 Handler --> Client: 200, объект
else Объект отсутствует
 Handler --> Client: 404
end
deactivate Handler
@enduml
```

## 7. Параллельные чтения

Используй только если чтения фактически независимы и выполняются параллельно. Ошибка: изображать последовательные обращения как par ради компоновки.

```plantuml
@startuml
actor Client
participant Service
database StoreA
database StoreB
Client -> Service ++: Получить сводку
par Первое чтение
 Service -> StoreA ++: Получить основные данные
 StoreA --> Service --: Основные данные
else Второе чтение
 Service -> StoreB ++: Получить дополнительные данные
 StoreB --> Service --: Дополнительные данные
end
Service -> Service: Объединить данные
Service --> Client --: Сводка
@enduml
```
