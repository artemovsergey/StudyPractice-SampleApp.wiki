# Серверная пагинация

## Настройка метода получения данных

- создайте папку `Models`, в которой создайте запись `Option`:

Option.cs
```csharp
public record Option(int PageSize = 3, int PageNumber = 1);
```

- добавьте в интерфейс `IUserRepository` новый метод

IUserRepository.cs
```csharp
List<User> GetUsers(Option opt);
```

- теперь реализуйте метод в `UserRepository`

UserRepository.cs
```csharp
    public List<User> GetUsers(Option opt)
    {
        var users = db.Users.AsNoTracking();

        var result = users
            .OrderBy(m => m.Login)
            .Skip((opt.PageNumber - 1) * opt.PageSize)
            .Take(opt.PageSize)
            .ToList();

        return result;
    }
```

- в папке `Models` создайте модель ответа `ApiResult`:

ApiResult.cs
```csharp
public class ApiResult<T> where T : class
{
    public required int Count { get; set; }
    public int PageSize { get; set; }
    public int PageNumber { get; set; }
    public int TotalPages
    {
        get => (int)Math.Ceiling(Count / (double)PageSize);
    }

    public bool HasNext
    {
        get => PageNumber < TotalPages;
    }

    public bool HasPreview
    {
        get => PageNumber > 1;
    }
    public required List<T> Data { get; set; }
}
```

- в контроллере `UsersControllers` создайте новый метод

UsersController.cs
```csharp
    [SwaggerOperation(
        Summary = "Получение списка пользователей c параметрами",
        Description = "Возвращает объект ApiResult<UserDto>: список пользователей с параметрами",
        OperationId = "GetUsersByParams"
    )]
    [SwaggerResponse(200, "Список пользователей получен успешно", typeof(ApiResult<UserDto>))]
    [HttpGet("option")]
    public ActionResult<ApiResult<UserDto>> GetUsersByParams([FromQuery] Option opt)
    {
        return Ok(
            new ApiResult<UserDto>()
            {
                PageNumber = opt.PageNumber,
                PageSize = opt.PageSize,
                Data = _userRepo.GetUsers(opt).Select(u => u.ToDto()).ToList(),
                Count = _userRepo.GetUsers().Count,
            }
        );
    }
```
- проверьте работу метода в Swagger

<img alt="spint15_1" src="https://github.com/user-attachments/assets/6bd23251-5233-46d0-a93a-3de72b2fd891" />


# Задание

- реализуйте пагинацию для `Micropost`