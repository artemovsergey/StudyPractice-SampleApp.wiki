
- проверьте состояние `git status`
- создайте новую ветку `sprint2` и перейдите в нее

# Наследование: базовая модель

Создайте абстрактный класс `Base`, который будет служить целью базовой модели для всех моделей.

```Csharp
public abstract class Base
{
    public int Id { get; set; }
    public DateTime CreatedAt  { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set;} = DateTime.UtcNow;
}
```

Теперь можно отнаследоваться от модели `Base`, а все общие свойства убрать из моделей. Например, класс `User` будет выглядеть следующим образом:

```Csharp
public class User : Base
{
  // свойства
}
```

# Entity Framework Core

Для реализации взаимодействия с реляционной базой данных мы будем использовать ORM - `Entity Framework Core`.

Для этого надо установить пакеты относительно версии .NET, на которой создан проект, следующим способом:

- пакет Microsoft.EntityFrameworkCore
  `dotnet add package Microsoft.EntityFrameworkCore -v 9.0.0`

для миграций

- `Microsoft.EntityFrameworkCore.Tools`
- `Microsoft.EntityFrameworkCore.Design`

провайдер для базы данных `PostgreSQL`

- `Npgsql.EntityFrameworkCore.PostgreSQL`

При установке пакетов надо соблюдать версионность относительно версии фреймворка. В данном приложении применяется `net9.0`

**Замечание**: установить пакеты можно несколькими способами:

- dotnet cli
- установка с помощью графических пакетов
- Visual Studio
- через файл `csproj`

Далее, создайте папку `Data` и добавьте класс `SampleAppContext`. Это класс будет конфигурировать отображение моделей данных на таблицы в базе данных.

```Csharp
public class SampleAppContext : DbContext
{
    public DbSet<User> Users { get; set; }

    public SampleAppContext(DbContextOptions<SampleAppContext> opt) : base(opt)
    {

    }

}
```

**Замечание**: для внесения строки подключения прямо в класс контекста можно применить метод (опция):

```Csharp
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseNpgsql("Host=localhost;Port=5432;Database=SampleAppCourse;Username=;Password=");
    }
```

# Конфигурация строки подключения

В `appsettings.json` внесите новую секцию:

```json
  "ConnectionStrings": {
    "MSSQL": "Server=localhost,1433;Database=SampleApp;Trust Server Certificate=True;MultipleActiveResultSets=true",
    "MSSQLAuth": "Server=localhost,1433;Database=SampleApp;UserId=yourUsername;Password=yourPassword;MultipleActiveResultSets=true;",
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=SampleApp;Trusted_Connection=True;MultipleActiveResultSets=true",
    "PostgreSQL": "Host=localhost;Port=5432;Database=SampleApp;Username=postgres;Password=root",
    "SQLite" : "Data Source =SampleApp.db;Foreign Keys=True;"
  }
```

# Учебные данные PostgreSQL в колледже (от 01ip215 до 15ip215)

- Host: 192.168.4.90
- Port: 5432
- Database: 01ip215
- Username: 01ip215
- Password: 01ip215 

- проверьте подключение в базе данныз PostgreSQL через Dbeaver

# Настройка контейнера для контекста базы данных

Program.cs

```Csharp
builder.Services.AddDbContext<SampleAppContext>(o => o.UseNpgsql(builder.Configuration["ConnectionStrings:PostgreSQL"]));
```

# Миграции

- обновите инструмент для миграций

```
dotnet tool uninstall dotnet-ef --global
dotnet new tool-manifest
dotnet tool install dotnet-ef --version 9.0.0 --global
```

В проекте API создайте первую миграцию.

`dotnet-ef migrations add Init`

Далее, выполните эту миграцию. То есть EF создаст реальные таблицы в базе данных PostgreSQL на основе классов моделей данных указанных в контексте базы данных `SampleAppContext`.

`dotnet-ef database update`

> **Замечание**: опция `-s` - это стартовый проект, опция `-p` - это текущий проект. Либо, можно зайти в проект `SampleApp.API` явно и не прописывать данные параметры. Также при создании и выполнении миграции сборка решения должна происходить успешно.

> **Замечание**: если база данных уже существует, то удалите базу данных `dotnet ef database drop`,а затем примените миграцию

> **Замечание**:

- если вы получаете ошибку `Host cant be null`, то надо проверить правильность строки подключения.
- если в ошибке написано об отсутствии базы данных, то надо создать базу даннхы либо на сервере баз данных, либо в конструкторе контекста `SampleAppContext` с помощью метода `Database.EnsureCreated()`:

