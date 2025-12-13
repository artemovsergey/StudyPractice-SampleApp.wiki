# Настройка логгирования

- сервис логгирования включен в фреймворк по умолчанию, чтобы его использовать надо запросить объект в конструкторе:

```csharp
public class UserRepository(SampleAppContext db, ILogger<UserRepository> logger) : IUserRepository
{
    public User CreateUser(User user)
    {
        db.Users.Add(user);
        db.SaveChanges();
        logger.LogInformation($"Пользователь {user.Login} создан");
        return user;
    }

}
```
- в каждом методе репозитория `UserRepository` осуществите логгирование по уровню значимости

**Замечание**: инструмент логгирования `Seq` будет рассмотрен в следующих спринтах, когда проект будет расти


# Автоматизация валидаторов

- установите пакет `FluentValidation.AspNetCore`

- создайте папку `Extensions` и в ней создайте метод расширения `FluentValidationServices`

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

- зарегистрируйте сервиc `builder.Services.AddFluentValidationServices();`
- удалите явные вызовы валидаторов


# Обработка ошибок на уровне бекенда

## Создание модели ответа

- создайте папку Response и в ней класс

```Csharp
namespace SampleApp.API.Response;

public class ErrorResponse
{
    public ErrorResponse(string statusCode, string? message = "", string? detail = "")
    {
        StatusCode = statusCode;
        Message = message;
        Detail = detail;
    }

    public string StatusCode { get; set; } = string.Empty;
    public string? Message {get ;set;} = string.Empty;
    public string? Detail {get; set;} = string.Empty;
}
```

## Содание собственных типов исключений

Создайте папку Exceptions и в ней создайте класс искоючения NotFoundException:

```Csharp
public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message)
    {
        
    }
}
```

Далее, в проекте API создайте папку Middlewares, в которой создайте промежуточное программное обеспечениеё `ExceptionHandlerMiddleware`. Этот middleware будет перехватывать все возникающие ошибки в нашем приложении. Это удобно тем, что не надо писать для каждого случая try-catch конструкции.

```Csharp
public class ExceptionHandlerMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlerMiddleware> _logger;
    private readonly IHostEnvironment _env;

    public ExceptionHandlerMiddleware(
        RequestDelegate next,
        ILogger<ExceptionHandlerMiddleware> logger,
        IHostEnvironment env
    )
    {
        _env = env;
        _logger = logger;
        _next = next;
    }

    // когда мы работаем с middleware у нас есть доступ к контексту HttpContext
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            // мы получим контекст http и передадим его дальше другому middleware вниз
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogWarning("Возникла ошибка...");
            _logger.LogError(ex, ex.Message);
            await ConvertExceptionAsync(context, ex);
        }
    }

    private Task ConvertExceptionAsync(HttpContext context, System.Exception exception)
    {
        context.Response.ContentType = "application/json";
        var httpStatusCode = HttpStatusCode.InternalServerError;

        var message = string.Empty;
        var messagedetail = string.Empty;

        switch (exception)
        {
            case DbUpdateException dbUpdateEx:
                // Если это DbUpdateException, проверяем его InnerException
                if (dbUpdateEx.InnerException is Npgsql.PostgresException pgEx)
                {
                    httpStatusCode = HttpStatusCode.BadRequest;
                    message = "Database error occurred";

                    if (pgEx.SqlState == "23503")
                    {
                        message =
                            "Foreign key constraint violation. The referenced record does not exist.";
                    }

                    messagedetail = pgEx.Message;
                    break;
                }
                // Если не PostgresException, обрабатываем как общую ошибку БД
                httpStatusCode = HttpStatusCode.BadRequest;
                message = "Error occurred while saving data";
                messagedetail = dbUpdateEx.Message;
                break;

            case BadHttpRequestException badRequestException:
                httpStatusCode = HttpStatusCode.BadRequest;
                message = badRequestException.Message;
                messagedetail = badRequestException.StackTrace?.ToString();
                break;

            case NotFoundException ex:
                httpStatusCode = HttpStatusCode.NotFound;
                message = ex.Message;
                messagedetail = ex.StackTrace?.ToString();
                break;

            case Exception ex:
                httpStatusCode = HttpStatusCode.InternalServerError;
                message = ex.Message;
                messagedetail = ex.StackTrace?.ToString();
                break;
        }

        context.Response.StatusCode = (int)httpStatusCode;

        var response = _env.IsDevelopment()
            ? new ErrorResponse(context.Response.StatusCode.ToString(), message, messagedetail)
            : new ErrorResponse(context.Response.StatusCode.ToString(), "Internal Server Error");

        var options = new JsonSerializerOptions()
        {
            PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
        };
        var result = JsonSerializer.Serialize(response, options);
        return context.Response.WriteAsync(result);
    }
}
```

Теперь надо включить в конвейер новый middleware, только надо правильно настроить namespace:

Program.cs
```
app.UseMiddleware<ExceptionHandlerMiddleware>();
```

В результате, если будет исключение оно вернет стандартизованную модель ответа:

<img alt="image" src="https://github.com/user-attachments/assets/630dc909-b255-4e73-b173-f4540250136e" />

**Замечание**: Альтернатива использованию глобального обработчика ошибок - `Result Pattern`

# Result Pattern


# Commit

- git add -A
- git commit - m "Выполнен sprint7: Обработка ошибок на бекенде"
- git switch master
- git rebase sprint7


