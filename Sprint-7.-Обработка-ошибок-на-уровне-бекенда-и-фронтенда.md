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
    public ExceptionHandlerMiddleware(RequestDelegate next, ILogger<ExceptionHandlerMiddleware> logger, IHostEnvironment env)
    {
        _env = env;
        _logger = logger;
        _next = next;
    }

    // когда мы работает с middleware у нас есть доступ к контексту HttpContext
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            // мы получим контекст http и передадим его дальше другому middleware вниз
            await _next(context);
        }
        catch (Exception ex)
        {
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
            case Npgsql.PostgresException ex:
                httpStatusCode = HttpStatusCode.InternalServerError;
                message = ex.Message;
                messagedetail = ex.StackTrace?.ToString();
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
            case SqlTypeException sqlEx:
                httpStatusCode = HttpStatusCode.BadRequest;
                message = sqlEx.Message;
                messagedetail = sqlEx.StackTrace?.ToString();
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

        var options = new JsonSerializerOptions() { PropertyNamingPolicy = JsonNamingPolicy.CamelCase };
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

# Обработка ошибок на уровне фронтенда

## Cистема всплывающих сообщений на Angular Material:  `MatSnackBar`:

```ts
import { MatSnackBar } from '@angular/material/snack-bar'
...
snackBar: MatSnackBar = inject(MatSnackBar)
```

##  Логика применения

- создайте в компоненте sign новый метод

```ts
openSnackBar(message: string) {
 this.snackBar.open(message, "", { duration: 3000});
}
```

- вызовите метод при успеной регистрации: `this.openSnackBar("Пользователь успешно зарегистрирован!")`

<img alt="image" src="https://github.com/user-attachments/assets/d0963dc6-4cf5-42c9-a3c4-32329c1cf98f" />


# Interceptors

- в папке `src` создадим новую папку `interceptors` (перехватчики) и реализуем перехватчик `error.interceptor.ts` всех ошибок в приложении:

error.interceptor.ts
```ts
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  
  const router = inject(Router);
  const matSnackBar = inject(MatSnackBar);
   
  return next(req).pipe(
    catchError(e => {
      if(e){
        console.log(e)
        switch(e.status){
          case 400:
            if(e.error.errors){
              const modalStateErrors = [];
              for(const key in e.error.errors){
                if(e.error.errors[key]){
                  modalStateErrors.push(e.error.errors[key])
                }
              }

              matSnackBar.open(modalStateErrors.flat().toString(), '', { duration: 3000 });
              throw modalStateErrors.flat();
            } 
            else{
              matSnackBar.open(e.statusText + ": " + e.error.message, '', { duration: 3000 });
            }
            break;

          case 401:
            matSnackBar.open(e.statusText, '', { duration: 3000 });
            break;
          case 404:
            matSnackBar.open(e.statusText, '', { duration: 3000 });
            router.navigate(["/not-found"]);
            break;
          case 500:
            const navigationExtras: NavigationExtras = {state: {error: e.error}}
            matSnackBar.open(e.statusText, '', { duration: 3000 });
            router.navigateByUrl('/error-server', navigationExtras);
            break;    
          default:
            matSnackBar.open("Произошла непредвиденная ошибка", '', { duration: 3000 });
            console.log(e);
            break;
        }
      }
      return throwError(() => e)
    })
  );
};
```

- подключите перехватчик, добавив новый параметр в провайдер

app.config.ts
```ts
    provideHttpClient(withInterceptorsFromDi(), withInterceptors([errorInterceptor]))
```

- проверьте работу перехватчика на примере процесса регистрации

<img alt="image" src="https://github.com/user-attachments/assets/a2261775-cf15-4755-8c8f-d0cc7f70c423" />


# Commit

- git add -A
- git commit - m "Выполнен sprint7: Обработка ошибок на фронтенде и бекенде"
- git switch master
- git rebase sprint4


