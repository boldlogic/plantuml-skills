---
name: sequence-patterns
description: "Смысловые паттерны PlantUML sequence: вызов/возврат, разные входы, приём и фон, ранний отказ, циклы, слои/кэш, par. Use when: нужны готовые приёмы или комбинация известных техник взаимодействия. Do not use: подгонка сюжета под каталог паттернов; первая генерация sequence без запроса приёмов."
---

# Sequence: небольшие смысловые паттерны

Паттерны ниже - иллюстрации приёмов, не обязательные шаблоны сюжета. Совпадай по приёму (вызов и возврат, разные входы, приём и фон, ранний отказ, циклы, слои, параллельность, общий сервис, пакетный отказ), а не по именам участников и домену. Можно взять 0, 1 или несколько приёмов; участники и контракты всегда из подтверждённого сценария. Если ни один заголовок не подходит, всё равно применяй [активации](plantuml-sequence.md) и семантику из [plantuml-sequence](plantuml-sequence.md). Не копируй участников и контракты примеров как факты о системе. Сохраняй порядок, условия и результаты при адаптации выбранного приёма. Полные диаграммы проверяй по [общим правилам](diagram-modeling.md).

| Приём | Смотри | Типичная ошибка |
| --- | --- | --- |
| Вызывающий остаётся активным после ответа | §1 | Снять полосу вызывающего на ответе вложенного участника |
| Повторный независимый вызов = новая полоса | §1 | Вторая полоса без нового выполнения или слияние двух вызовов |
| Общий исполнитель из разных входов | §2, §8 | Активация после фактического выполнения ради выравнивания |
| Приём запроса ≠ завершение фона | §3 | Бесконечная полоса у очереди или фон без своего выполнения |
| Отказ не смешивать с success-path после `end` | §4, §9 | Успешная логика после `end` для обоих исходов |
| Вложенные циклы и объекты итерации | §5 | Неразличимые выходы из объекта, группы и всего алгоритма |
| Слои и условный обход хранилища | §6 | Кэш или БД без собственной границы выполнения |
| Параллельные чтения | §7 | Общий возврат без раздельных завершений веток `par` |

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

## 8. Общий сервис для HTTP и фонового воркера

Два разных входа сходятся в один сервис и общий репозиторий. HTTP и фоновый запуск не смешиваются в одного инициатора. Внешнее хранилище остаётся вне `box` приложения.

```plantuml
@startuml
actor Client
box Приложение
 participant Router
 participant Handler
 participant Worker
 participant Service
 participant Repository
end box
database Store

alt HTTP-запрос
 Client -> Router ++: GET `{api_root}/objects/{id}`
 Router -> Handler ++: Маршрут обработки
 Handler -> Service ++: Получить объект
 Service -> Repository ++: Прочитать данные
 Repository -> Store ++: SELECT
 Store --> Repository --: Запись или отсутствие
 Repository --> Service --: Объект или отсутствие
 Service --> Handler --: Объект или отсутствие
 alt Объект найден
  Handler --> Router: 200, DTO
 else Объект отсутствует
  Handler --> Router: 404
 end
 deactivate Handler
 Router --> Client --: HTTP-ответ
else Фоновый запуск
 Worker -> Service ++: Актуализировать данные
 Service -> Repository ++: Прочитать изменённые записи
 Repository -> Store ++: SELECT изменений
 Store --> Repository --: Набор записей
 Repository --> Service --: Данные для актуализации
 Service -> Service: Подготовить итог обновления
 Service --> Worker --: Итог актуализации
end
@enduml
```

## 9. Плановый пакетный запуск с отказом по готовности данных

Планировщик запускает пакетную обработку. Проверка готовности данных завершает сценарий раньше. Дополнительная публикация событий остаётся в `opt`, а не изображается обязательной частью результата.

```plantuml
@startuml
participant Scheduler
database SourceA
database SourceB
participant Service
participant Mail
queue Queue

Scheduler -> Service ++: Запустить расчёт за период
Service -> SourceA ++: Получить входные данные
SourceA --> Service --: Пакет данных
Service -> SourceB ++: Получить справочные данные
SourceB --> Service --: Пакет справочников

alt Данные неполны или просрочены
 Service -> Mail ++: Отправить уведомление
 Mail --> Service --: Уведомление отправлено
 Service --> Scheduler : Расчёт не выполнен
else Данные готовы
 Service -> Service : Выполнить пакетный расчёт
 alt Требуется отдельная проверка
  Service -> Service: Отметить запись для ручной проверки
 else Проверка не требуется
  Service -> Service: Подтвердить результат расчёта
 end
 Service -> Service: Сохранить итог по периоду
 opt Публикация включена
  Service -> Queue ++: Опубликовать событие `{topic}`
  Queue --> Service --: Принято
 end
 Service --> Scheduler --: Расчёт завершён
end
deactivate Service
@enduml
```

## Связанные скиллы

- [plantuml-sequence](plantuml-sequence.md), [sequence-syntax](sequence-syntax.md), [diagram-modeling](diagram-modeling.md)
