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