```Csharp
   public SampleAppContext()
    {
        Database.EnsureCreated();
    }
```

# Настройка хранения паролей

- добавьте в модель `User` новые свойства

```Csharp
    public string Login {get; set;}
    public required byte[] PasswordHash {get; set;}
    public required byte[] PasswordSalt {get; set;}
```

# Точная настройка модели в базе данных

- в классе `SampleAppContet` создайте метод `OnModelCreating`:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        modelBuilder.Entity<User>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => e.Login).IsUnique();
            entity.Property(e => e.Login).IsRequired().HasMaxLength(50);
            entity.Property(e => e.Name).HasMaxLength(100);
            entity.Property(e => e.PasswordHash).IsRequired();
            entity.Property(e => e.PasswordSalt).IsRequired();
        });
```

- теперь создайте новую миграцию по именем `AddLoginAndPasswordToUsers`
- примените миграцию

# Создание репозитория для хранения пользователей в базе данных

- создайте в папке `Repositories` новый класс `UsersRepository`,который будет реализовывать интерфейс `IUserRepository`, который мы определили в `sprint1`, но механизм хранения будет использовать базу данных `Postgres`.

Обратите внимание какую реализацию будет использовать конструктор репозитория и зарегистрируйте в DI нужные классы. Ниже приводится начальная реализация методов для создания пользователя и просмотра всех пользователей.

```Csharp
public class UserRepository(SampleAppContext db) : IUserRepository
{
    public User CreateUser(User user)
    {
        db.Users.Add(user);
        db.SaveChanges();
        return user;
    }

    public User DeleteUser(int id)
    {
        var user = GetUserById(id);
        db.Users.Remove(user);
        db.SaveChanges();
        return user;
    }

    public User EditUser(User user, int id)
    {
        GetUserById(id);
        db.Users.Update(user);
        db.SaveChanges();
        return user;
    }

    public User GetUserById(int id)
    {
        var user = db.Users.Find(id);
        return user != null ? user : throw new Exception($"Нет пользователя с id={id}");
    }

    public List<User> GetUsers()
    {
        return db.Users.ToList();
    }
}
```

- в `Program.cs` замените `builder.Services.AddSingleton<IUserRepository, UsersMemoryRepository>();` на `builder.Services.AddScoped<IUserRepository, UsersRepository>();`

- попробуйте создать пользователя

Но теперь у нас проблемы с созданием пользователя через POST запрос, потому что невозможно передать в json массив байтов. Т.е объект пользователя не прийдет в контроллер. Выходом из этой ситуации может стать создание нового объекта передачи данных `UserDto`, который содержит нужные поля.


# DTO

Создайте модель для передачи данных `LoginDto` в папке `Dtos`

```Csharp
public class LoginDto()
{
    public required string Nmae { get; set; }
    public required string Login { get; set; }
    public required string Password { get; set; }
}
```

- в `UsersController` заведите объект hmac: `private HMACSHA256 hmac = new HMACSHA256()`
- в методе создания пользователя в `UsersController` замените входную модель `User user` на `LoginDto loginDto`



- потом объект `loginDto` должен пройти валидацию, но на данный момент валидация настроена на поле Name. Измените валидацию так, чтобы проверялось поле Login. Обновите `UserValidator`:

```csharp
public class UserValidator : AbstractValidator<LoginDto>
{
    public UserValidator()
    {
        RuleFor(u => u.Login)
            .NotEmpty()
            .WithMessage("Логин не должен быть пустым")
            .Length(2, 50)
            .WithMessage("Длина логина должно быть от 2 до 50 символов")
            .Must(StartsWithCapitalLetter)
            .WithMessage("Логин должен начинаться с заглавной буквы");
    }

