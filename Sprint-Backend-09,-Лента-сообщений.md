# Лента сообщений пользователя

- в интерфейсе `IMicropostRepository` создайте определение метода:

```csharp
List<Micropost> GetMicropostsByUser(int id);
```

- реализуйте метод в `UserRepository`:

```csharp
    public List<Micropost> GetMicropostsByUser(int id)
    {
        var microposts = db.Microposts.Include(m => m.User).Where(m => m.UserId == id).ToList();
        return microposts;
    }
```


- запросите реализацию `IMicropostRepository` в конструкторе `UsersController`
- в `UsersController` создадим метод получения всех сообщений пользователя по id:

```csharp
    [SwaggerOperation(
        Summary = "Найти все сообщения пользователя по id",
        Description = "Возвращает список сообщений List<MicropostsDto>",
        OperationId = "GetMicropostByUser"
    )]
    [HttpGet("{userId}/microposts")]
    public ActionResult<List<MicropostDto>> GetMicropostByUser(int userId)
    {
        return _postRepo.GetMicropostsByUser(userId).Select(m => m.ToDto()).ToList<MicropostDto>();
    }
```

- создайте комплексный метод получения сообщений пользователя и тех, на кого он подписан:

```csharp
[SwaggerOperation(
        Summary = "Лента сообщений пользователя",
        Description = "Возвращает список сообщений List<MicropostsDto>",
        OperationId = "GetFeedMessages"
    )]
    [HttpGet("{id}/feedMessages")]
    public ActionResult<List<MicropostDto>> GetFeedMessages(int id)
    {
        // найдем id всех, на кого подписан пользователь
        var followedUsers = _userRepo.GetFolloweds(id).Select(u => u.Id);

        // соберем их сообщения
        List<Micropost> microposts = [];
        foreach (var followedId in followedUsers)
        {
            microposts.AddRange(_postRepo.GetMicropostsByUser(followedId));
        }
        ;

        // найдем сообщения самого пользователя
        var messagesSelf = _postRepo.GetMicropostsByUser(id);

        // добавим сообщения к общему потоку
        microposts.AddRange(messagesSelf);

        // сортировка по дате создания по убыванию
        var result = microposts.OrderByDescending(m => m.CreatedAt).Select(m => m.ToDto()).ToList();

        return result;
    }
```



