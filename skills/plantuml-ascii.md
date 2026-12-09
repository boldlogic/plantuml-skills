---
name: plantuml-ascii
description: "Генерирует ASCII-диаграммы в текстовом режиме PlantUML. Использовать, когда нужны ASCII-схемы, текстовые диаграммы, вывод в терминал, или упоминаются plantuml ascii, текстовая диаграмма, ascii art. Возможности: конвертация PlantUML в ASCII, sequence/class/flowchart в ASCII, Unicode-режим с флагом -utxt."
---

# Генератор ASCII-диаграмм PlantUML

## Содержание и проверка

Сначала [общие правила моделирования](diagram-modeling.md), затем [правила выбранного типа](plantuml-syntax.md); для sequence — [контракт sequence](plantuml-sequence.md). Конвертация в текст не меняет семантику модели: участников, порядок, условия, результаты и смысл полос выполнения. Сокращай подписи без потери смысла.

Проверь, поддерживает ли установленный движок текстовый вывод выбранного типа, и просмотри фактический atxt/utxt. Если формат не поддержан или теряет существенную информацию, сообщи ограничение и предложи графику; не подменяй формат молча. Примеры исходников ниже не гарантируют поддержку каждого типа в ASCII.

Текстовый вывод не доказывает правильность графических полос активации. Когда задача включает графическую sequence, отдельно просмотри её изображение.


## Обзор

Строит ASCII-схемы через PlantUML. Удобно для документации в терминале, README, писем и везде, где картинки не подходят.

## Что такое ASCII-режим PlantUML

PlantUML может выдавать диаграмму как обычный текст (ASCII), а не как изображение. Это полезно для:

- Рабочих процессов в терминале
- Коммитов и PR без встраивания картинок
- Документации с нормальным diff в Git
- Сред без графических инструментов

## Установка

```bash
# macOS
brew install plantuml

# Linux (зависит от дистрибутива)
sudo apt-get install plantuml  # Ubuntu/Debian
sudo yum install plantuml      # RHEL/CentOS

# Или скачать JAR
wget https://github.com/plantuml/plantuml/releases/download/v1.2024.0/plantuml-1.2024.0.jar
```

## Форматы вывода

| Флаг    | Формат        | Описание                          |
| ------- | ------------- | --------------------------------- |
| `-txt`  | ASCII         | Только символы ASCII              |
| `-utxt` | Unicode ASCII | Расширенный вид с рамками Unicode |

## Базовый сценарий

### 1. Файл с диаграммой PlantUML

```plantuml
@startuml
participant Bob
actor Alice

Bob -> Alice : привет
Alice -> Bob : всё ок?
@enduml
```

### 2. Генерация ASCII

```bash
# Обычный ASCII
plantuml -txt diagram.puml

# Unicode (часто выглядит лучше)
plantuml -utxt diagram.puml

# Через JAR
java -jar plantuml.jar -txt diagram.puml
java -jar plantuml.jar -utxt diagram.puml
```

### 3. Просмотр результата

Файлы: `diagram.atxt` (ASCII) или `diagram.utxt` (Unicode).

## Поддерживаемые типы диаграмм

### Диаграмма последовательностей

```plantuml
@startuml
actor User
participant "Web App" as App
database "Database" as DB

User -> App : запрос входа
App -> DB : проверка учётных данных
DB --> App : данные пользователя
App --> User : токен
@enduml
```

### Диаграмма классов

```plantuml
@startuml
class User {
  +id: int
  +name: string
  +email: string
  +login(): bool
}

class Order {
  +id: int
  +total: float
  +items: List
  +calculateTotal(): float
}

User "1" -- "*" Order : оформляет
@enduml
```

### Диаграмма активности

```plantuml
@startuml
start
:Инициализация;
if (Валидно?) then (да)
  :Обработка данных;
  :Сохранение результата;
else (нет)
  :Лог ошибки;
  stop
endif
:Завершение;
stop
@enduml
```

