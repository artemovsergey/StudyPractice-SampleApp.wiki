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
