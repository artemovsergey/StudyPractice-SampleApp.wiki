## Цели спринта
- Освоить базовые навыки работы с .NET CLI
- Понять архитектуру Web API приложения
- Изучить Dependency Injection в ASP.NET Core
- Освоить основы работы с Git

## Результаты спринта
Студент создаст работающее Web API для управления пользователями с:
- CRUD операциями
- Валидацией данных
- Документацией Swagger
- Системой контроля версий

## Основные концепции спринта

### 1. Архитектура Web API
**Web API (Application Programming Interface)** - интерфейс для обмена данными между приложениями по протоколу HTTP. В нашем случае - между фронтендом (Angular) и бэкендом (.NET).

**REST принципы**:
- Единообразие интерфейса: стандартные HTTP методы (GET, POST, PUT, DELETE)
- Ресурсо-ориентированность: URL представляют ресурсы (`/api/users`)

### 2. Dependency Injection (DI) - Внедрение зависимостей
**Проблема**: Жесткая связь между компонентами
```csharp
// Без DI - плохо
private IUserRepository _repo = new UsersMemoryRepository();

// С DI - хорошо
public UsersController(IUserRepository repo) // зависимость "внедряется"
{
    _repo = repo;
}
```

**Преимущества DI**:
- Тестируемость: легкая подмена реальных объектов mock-объектами
- Гибкость: изменение реализации без изменения кода контроллера

### 3. Repository Pattern - Паттерн Репозиторий
Отделяет логику доступа к данным от бизнес-логики.

**Структура**:
```
Controllers → Interfaces → Repositories → Data
```

**Преимущества**:
- Смена источника данных без изменения контроллеров
- Единая точка доступа к данным
- Упрощение тестирования

### 4. Валидация данных
**Зачем валидировать?**:
- Безопасность: защита от неверных данных
- Целостность: корректное состояние приложения

### 5. HTTP методы и их семантика
| Метод | Идемпотентный | Безопасный | Назначение |
|-------|---------------|------------|------------|
| GET | ✅ | ✅ | Получение данных |
| POST | ❌ | ❌ | Создание нового ресурса |
| PUT | ✅ | ❌ | Полное обновление ресурса |
| DELETE | ✅ | ❌ | Удаление ресурса |

*Идемпотентный* - многократный вызов дает тот же результат  
*Безопасный* - не изменяет состояние сервера

---

## Начало работы

### Подготовка среды разработки
1. Откройте командную строку
2. Создайте папку проекта: `mkdir SampleApp`
3. Перейдите в нее: `cd SampleApp`
4. Откройте проект в Visual Code: `code .`

### Настройка Visual Code
- Включите Autosave: File → Autosave
- Проверьте расширения для .NET и Angular
- Установите расширение **Material Icons** (F1 → `material icon`)
- Настройте исключения в settings.json:
```json
"files.exclude": {
    "**/bin": true,
    "**/obj": true
}
```
- Добавьте горячие клавиши `Shift + Пробел` для "лампочки"