### Диаграмма состояний

```plantuml
@startuml
[*] --> Idle
Idle --> Processing : старт
Processing --> Success : успех
Processing --> Error : ошибка
Success --> [*]
Error --> Idle : повтор
@enduml
```

### Диаграмма компонентов

```plantuml
@startuml
[Client] as client
[API Gateway] as gateway
[Service A] as svcA
[Service B] as svcB
[Database] as db

client --> gateway
gateway --> svcA
gateway --> svcB
svcA --> db
svcB --> db
@enduml
```

### Диаграмма прецедентов

```plantuml
@startuml
actor "User" as user
actor "Admin" as admin

rectangle "System" {
  user -- (Login)
  user -- (View Profile)
  user -- (Update Settings)
  admin -- (Manage Users)
  admin -- (Configure System)
}
@enduml
```

### Диаграмма развёртывания

```plantuml
@startuml
actor "User" as user
node "Load Balancer" as lb
node "Web Server 1" as ws1
node "Web Server 2" as ws2
database "Primary DB" as db1
database "Replica DB" as db2

user --> lb
lb --> ws1
lb --> ws2
ws1 --> db1
ws2 --> db1
db1 --> db2 : replicate
@enduml
```

## Параметры командной строки

```bash
# Каталог вывода
plantuml -txt -o ./output diagram.puml

# Все файлы в каталоге
plantuml -txt ./diagrams/

# Включая dot-файлы
plantuml -txt -includeDot diagrams/

# Подробный вывод
plantuml -txt -v diagram.puml

# Кодировка
plantuml -txt -charset UTF-8 diagram.puml
```

## Интеграция с Ant

```xml
<target name="generate-ascii">
  <plantuml dir="./src" format="txt" />
</target>

<target name="generate-unicode-ascii">
  <plantuml dir="./src" format="utxt" />
</target>
```

## Советы для читаемого ASCII

1. **Проще лучше**: сложные схемы в ASCII разваливаются
2. **Короткие подписи**: длинный текст ломает выравнивание
3. **Unicode (`-utxt`)**: рамки и линии заметнее
4. **Проверь в терминале**: моноширинный шрифт
5. **Альтернативы**: для сложных случаев смотри Mermaid или Graphviz

## Сравнение примеров вывода

**Обычный ASCII (`-txt`)**:

```
     ,---.          ,---.
     |Bob|          |Alice|
     `---'          `---'
      |   hello      |
      |------------->|
      |              |
      |  Is it ok?   |
      |<-------------|
      |              |
```

**Unicode (`-utxt`)**:

```
┌─────┐        ┌─────┐
│ Bob │        │Alice│
└─────┘        └─────┘
  │   hello      │
  │─────────────>│
  │              │
  │  Is it ok?   │
  │<─────────────│
  │              │
```

## Шпаргалка

```bash
# Sequence в ASCII
cat > seq.puml << 'EOF'
@startuml
Alice -> Bob: Запрос
Bob --> Alice: Ответ
@enduml
EOF

plantuml -txt seq.puml
cat seq.atxt

# С Unicode
plantuml -utxt seq.puml
cat seq.utxt
```

## Устранение неполадок

**Проблема**: кракозябры в Unicode

- **Решение**: терминал с UTF-8 и подходящий шрифт

**Проблема**: съехала вёрстка

- **Решение**: моноширинный шрифт (Courier, Monaco, Consolas)

**Проблема**: команда не найдена

- **Решение**: установи PlantUML или вызывай через `java -jar`

**Проблема**: файл не создался

- **Решение**: права на запись, каталог существует

## Связанные скиллы

- [diagram-modeling](diagram-modeling.md), [plantuml-syntax](plantuml-syntax.md), [plantuml-sequence](plantuml-sequence.md), [plantuml-setup](plantuml-setup.md)
