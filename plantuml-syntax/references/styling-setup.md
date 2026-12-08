# Оформление и установка

## Skinparam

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

## Встроенные темы

```plantuml
@startuml
!theme cerulean
' Другие темы: blueprint, plain, sketchy-outline, toy, vibrant

class Example
@enduml
```

## Пользовательские цвета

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

---

## Варианты установки

### Локальная установка

1. **Установить Java JRE** (обязательно)
2. **Установить GraphViz** (для части типов диаграмм)
   - Windows: `choco install graphviz`
   - macOS: `brew install graphviz`
   - Linux: `apt install graphviz`
3. **Скачать JAR PlantUML** с plantuml.com
4. **Запуск:** `java -jar plantuml.jar diagram.puml`

### Docker (часто удобнее)

```bash
docker run -d -p 8080:8080 plantuml/plantuml-server:jetty
```

Открыть: <http://localhost:8080>

### Расширение VS Code

Установить расширение «PlantUML», в настройках указать URL сервера:

```json
{
    "plantuml.server": "http://localhost:8080"
}
```

---

## Расширения файлов

| Расширение | Описание |
| --- | --- |
| `.puml` | Стандартный файл PlantUML |
| `.plantuml` | Альтернативное расширение |
| `.pu` | Короткое расширение |
| `.iuml` | Файл для include |
