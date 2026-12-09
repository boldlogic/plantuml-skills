---
name: plantuml-setup
description: "Установка и рендер PlantUML: JAR, Docker, IDE server, skinparam, темы, UTF-8, checkonly, расширения файлов. Use when: настройка рендера, кодировка/темы/skinparam, checkonly без смены семантики модели. Do not use: нарисовать или переписать sequence/C4 по смыслу (типовой скилл)."
---

# PlantUML: установка и оформление

Рендер (`skinparam`, темы, JAR, Docker, расширение IDE), текстовый вывод `-txt`/`-utxt`, UTF-8 для кириллицы.

Конспект по оформлению и запуску рендера; пути к JAR, Docker и настройки IDE задавайте под среду команды.

## Рендер sequence: типовые `skinparam`

Имеет смысл держать один набор на документ или на проект.

```plantuml
@startuml
skinparam BoxPadding 10
skinparam SequenceMessageAlign center
' Развёрнутые схемы часто добавляют:
' skinparam shadowing false
' skinparam backgroundColor white
' skinparam defaultTextAlignment center
Alice -> Bob: пример
@enduml
```

## Встроенные темы

```plantuml
@startuml
!theme cerulean
' Ещё варианты: blueprint, plain, sketchy-outline, toy, vibrant
Alice -> Bob: сообщение
@enduml
```

Цвета активаций в sequence задаются на стрелках и в `activate #RRGGBB`, а не через блок `skinparam class { ... }` из class-диаграмм.

## Установка

1. **JRE** (нужна для `plantuml.jar` и многих плагинов).
2. **GraphViz** (для части типов диаграмм): Windows `choco install graphviz`, macOS `brew install graphviz`, Linux `apt install graphviz`.
3. **JAR** с plantuml.com, запуск: `java -jar plantuml.jar diagram.puml`.

**Проверка синтаксиса без картинки:** `java -jar plantuml.jar -checkonly diagram.puml` (код 0, если ошибок нет). Имеет смысл перед сдачей правок в **generate**, **fix**, **update** и **normalize** и при «Syntax Error» в IDE. Версию JAR держи согласованной с командой или CI. Успешный `-checkonly` не заменяет проверку полос по PNG (`plantuml-sequence.md`, раздел «Диагностика»).

### Docker

```bash
docker run -d -p 8080:8080 plantuml/plantuml-server:jetty
```

Дальше в браузере: `http://localhost:8080`

### VS Code / Cursor

Расширение PlantUML, при использовании сервера:

```json
{
  "plantuml.server": "http://localhost:8080"
}
```

## Текстовый вывод (ASCII / Unicode)

Для проверки схемы в терминале или CI без картинки:

```bash
java -Dfile.encoding=UTF-8 -jar /path/to/plantuml.jar -charset UTF-8 -utxt diagram.puml
```

`-utxt`, расширенный набор символов; `-txt`, более простой ASCII. Без `-charset UTF-8` и `-Dfile.encoding=UTF-8` кириллица в подписях часто превращается в кракозябры при просмотре. Готовые `.utxt`/`.atxt` удобно хранить рядом с `.puml` только если команда договорённости в проекте это допускает.

**JAR:** не клади большой `plantuml.jar` в корень дерева проекта под VCS без явного решения команды; оформи путь (инструменты вне VCS, Docker, пакетный менеджер) и исключения для бинарников.

## Расширения файлов

| Расширение | Назначение |
| --- | --- |
| `.puml` | обычно |
| `.plantuml` | альтернатива |
| `.pu` | короткое |
| `.iuml` | фрагменты для `!include` |
| `.utxt` / `.atxt` | результат `-utxt` / `-txt` (опционально) |

## Skinparam для class и стереотипов

```plantuml
@startuml
skinparam backgroundColor #EEEEEE
skinparam classFontColor #333333
skinparam classFontSize 14
skinparam classFontName Arial
skinparam classBackgroundColor #FFFFFF
skinparam classBorderColor #333333
skinparam classArrowColor #333333

class MyClass {
    +attribute: String
    +method(): void
}
@enduml
```

```plantuml
@startuml
skinparam class {
    BackgroundColor<<Entity>> LightBlue
    BackgroundColor<<Service>> LightGreen
    BackgroundColor<<Repository>> LightYellow
}

class User <<Entity>>
class UserService <<Service>>
class UserRepository <<Repository>>
@enduml
```

## Связанные скиллы

- [diagram-modeling](diagram-modeling.md), [plantuml-syntax](plantuml-syntax.md), [plantuml-ascii](plantuml-ascii.md), [plantuml-sequence](plantuml-sequence.md)
