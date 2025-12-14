# Подписки и подписчики

- в интерфейсе `IUserRepository` создайте два определения методов:

```csharp
List<User> GetFollowers(int id);
List<User> GetFolloweds(int id);
```

- реализуйте методы в `UserRepository`:

```csharp
public List<User> GetFollowers(int id)
    {
        var followers = db
            .Relations.Include(r => r.Follower)
            .Where(r => r.FollowedId == id)
            .Select(r => r.Follower)
            .ToList();

        return followers;
    }

    public List<User> GetFolloweds(int id)
    {
        var followeds = db
            .Relations.Include(r => r.Followed)
            .Where(r => r.FollowerId == id)
            .Select(r => r.Followed)
            .ToList();

        return followeds;
    }
```

- в `UsersController` определите метод получения подписчиков ползователя:

```csharp
[SwaggerOperation(
        Summary = "Найти всех подписчиков пользователя по id",
        Description = "Возвращает список объетов List<UserDto>",
        OperationId = "GetFolloweds"
    )]
    [HttpGet("{id}/followers")]
    public ActionResult<List<UserDto>> GetFollowers(int id)
    {
        _userRepo.GetUserById(id);

        return _userRepo.GetFollowers(id).Select(user => user.ToDto()).ToList();
    }

    [SwaggerOperation(
        Summary = "Найти все подписки пользователя по id",
        Description = "Возвращает список объетов List<UserDto>",
        OperationId = "GetFolloweds"
    )]
    [HttpGet("{id}/followeds")]
    public ActionResult<List<UserDto>> GetFolloweds(int id)
    {
        _userRepo.GetUserById(id);

        return _userRepo.GetFolloweds(id).Select(user => user.ToDto()).ToList();
    }
```

# Подписка на пользователя

- создайте интерфейс `IRelationRepository`:

```csharp
public interface IRelationRepository
{
    bool CreateRelation(Relation relation);
    public bool DeleteRelation(Relation relation);
    public Relation FindRelation(int followerId, int followedId);
}
```

- создайте репозиторий `RelationRepository`:

```csharp
public class RelationRepository(SampleAppContext db) : IRelationRepository
{
    public Relation FindRelation(int followerId, int followedId)
    {
        var r = db
            .Relations.Where(r => r.FollowedId == followedId && r.FollowerId == followerId)
            .FirstOrDefault();
        return r != null ? r : throw new Exception("Нет такой связи");
    }

    public bool CreateRelation(Relation relation)
    {
        db.Relations.Add(relation);
        db.SaveChanges();
        return true;
    }

    public bool DeleteRelation(Relation relation)
    {
        db.Relations.Remove(relation);
        db.SaveChanges();
        return true;
    }
}
```

- зарегистрируйте сервис: `builder.Services.AddScoped<IRelationRepository, RelationRepository>();`
- определите в конструкторе `UsersController` реализацию `IUserRepository _relationRepo` и создайте методы подписки и отписки:

```csharp
[SwaggerOperation(
        Summary = "Подписаться на пользователя",
        Description = "Возвращает bool",
        OperationId = "Follow"
    )]
    [HttpPost("{id}/follow/{userId}")]
    public ActionResult<bool> Follow(int id, int userId)
    {
        var relation = new Relation(id, userId) { FollowedId = userId, FollowerId = id };

        _relationRepo.CreateRelation(relation);

        return Ok(true);
    }

    [SwaggerOperation(
        Summary = "Отписаться от пользователя",
        Description = "Возвращает bool",
        OperationId = "UnFollow"
    )]
    [HttpDelete("{id}/unfollow/{userId}")]
    public ActionResult<bool> UnFollow(int id, int userId)
    {
        var relation = _relationRepo.FindRelation(id, userId);

        _relationRepo.DeleteRelation(relation);

        return Ok(true);
    }
```

