# Клиентская пагинация на основе Angular Material

- откройте компонент `users`

Сейчас используется пагинация с данными, которые полностью загружаются с API. Такой подход работат при небольшом количестве данных.

- данные загружаются с сервера в хуке `ngOnInit`:

```ts
  ngOnInit() {
    this.usersService.getAll().subscribe({
      next: (v) => {
        console.log(v);
        this.users.set(v);
        this.currentUsers.set(v);
        this.dataSource.data = v;
      },
      error: (e) => console.error(e),
    });
```

- дальше в шаблоне компоннета подключается селектор `mat-paginator`

```html
<mat-paginator
  aria-label="Select page of periodic elements"
  showFirstLastButtons
  [pageSizeOptions]="[5, 10, 25, 50]">
</mat-paginator>
```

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
        var users = _db.Users.AsNoTracking();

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
        Description = "Возвращает объект ApiResult<User>: список пользователей с параметрами",
        OperationId = "GetUsersByParams"
    )]
    [SwaggerResponse(200, "Список пользователей получен успешно", typeof(ApiResult<User>))]
    [HttpGet("option")]
    public ActionResult<ApiResult<User>> GetUsersByParams([FromQuery] Option opt)
    {
        return Ok(
            new ApiResult<User>()
            {
                PageNumber = opt.PageNumber,
                PageSize = opt.PageSize,
                Data = _repo.GetUsers(opt),
                Count = _repo.GetUsers().Count,
            }
        );
    }
```
- проверьте работу метода в Swagger

![](images/sprint15_1.png)



