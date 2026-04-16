# Options

### Парсинг с помощью options

Options умеют парсить enum самостоятельно.

### Валидация

Чтобы добавить валидацию конкретного option'а достаточно при регистрации добавить ValidateOnStart();

```CSharp
services.AddOptions<DefaultIsolationLevel>()
            .BindConfiguration("Infrastructure:Persistence:DefaultOptions")
            .ValidateOnStart();
```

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
