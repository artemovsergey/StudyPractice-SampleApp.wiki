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

<img alt="sprint14_1" src="https://github.com/user-attachments/assets/b26bfad4-3139-4187-b14d-71407b304bf2" />

## Dto

- создайте `MicropostDto`:

```csharp
public record MicropostDto(string Content, int UserId);
```

- создайте `EditMicropostDto`:
```csharp
public record EditMicropostDto(string Content);
```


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
        return post != null ? post : throw new NotFoundException($"Нет сообщения c id = {id}");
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

    [SwaggerOperation(
        Summary = "Создание сообщения",
        Description = "Возвращает сообщение",
        OperationId = "CreateMicroposts"
    )]
    [SwaggerResponse(201, "Сообщение успешно создано", typeof(Micropost))]
    [HttpPost]
    public ActionResult<List<Micropost>> CreateMicroposts(MicropostDto postDto)
    {
        var post = new Micropost() { Content = postDto.Content, UserId = postDto.UserId };
        return Created("", repo.CreateMicropost(post));
    }

    [SwaggerOperation(
        Summary = "Поиск сообщения по id",
        Description = "Возвращает объект сообщения Micropost",
        OperationId = "GetMicropost"
    )]
    [SwaggerResponse(200, "Сообщение успешно найдено", typeof(Micropost))]
    [SwaggerResponse(404, "Сообщение не найдено", typeof(ErrorResponse))]
    [HttpGet("{id}")]
    public ActionResult<Micropost> GetMicropost(int id)
    {
        var post = repo.FindMicropostById(id);
        return Ok(post);
    }

    [SwaggerOperation(
        Summary = "Обновление сообщения по id и body",
        Description = "Возвращает объект Micropost",
        OperationId = "UpdateMicropost"
    )]
    [SwaggerResponse(200, "Сообщение успешно обновлено", typeof(Micropost))]
    [SwaggerResponse(404, "Сообщение не найдено", typeof(ErrorResponse))]
    [HttpPut("{id}")]
    public ActionResult<Micropost> UpdateMicropost(EditMicropostDto editMicropostDto, int id)
    {
        var micropost = new Micropost() { Id = id, Content = editMicropostDto.Content };
        return Ok(repo.EditMicropost(micropost, id));
    }

    [SwaggerOperation(
        Summary = "Удаление сообщения по id",
        Description = "Возвращает объект Micropost",
        OperationId = "DeleteMicropost"
    )]
    [SwaggerResponse(200, "Сообщение успешно удалено", typeof(Micropost))]
    [SwaggerResponse(404, "Сообщение не найдено", typeof(ErrorResponse))]
    [HttpDelete("{id}")]
    public ActionResult<Micropost> DeleteMicropost(int id)
    {
        return Ok(repo.DeleteMicropost(id));
    }

}
```

# Валидация модели

- установите пакет `FluentValidation.AspNetCore`
- создайте валидатор `MicropostValidator`:

MicropostValidator.cs
```csharp
public class MicropostValidator : AbstractValidator<MicropostDto>
{
    public MicropostValidator() =>
        RuleFor(m => m.Content)
            .NotEmpty()
            .WithMessage("Сообщение не может быть пустым")
            .Length(1, 140)
            .WithMessage("Сообщение должно быть от 2 до 140 символов");
}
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
        services.AddFluentValidationAutoValidation();

        return services;
    }
}
```
- подключите сервиc

Program.cs
```csharp
builder.Services.AddFluentValidationServices();
```

**Замечание**: валидатор будет работать автоматически при создании сообщения в контроллере, после подключения сервиса, удалите все предыдущие подключения валидаторов из Program

- добавьте обработку исключения `DbUpdateException` в `ExceptionHandlerMiddleware`:

```csharp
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

# Задание: 

- защитите методы контроллера `MicropostController` атрибутом `[Authorize]`

- git add -A
- git commit - m "Выполнен sprint14: Создание модели сообщений Micropost"
- git switch master
- git rebase sprint14
