# AspNet

## Базовое использование

```CSharp
WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

// добавляем сервисы, поддержку бд и http
builder.Services
    .AddPersistence()
    .AddApplication()
    .AddPresentationHttp();

WebApplication app = builder.Build();

app.UseRouting(); // добавляем middleware, который определяет какой endpoint нужно вызвать
// Здесь могут быть другие middlewares
app.MapControllers(); // этот middleware запускает конкретный контроллер

await app.RunAsync();
```

# MSDI

**ServiceCollection** -- builder для serviceProvider, на самом деле коллекция ServiceDescriptor'ов

**ServiceDescriptor** -- предоставляет информацию о зависимости
- lifetime
- какой тип у зависимости
- какой тип у реализации
- способ создания

Можно добавлять несколько реализаций в DI и получить IEnumerable из ServiceCollection. Если запросить один объект, будет выбрана последняя реализация

MSDI сам управляет временем жизни объектов. Если сервис реализует 
I(Async)Disposable, то MSDI вызовет его в нужный момент сам.

# Options

## Абстракции

#### IConfiguration
• общий интерфейс для всех разновидностей секций конфигураций

#### IConfigurationRoot
• интерфейс явно означающий корневую секцию

#### IConfigurationSection
• интерфейс явно означающий дочернюю секцию

## Парсинг с помощью options

Options умеют парсить enum самостоятельно.

При маппинге конфигураций на объекты JSON сереализаторы **не используются**

Options должны иметь тип POCO (Plain Old C# object)
- иметь пустой конструктор
- все свойства, на которые мапятся конфигурации – должны иметь публичные сеттеры

### Валидация

- Можно использовать валидации, навешенные с помощью System.ComponentModel
- Или создать кастомный валидатор, определяющий IValidateOptions, и добавить его в DI

Чтобы добавить валидацию конкретного option'а достаточно при регистрации добавить ValidateOnStart(). Если при этом используются атрибуты System.ComponentModel.DataAnnotations, то нужно указать ValidateDataAnnotations();

```CSharp
services.AddOptions<DefaultIsolationLevel>()
            .BindConfiguration("Infrastructure:Persistence:DefaultOptions")
            .ValidateDataAnnotations()
            .ValidateOnStart();
```

## Источники конфигураций
- Environmental variables
- Json files
- User secrets

Ключи могут пересекаться, тогда приоритет отдается более поздним значениям

### User secrets

Их используют, чтобы не светить лишними данными

чтобы добавить что то в user secrets нужно:
1. Сделать init в папке проекта (обычно делают в Main)
```
dotnet user-secrets init
```
2. Потом прописать set
```
dotnet user-secrets set "PasswordSettings:Password" "pswd"
```

## Виды options

### OptionsMonitor
При каждом запросе собирается заново

### IOptionsSnapshot
Получаются единожды в рамках одного scope

### IOptions
Синглтон