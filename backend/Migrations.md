# Migrations

### Fluent migrator

Чтобы добавить миграции нужно прописать в сервисах

```CSharp
// ServiceCollectionExtension.md

services.AddSingleton(NpgsqlDataSource.Create(connectionString));

services.AddFluentMigratorCore()
    .ConfigureRunner(runner => runner
        .AddPostgres()
        .WithGlobalConnectionString(connectionString)
        .WithMigrationsIn(typeof(IMigrationsAssemblyMarker).Assembly));
```

и поднять сами миграции (в Program.cs)

```CSharp
// Program.cs

await using (AsyncServiceScope scope = app.Services.CreateAsyncScope())
{
    IMigrationRunner migrationRunner = scope.ServiceProvider.GetRequiredService<IMigrationRunner>();
    migrationRunner.MigrateUp();
}
```