![Настройки VS Code](https://github.com/user-attachments/assets/e3a0405d-5a93-411c-a75b-e8713b4c6f96)

## Создание проекта .NET

### Использование .NET CLI
1. Проверьте версию .NET: `dotnet --version` (должна быть 9.0.37)
2. Создайте проект WebAPI:
```bash
dotnet new webapi -controllers -o SampleApp.API
```
3. Добавьте файл решения: `dotnet new sln`
4. Добавьте проект в решение: `dotnet sln add SampleApp.API`
5. Проверьте структуру: `dotnet sln list`
6. Перейдите в проекте с API: `cd SampleApp.API` 
7. Добавьте .gitignore: `dotnet new gitignore`

### Проверка работоспособности
1. Проверьте, что вы в проекте с API: `cd SampleApp.API`
2. Запустите приложение: `dotnet run`
**Замечание**: для горячей перезагрузки: `dotnet watch run --project SampleApp.API`

![Запуск приложения](https://github.com/user-attachments/assets/b56b49bf-1aca-49bc-97dd-bf7b10d6ebf5)

4. Проверьте endpoint: `http://localhost:[port]/weatherforecast`, port - посмотрите в логах сервера

![Результат API](https://github.com/user-attachments/assets/57ab9caf-3f94-4903-a954-4a312cbd1759)

**Примечание**: Номер порта может отличаться

## Настройка системы контроля версий

### Инициализация Git
1. Создайте README.md с содержимым:
```markdown
# SampleApp - приложение для обмена сообщениями
```

2. Инициализируйте Git в корне проекта: `git init`
3. Настройте файл `.gitconfig`: name - фамилия и имя, email - сетевое имя @git.scc

```
[user]
    email = сетевое_имя@stud.scc
    name = Фамилия Имя

```

4. Добавьте файлы: `git add -A`
5. Сделайте коммит: `git commit -m "Создание проекта API"`
6. Добавьте удаленный репозиторий: `git remote add origin <link>`
7. Отправьте изменения: `git push origin master`

## Разработка домена приложения

### Создание ветки для разработки
```bash
git switch -c sprint1
```
**Примечание**: 
- Просмотр локальных веток: `git branch`
- Все ветки: `git branch -a`

### Модель пользователя
Создайте папку `Entities` в проекте `SampleApp.API` и добавьте класс User:

```csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}
```

**Замечание**: 
- Для небольших моделей можно использовать `record` вместо `class`
- Установите расширение **CSharpier - Code formatter**. Используйте `Shift + Alt + F` для форматирования кода.

### Создание интерфейса репозитория
Создайте папку `Interfaces` и добавьте интерфейс:

```csharp
public interface IUserRepository
{
    User CreateUser(User user);
    List<User> GetUsers();
    User EditUser(User user, int id);
    bool DeleteUser(int id);
    User FindUserById(int id);
}
```

## Реализация механизма хранения данных

Создайте папку `Repositories` и добавьте реализацию репозитория:

```csharp
public class UsersMemoryRepository : IUserRepository
{
    public List<User> Users { get; set; } = new List<User>();

    public User CreateUser(User user)
    {
        Users.Add(user);
        return user;
    }

    public bool DeleteUser(int id)
    {
        var result = FindUserById(id);
        Users.Remove(result);
        return true;
    }

    public User EditUser(User user, int id)
    {
        var result = FindUserById(id);
        result.Name = user.Name;
        return result;
    }

    public User FindUserById(int id)
    {
        var result = Users.Where(u => u.Id == id).FirstOrDefault();

        if (result == null)
        {
            throw new Exception($"Нет пользователя с id = {id}");
        }

        return result;
    }

    public List<User> GetUsers()
    {
        return Users;
    }
}
```

# Очистка проекта

- папка `Controllers`
- appsettings.Development.json`.
- SampleApp.API.http
- из файла `SampleApp.csprojs` строку

```xml
 <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="9.0.9" />
```
- класс `WeatherForecast.cs`
- в `Program.cs` оставьте только:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();

```
- выполните `dotnet build`, команда должна выполняться успешно

## Создание контроллера пользователей

Создайте `UsersController` в папке `Controllers`:

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserRepository _repo;
    
    public UsersController(IUserRepository repo)
    {
        _repo = repo;
    }

    [HttpPost]
    public ActionResult CreateUser(User user)
    {
        return Ok(_repo.CreateUser(user));
    }
    
    [HttpGet]
    public ActionResult GetUsers()
    {
        return Ok(_repo.GetUsers());
    }
    
    [HttpPut]
    public ActionResult UpdateUser(User user)
    {
        return Ok(_repo.EditUser(user, user.Id));
    }

    [HttpGet("{id}")]
    public ActionResult GetUserById(int id)
    {
        return Ok(_repo.FindUserById(id));
    }

    [HttpDelete("{id}")]
    public ActionResult DeleteUser(int id)
    {
        return Ok(_repo.DeleteUser(id));
    }
}
```

## Настройка Swagger

### Установка пакета

- в проекте API

```bash
dotnet add package Swashbuckle.AspNetCore
```

Убедитесь, что файл `.csproj` выглядит так:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Swashbuckle.AspNetCore" Version="10.0.1" />
  </ItemGroup>
</Project>
```

### Настройка Program.cs
Замените содержимое `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSwaggerGen();

var app = builder.Build();
app.UseSwagger();
app.UseSwaggerUI();
app.MapControllers();
app.Run();
```

### Проверка Swagger
1. Запустите приложение: `dotnet run`
2. Откройте Swagger UI: `http://localhost:[port]/swagger/index.html`
3. Протестируйте endpoint `GET /api/Users`

![Swagger UI](https://github.com/user-attachments/assets/9c3df6ae-040c-43b2-bcf1-fd51defa80e3)

## Решение ошибки Dependency Injection

При запуске вы можете получить ошибку:
```
Unable to resolve service for type 'SampleApp.API.Interfaces.IUserRepository' while attempting to activate 'SampleApp.API.Controllers.UsersController'.
```

![Ошибка DI](https://github.com/user-attachments/assets/22dac565-98fc-4d70-85f7-423f8ebedae8)

### Регистрация сервиса в DI контейнере
Добавьте в `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSwaggerGen();
builder.Services.AddSingleton<IUserRepository, UsersMemoryRepository>(); // Добавьте эту строку

var app = builder.Build();
app.UseSwagger();
app.UseSwaggerUI();
app.MapControllers();
app.Run();
```

**Объяснение**: Контроллер запрашивает `IUserRepository` в конструкторе, и DI контейнер должен знать, какую реализацию предоставить.

После настройки DI все endpoints должны работать:

![Работающие endpoints](https://github.com/user-attachments/assets/0ed347d7-5f9a-44d4-be6c-53529dc7c756)

## Валидация данных

### Установка FluentValidation
```bash
dotnet add package FluentValidation
```

### Создание валидатора
Создайте папку `Validations` и добавьте класс `UserValidator`:

```csharp
public class UserValidator : AbstractValidator<User>
{
    public UserValidator()
    {
        RuleFor(u => u.Name)
            .NotEmpty().WithMessage("Имя обязательно")
            .Length(2, 50).WithMessage("Имя должно быть от 2 до 50 символов")
            .Must(StartsWithCapitalLetter).WithMessage("Имя должно начинаться с заглавной буквы");
            
        RuleFor(u => u.Id)
            .GreaterThan(0).WithMessage("ID должен быть положительным числом");
    }

    private bool StartsWithCapitalLetter(string name)
    {
        if (string.IsNullOrEmpty(name)) return false;
        return char.IsUpper(name[0]);
    }
}
```

### Применение валидатора в контроллере
Обновите метод `CreateUser` в контроллере:

```csharp
[HttpPost]
public ActionResult CreateUser(User user)
{
    var validator = new UserValidator();
    var result = validator.Validate(user);
    
    if (!result.IsValid)
    {
        throw new Exception($"{result.Errors.First().ErrorMessage}");
    }
    
    return Ok(_repo.CreateUser(user));
}
```

# Аннотации Swagger

- установите пакет `Swashbuckle.AspNetCore.Annotations`
- настройте Swagger, в поле URL и Email напишите свои данные

Program.cs
```Csharp
builder.Services.AddSwaggerGen(c =>
{
    c.EnableAnnotations();
    c.SwaggerDoc(
        "v1",
        new OpenApiInfo
        {
            Title = "SampleApp",
            Version = "v1",
            Description = "API для пользователей",
            Contact = new OpenApiContact
            {
                Url = new Uri("http://prep.scc/~asv"),
                Email = "asv@prep.scc",
            },
        }
    );
});
```

- пример аннотации конечной точки вывода всех пользователей

```csharp
    [HttpGet]
    [SwaggerOperation(
        Summary = "Получение списка пользователей",
        Description = "Возвращает все пользователей",
        OperationId = "GetProducts"
    )]
    [SwaggerResponse(200, "Список пользователей получен успешно", typeof(List<User>))]
    [SwaggerResponse(404, "Пользователи не найдены")]
    public ActionResult GetUsers()
    {
        return Ok(_repo.GetUsers());
    }
```
- подпишите все конечные точки в API


## Тестирование API в Postman
- Используйте Postman для отправки HTTP запросов.

## Практические задания

### Задание 1: Тестирование валидации
Протестируйте валидацию при отправке POST запроса на создание пользователя во всех средствах тестирования API.

**Коммит**: "Проверка валидации"

### Задание 2: Модель Role
Создайте модель `Role` и реализуйте для нее:
- Интерфейс `IRoleRepository`
- Репозиторий `RoleMemoryRepository`
- Контроллер `RolesController`
- Валидатор `RoleValidator`

**Коммит**: "Создание RestAPI контроллера для пользователей и ролей"

### Задание 3: Правильные статус-коды
Измените метод создания пользователя для возврата статус-кода `201 Created` вместо `200 OK`:

```csharp
[HttpPost]
public ActionResult CreateUser(User user)
{
    var validator = new UserValidator();
    var result = validator.Validate(user);
    
    if (!result.IsValid)
    {
        return BadRequest(result.Errors.First().ErrorMessage);
    }
    
    var createdUser = _repo.CreateUser(user);
    return CreatedAtAction(nameof(GetUserById), new { id = createdUser.Id }, createdUser);
}
```

**Коммит**: "Реализация статус-кода 201 в методе контроллера для создания пользователя"

**Задание 4**: Асинхронная версия репозитория
```csharp
public interface IUserRepository
{
    Task<User> CreateUserAsync(User user);
    Task<List<User>> GetUsersAsync(UserRequestOption option);
    Task<User> EditUserAsync(User user, int id);
    Task<bool> DeleteUserAsync(int id);
    Task<User> FindUserByIdAsync(int id);
    Task<User> FindUserByLoginAsync(string login);
}
```
**Коммит**: "Асинхронная версия репозиториев"

**Задание 5**: напишите unit-тесты на xUnit, кототорые проеряют
- crud операции репозитория
- валидацию пользователя

**Коммит**: "Протестирована валидация и crud операции репозитория"

**Задание 6**: попробуйте использовать механизм minimal API вместо контроллеров (опционально)


### Перенос изменений в master ветку

- git status
- git add -A
- git commit -m "Выполнен sprint1"
- git switch master
- git rebase sprint1
- git push origin master


## Решение возможных проблем

### Ошибки скачивания пакетов NuGet:
```bash
dotnet nuget locals all --clear
dotnet dev-certs https --check --trust
```
Или удалите `nuget.config` и перезагрузите проект.

# Настройка .gitconfig для push на github
```
[http]
 postBuffer = 157286400
 proxy="http://gate-espd.scc:3128"
 sslVerify = false
```
