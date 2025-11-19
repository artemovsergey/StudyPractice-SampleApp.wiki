# Начало работы

- откройте командную строку, 
- создайте папку SampleApp: `mkdir SampleApp`
- перейдите в нее: `cd SampleApp`
- выполните команду `code .` для открытия проекта SampleApp в Visual Code

# Подготовка редактора Visual Code
- File - Autosave
- проверка расширений для работы .NET и Angular
- установите расширение Material Icons для удобства работы и включите с помощью команды `>material icon` по F1
- в настройках vscode найдите меню settings => exclude: внесите шаблоны для `bin` и `obj`
- добавьте горячие клавиши `Shift + Пробел` для "лампочки".

<img alt="image" src="https://github.com/user-attachments/assets/e3a0405d-5a93-411c-a75b-e8713b4c6f96" />


**Замечание**: при работе со средой .NET можно применять Visual Studio или Rider

# Использование dotnet cli для построения архитектуры приложения

- проверьте версию .net командой: `dotnet --version`. Версия: 9.0.37

- создайте проект webapi: `dotnet new webapi -controllers -o SampleApp.API`

- добавьте файл решения, находясь в папке рабочей директории, командой `dotnet new sln`

- добавьте в решение проект API - `dotnet sln add SampleApp.API`

- проверьте добавление командой: `dotnet sln list`

- добавьте файл `.gitignore` (на уровне проекта API) - `dotnet new gitignore`

Для проверки работоспособности приложения перейдите в проект SampleApp.API и запустите API: `dotnet run`.

<img alt="image" src="https://github.com/user-attachments/assets/b56b49bf-1aca-49bc-97dd-bf7b10d6ebf5" />

**Замечание**: для горячей перезагрузки сервера примените команду ```dotnet watch run --project SampleApp.API```.

По конечной точке `http://localhost:5290/weatherforecast` должен выводится результат в формате json.

<img alt="image" src="https://github.com/user-attachments/assets/57ab9caf-3f94-4903-a954-4a312cbd1759" />

**Примечание**: номер порта может быть другим.

- добавьте в решение файл `README.md`. В нем напишите заголовком первого уровня: `SampleApp - приложение для обмена сообщениями`

- откройте новое окно терминала и инициализируйте в корне проекта git командой: `git init`
- найдите файл .gitconfig и напишите в name - фамилию и имя, в email - сетевое имя @git.scc
- добавьте все изменения: `git add -A`
- фиксация изменений в ветке master: `git commit -m "Создание проекта API"`
- создайте на сервере gogs удаленный репозиторий `git remote add origin <link>`
- выполните `git push origin master`

# Разработка домена приложения. Модель пользователя

 - создайте новую ветку от мастер-ветки: git switch -c sprint1
Примечание: чтобы просмотреть все ветки в текущем репозитории используйте команду `git branch`. Команда `git branch -a` показывает все ветки.

- cоздайте в проекте ```SampleApp.API``` папку ```Entities```, в которой создайте класс **User**

**Замечание**: вместо класса для небольших моделей можно использовать `record`.

**Примечание**: используйте сочетание клавиш Shift + Alt + F для форматирования кода


```Csharp
public class User{
    public int Id {get; set;}
    public string Name {get ;set;} = String.Empty;
}
```

# Интерфейсы

Создайте папку ```Interfaces``` и поместите следующий интерфейс IUserRepository

```Csharp
public interface IUserRepository
{
   User CreateUser(User user);
   List<User> GetUsers();
   User EditUser(User user, int id);
   bool DeleteUser(int id);
   User FindUserById(int id);
}
```

- асинхронная версия c UserRequestOption (опционально)

```Csharp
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

# Реализация механизма хранения данных

Создайте папку ```Repositories``` и поместите там следующий класс ```UserMemoryRepository```, который будет имплементировать (реализовывать) интерфейс ```IUserRepository```.

```Csharp
public class UsersMemoryRepository : IUserRepository
{
    public IList<User> Users { get; set; } = new List<User>();
  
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
        return (List<User>)Users;
    }
}
```

**Примечание**: очистите папку ```Controllers``` от файла `WeatherForecastController` и файл модели `WeatherForecast`. Также удалите файл с расширением .http и appsettings.Development.json.

# Создание UsersController для управления пользователями

```Csharp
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
    public ActionResult CreateUser(User user){
        return Ok(_repo.CreateUser(user));
    }
    
    [HttpGet]
    public ActionResult GetUser(){
        return Ok(_repo.GetUsers());
    }
    

    [HttpPut]
    public ActionResult UpdateUser(User user){
       return Ok(_repo.EditUser(user, user.Id));
    }

    [HttpGet("{id}")]
    public ActionResult GetUserById(int id){
       return Ok(_repo.FindUserById(id));
    }

    [HttpDelete]
    public ActionResult DeleteUser(int id){
        return Ok(_repo.DeleteUser(id));
    }

}
```



**Замечание**: для .net9 по умолчанию swagger отсутствует, поэтому надо его подключить c помощью пакета `Swashbuckle.AspNetCore`:
`dotnet add package Swashbuckle.AspNetCore`

- после установки пакета проверь файл .csproj, также удалите пакет с OpenAPI

```csproj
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


