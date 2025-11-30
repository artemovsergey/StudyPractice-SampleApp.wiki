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

## Всплывающие сообщения (toast)

- установите пакет `npm install ngx-toastr`

- настройке ng-toast в app.config.ts:


```ts
import { provideToastr} from 'ngx-toastr'
...
provideToastr({
      timeOut: 10000,
      positionClass: 'toast-bottom-right',
      preventDuplicates: true,
    })
```

- добавьте стили в раздел `styles`:

angular.json
```ts
"./node_modules/ngx-toastr/toastr.css",
```

- в компоненте регистрации примените уведомление об усперной или неуспешной попытке зарегистрировать пользователя. Для этого внедрите сервис в компонент

```ts
import { ToastrService } from 'ngx-toastr';
...
toastService = inject(ToastrService);
```

- при успешной попытке примените логику:

```ts
 this.toastService.success("Пользователь зарегистрирован")
```

**Задание**: Перепишите систему всплывающих сообщений на Angular Material есть своя система уведомлений `MatSnackBar`, которая работает так:

```ts
import { MatSnackBar } from '@angular/material/snack-bar'
...
snackBar: MatSnackBar = inject(MatSnackBar)
```

- логика применения

```ts
openSnackBar(message: string) {
 this.snackBar.open(message, "", { duration: 3000});
}

...

this.openSnackBar("Пользователь успешно зарегистрирован!")
```

**Замечание**: для плавной работы анимаций во время уведомлений надо настроить

app.config.ts
```ts
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';
...
provideAnimationsAsync(),
```





В папке src создадим новую папку `interceptors` (перехватчики) и реализуем перехватчик `error.interceptor.ts` всех ошибок в приложении:

error.interceptor.ts
```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { NavigationExtras, Router } from '@angular/router';
import { ToastrService } from 'ngx-toastr';
import { catchError, throwError } from 'rxjs';

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  
  const router = inject(Router);
  const toast =  inject(ToastrService);
   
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

              toast.error(modalStateErrors.flat().toString())
              throw modalStateErrors.flat();
            } 
            else{
              toast.error(e.statusText + ": " + e.error.message, e.status)
            }
            break;

          case 401:
            toast.error(e.statusText, e.status)
            break;
          case 404:
            toast.error(e.statusText, e.status)
            router.navigate(["/not-found"]);
            break;
          case 500:
            const navigationExtras: NavigationExtras = {state: {error: e.error}}
            toast.error(e.statusText, e.status)
            router.navigateByUrl('/error-server', navigationExtras);
            break;    
          default:
            toast.error("Произошла непредвиденная ошибка");
            console.log(e);
            break;
        }
      }
      return throwError(() => e)
    })
  );
};
```

- подключите перехватчик в app.config.ts

```ts
provideHttpClient(withInterceptors([errorInterceptor]))
```






