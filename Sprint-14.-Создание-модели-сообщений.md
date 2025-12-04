- в проекте `SampleApp.API` в папке `Entities` создайте класс `Micropost`:

```csharp
public class Micropost : Base
{
    public string Content { get; set; } = string.Empty;
    public User? User { get; set; }
    public int UserId { get; set; }
}
```

- в модель `User` добавьте новое навигационное свойство `Microposts`

```csharp
public class User : Base
{
    public string Name { get; set; } = string.Empty;
    public required string Login { get; set; }
    public required byte[] PasswordHash { get; set; }
    public required byte[] PasswordSalt { get; set; }
    public string Token { get; set; } = string.Empty;

    public IEnumerable<Micropost>? Microposts { get; set; }
}
```

Таким образом, у нас появляется связь 1 : М между моделями `User` и `Micropost`

- в `SampleAppContext` добавьте новое свойство

```csharp
public DbSet<Micropost> Microposts { get; set; }
```

- создайте миграцию `dotnet-ef migrations add CreateMicropost`
- `dotnet-ef database update`

- в базе данных создастся таблица `Microposts`

- создайте интерфейс `IMicropostRepository`

IMicropostRepository.cs
```csharp
public interface IMicropostRepository
{
    Micropost CreateMicropost(Micropost post);
    List<Micropost> GetMicroposts();
    Micropost DeleteMicropost(int id);
    Micropost FindMicropostById(int id);
    Micropost EditMicropost(Micropost editedMicropost, int id);
}
```

- реализуйте методы интерфейса в `MicropostRepository`

MicropostRepository.cs
```csharp
public class MicropostRepository(SampleAppContext db) : IMicropostRepository
{
    public Micropost CreateMicropost(Micropost post)
    {
        db.Microposts.Add(post);
        db.SaveChanges();
        return post;
    }

    public Micropost FindMicropostById(int id)
    {
        var post = db.Microposts.Find(id);
        return post != null ? post : throw new Exception($"Нет сообщения c id = {id}");
    }

    public Micropost DeleteMicropost(int id)
    {
        var post = FindMicropostById(id);
        db.Microposts.Remove(post);
        db.SaveChanges();
        return post;
    }

    public Micropost EditMicropost(Micropost editedMicropost, int id)
    {
        var post = FindMicropostById(id);
        post.Content = editedMicropost.Content;
        db.Microposts.Update(post);
        db.SaveChanges();
        return post;
    }

    public List<Micropost> GetMicroposts()
    {
        return db.Microposts.ToList();
    }
}
```

- внесите репозиторий в контейнер DI

Program.cs
```csharp
builder.Services.AddScoped<IMicropostRepository, MicropostRepository>();
```

- создайте `MicropostController`

MicropostsController.cs
```csharp
[ApiController]
[Route("api/[controller]")]
public class MicropostsController(IMicropostRepository repo) : ControllerBase
{
    [SwaggerOperation(
        Summary = "Получение списка сообщений",
        Description = "Возвращает все сообщения",
        OperationId = "GetMicroposts"
    )]
    [SwaggerResponse(200, "Список пользователей получен успешно", typeof(List<Micropost>))]
    [HttpGet]
    public ActionResult<List<Micropost>> GetMicroposts()
    {
        return Ok(repo.GetMicroposts());
    }
}
```

# Валидация модели

- установите пакет `FluentValidation.AspNetCore`

- создайте валидатор `MicropostValidator`:

MicropostValidator.cs
```csharp
public class MicropostValidator : AbstractValidator<Micropost>
{
    public MicropostValidator() =>
        RuleFor(m => m.Content)
            .NotEmpty()
            .WithMessage("Сообщение не может быть пустым")
            .Length(1, 140)
            .WithMessage("Сообщение должно быть от 2 до 140 символов");
}
```

- зарегистрируйте валидатор

Program.cs
```csharp
builder.Services.AddValidatorsFromAssemblyContaining<MicropostValidator>();
```

**Примечание**: валидатор будет работать автоматически при создании сообщения в контроллере

- добавьте обработку исключения `DbUpdateException` в `ExceptionHandlerMiddleware`:

```chsarp
case DbUpdateException dbUpdateEx:
                // Если это DbUpdateException, проверяем его InnerException
                if (dbUpdateEx.InnerException is Npgsql.PostgresException pgEx)
                {
                    httpStatusCode = HttpStatusCode.BadRequest;
                    message = "Database error occurred";

                    if (pgEx.SqlState == "23503")
                    {
                        message = "Foreign key constraint violation. The referenced record does not exist.";
                    }

                    messagedetail = pgEx.Message;
                    break;
                }
                // Если не PostgresException, обрабатываем как общую ошибку БД
                httpStatusCode = HttpStatusCode.BadRequest;
                message = "Error occurred while saving data";
                messagedetail = dbUpdateEx.Message;
                break;
```

## FluentValidationService

- создайте `FluentValidationService` в папке `Validations`:

FluentValidationService.cs
```csharp
public static class FluentValidationServices
{
    public static IServiceCollection AddFluentValidationServices(this IServiceCollection services)
    {
        ValidatorOptions.Global.DefaultClassLevelCascadeMode = CascadeMode.Continue;
        ValidatorOptions.Global.DefaultRuleLevelCascadeMode = CascadeMode.Stop;

        services.AddValidatorsFromAssemblyContaining<Program>();

        return services;
    }
}
```
- подключите сервиc

Program.cs
```csharp
builder.Services.AddFluentValidationServices();
```

**Замечание**: после подключения сервиса, удалите все предыдущие подключения валидаторов из Program


# Задание
- реализуйте все методы CRUD для контроллера, чтобы он стал REST-контроллером
- сделай аннотации Swagger для каждого endpoint в контроллере