## Настройка Swagger

- откройте Program.cs и оставьте следующее содержимое:

```Csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();

```

- подключите swagger

```Csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSwaggerGen();

var app = builder.Build();
app.UseSwagger();
app.UseSwaggerUI();
app.MapControllers();
app.Run();

```

- запустите API: `dotnet run` и в средстве Swagger по адресу `http://localhost:[port]/swagger/index.html` попробуйте выполнить конечную точку для получения всех пользователей.

<img alt="image" src="https://github.com/user-attachments/assets/9c3df6ae-040c-43b2-bcf1-fd51defa80e3" />


- выполните конечную точку получения всех пользователей `GET /api/Users`

- на текущем моменте при запуске приложения вы можете получить ошибку:

```
Unable to resolve service for type 'SampleApp.API.Interfaces.IUserRepository' while attempting to activate 'SampleApp.API.Controllers.UsersController'.
```

<img width="1366" height="721" alt="image" src="https://github.com/user-attachments/assets/22dac565-98fc-4d70-85f7-423f8ebedae8" />


Эта ошибка говорит о том, что контроллеру в конcтрукторе требуется реализация интерфейса `IUserRepository`, которую мы будем получать из контейнера внедрения зависимостей (DI).


# Контейнер внедрения зависимостей (Dependency Injection)

Контроллер `UsersController` запрашивает в своем конструкторе 

```Csharp
    private readonly IUserRepository _repo;
    public UsersController(IUserRepository repo)
    {
       _repo = repo;
    }
```

реализацию интерфейса `IUserRepository`, который ему должен предоставить DI (Dependency Injection) - контейнер внедрения зависимости встроенный во фреймворк ASP Core. Для этого надо зарегистрировать сервис в коллекции сервиcов в проекте API.

Program.cs
```Csharp
builder.Services.AddSingleton<IUserRepository, UsersMemoryRepository>();
```

- запустите проект и проверьте все конечные точки по пути `http://localhost:[port]/swagger/index.html`

<img  alt="image" src="https://github.com/user-attachments/assets/0ed347d7-5f9a-44d4-be6c-53529dc7c756" />


# Валидация

## FluentValidation

Установите пакет ```FluentValidation```:

```
dotnet add package FluentValidation
```

Создайте в папке ```Validations``` новый класс.

```Csharp
    public class UserValidator : AbstractValidator<User>
    {
        public UserValidator()
        {
            RuleFor(u => u.Name)
                .Must(StartsWithCapitalLetter)
                .WithMessage("Имя пользователя должно начинаться с заглавной буквы");
        }

        private bool StartsWithCapitalLetter(string username)
        {
            return char.IsUpper(username[0]);
        }
    }
```

Для применения валидатора к конечной точки создания пользователя внесите изменения в код контроллера ```UsersController```: 


```Csharp
        var validator = new UserValidator();
        var result = validator.Validate(user);
        if(!result.IsValid){
            throw new Exception($"{result.Errors.First().ErrorMessage}");
        }
```

**Примечание**: существуют стандартные способы простой валидации через атрибуты `DataAnnotation` в модели данных.


# Инструменты для тестирования API

1. Протестируйте работу API  и валидацию на примере управления пользователями с помощью встроенного средства Swagger по адресу http://localhost:5137/swagger

2. Postman

3. Запросы посредством файлов с расширением .http. Создайте в корнейвой директории папку ```requests``` в которой создайте файл с расширением http. Например, ```getusers.http```. Для работы этого способа проверьте наличие расширения в vscode: REST Client.

Пример файла get-запроса get.http
```
@api = http://localhost:5137
GET {{api}}/Users
```

Пример файла postuser.http

```
@api = http://localhost:5137
POST {{api}}/Users
Content-Type:  application/json

{
  "id": 0,
  "name": "String" 
}
```

**Задание 1**: проверьте валидацию при отправке POST запроса на создания пользователя во всех средствах тестирования API

**Задание 2**: Создайте модель ```Role```, а также интерфейс, репозиторий, контроллер, валидации.

**Commit**: "Создание RestAPI контроллера для пользователей и ролей"

**Задание 3**: при запросе post на создание нового ресурса обычно принято отвечать кодом ```201```. Примените метод ```Created``` для возврата ответа типа ```ActionResult```

**Commit**: Реализация статус-кода 201 в методе контроллера для создания пользователя

# Перенос изменений ветки `sprint1` в `master`

- проверьте `git status`
- перейдите в `master`
- выполните команду `git rebase sprint1`



##### Возможные ошибки и их решения

Ошибка скачивания пакетов с nuget.org:

- dotnet nuget locals all --clear
- dotnet dev-certs https --check --trust
- или удалить nuget.config и перезагрузить обязательно