    private bool StartsWithCapitalLetter(string login)
    {
        if (string.IsNullOrEmpty(login))
            return false;
        return char.IsUpper(login[0]);
    }
}
```

- сформируйте из `loginDto` объект `user` в методе контроллера создания пользователя.

```Csharp
        var user = new User()
        {
            Login = loginDto.Login,
            PasswordHash = hmac.ComputeHash(Encoding.UTF8.GetBytes(loginDto.Password)),
            PasswordSalt = hmac.Key,
        };
};
```

- проверьте работу метода конттроллера по созданию пользователя. Модель `loginDto` прийдет на вход метода контроллера `CreateUser`, далее из этой модели будет создан объект `user`. Потом `user` пройдет валидацию и попадет в метод репозитория, который сохранит его в базу данных.


# Seed Data - генерация тестовых данных

- установите библиотеку `Bogus`

- создайте новый контроллер `SeedController` в котором реализуйте следующий метод для генерации пользователей:
- создайте конструктор и внедрите в него контекст работы с базой данных ```SampleAppContext db```

```csharp
public ActionResult SeedUsers()
    {
        using var hmac = new HMACSHA256(); // TODO: service

        Faker<LoginDto> _faker = new Faker<LoginDto>("en")
            .RuleFor(u => u.Name, f => GenerateName(f).Trim())
            .RuleFor(u => u.Login, f => GenerateLogin(f).Trim())
            .RuleFor(u => u.Password, f => GeneratePassword(f).Trim().Replace(" ", ""));

        string GenerateLogin(Faker faker)
        {
            return faker.Random.Word() + faker.Random.Number(3, 5);
        }
        string GenerateName(Faker faker)
        {
            return faker.Random.Word() + faker.Random.Number(3, 5);
        }

        string GeneratePassword(Faker faker)
        {
            return faker.Random.Word() + faker.Random.Number(3, 5);
        }

        var users = _faker
            .Generate(100)
            .Where(u => u.Login.Length > 4 && u.Login.Length <= 10)
            .DistinctBy(u => u.Login);

        List<User> userDtos = new List<User>();

        try
        {
            foreach (var user in users)
            {
                var u = new User()
                {
                    Login = user.Login,
                    PasswordHash = hmac.ComputeHash(Encoding.UTF8.GetBytes(user.Password)),
                    PasswordSalt = hmac.Key,
                    Name = user.Name,
                };
                userDtos.Add(u);
            }
            db.Users.AddRange(userDtos);
            db.SaveChanges();
            return Ok(userDtos);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"{ex.InnerException!.Message}");
            return BadRequest(ex.InnerException!.Message);
        }
    }
```

<img alt="image" src="https://github.com/user-attachments/assets/52a70d7a-de27-4bb5-ae8b-6d2ca399f174" />

# Обновление

- создайте модель представления `EditUserDto`:

```csharp
public record EditUserDto(int Id, string Login, string Name);
```


## Обновление в контроллере UsersController

```csharp
[SwaggerOperation(
        Summary = "Обновление пользователя",
        Description = "Возвращает отредактированного пользователя",
        OperationId = "UpdateUser"
    )]
    [SwaggerResponse(200, "Пользователь обновлен успешно", typeof(EditUserDto))]
    [SwaggerResponse(404, "Пользователь не найден")]
    [HttpPut]
    public ActionResult<User> UpdateUser(EditUserDto editUserDto)
    {
        var currentUser = _userRepo.GetUserById(editUserDto.Id);

        currentUser.Login = editUserDto.Login;
        currentUser.Name = editUserDto.Name;

        return Ok(_userRepo.EditUser(currentUser, currentUser.Id));
    }
```

# Маппинг данных

- создайте класс `UserDto`:

```csharp
public class UserDto : Base
{
    public string Name { get; set; } = string.Empty;
    public required string Login { get; set; }
}
```

- создайте папку `Mappers`и в ней создайте класс `UserMapper`

```csharp
public static class UserMapper
{
    public static UserDto ToDto(this User user)
    {
        return new UserDto()
        {
            Id = user.Id,
            Login = user.Login,
            Name = user.Name,
            CreatedAt = user.CreatedAt,
            UpdatedAt = user.UpdatedAt,
        };
    }

    public static User ToEntity(this UserDto userDto)
    {
        return new User()
        {
            Id = userDto.Id,
            Login = userDto.Login,
            Name = userDto.Name,
            CreatedAt = userDto.CreatedAt,
            UpdatedAt = userDto.UpdatedAt,
            PasswordHash = null!,
            PasswordSalt = null!,
        };
    }
```

- теперь примените во всех методах контроллера `UsersController`: контроллеры принимают dto и отдают dto, а репозитории работают с оригинальными моделями

- список моделей в список dto
```csharp
return Ok(_userRepo.GetUsers().Select(u => u.ToDto()));
```
- из модели в dto
```csharp
return Created("", _userRepo.CreateUser(user).ToDto());
```

- проверьте работу методов контроллера `UsersController`


# Commit

- зафиксируйте sprint2
- перейдите в master
- выполните команду git rebase sprint3