# Валидация в формах Angular

## Блок кода для отладочной информации

```html
        <div *ngIf="signForm.invalid">
            <p>
                Значение формы: {{signForm.value | json}}
            </p>
            <p>
                Статус формы: {{signForm.status| json}}
            </p>
            <p>
                Проверка логина: {{signForm.hasError('checkConfirmLogin') | json }}
            </p>
        </div>
```

- объявите в компоненте SignComponent переменную ```sign: FormGroup```
- в конструкторе компонента мы на поля с именем login и password привязываем встроенные валидаторы, а также на всю форму привязываем наш собственный валидатор для проверки логина пользователя.

```ts
    this.signForm = new FormGroup({
      login: new FormControl("", [Validators.required]),
      password: new FormControl("", [Validators.maxLength(8)])
    }, {validators: [this.checkLoginValidator]})
```

далее приводится метод валидатора

```ts
private checkLoginValidator : ValidatorFn = (control: AbstractControl): ValidationErrors | null => {
    const login = control.get('login');    
    if(login?.value == "admin"){
      console.log("логин: ", login!.value)
      return { "checkConfirmLogin": "Недопустимый логин пользователя!" }
    }
    return null
}
```

для примера можно посмотреть как работают валидаторы для отдельного контрола в форме, тогда их надо привязывать отдельно

```ts
// валидатор для login
  private nameValidator(nameRe: RegExp): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
      const forbidden = nameRe.test(control.value);
      return forbidden ? {forbiddenName: {value: control.value}} : null;
    };
  }
  
  //валидатор для password
  private passwordLengthValidator = () : ValidatorFn => {
      return (control: AbstractControl): ValidationErrors | null => {
    
      if (control.value === "123" ) {
        return { "login = 123": true };
      }

      return control.value
      }
  }
```

- Подключите модуль `ReactiveFormsModule` для включения валидации на форме надо написать атрибт ```[formGroup]="signForm"```, также убрать явную привязку данных в input. Теперь input будет выглядеть та:

```
<input matInput formControlName="login" type="text" autocomplete="off" />
```

Также сделайте для других полей, которым нужна валидация

Ниже приводится блок кода, который показывает информацию, если срабатывают валидаторы

```html
        <div class="alert" *ngIf="signForm.hasError('checkConfirmLogin') && (signForm.touched || signForm.dirty)">
            <label>
                Недопустимый логин пользователя!
            </label>
        </div>
```

**Замечание**: раньше мы передавали в метод sign(this.model), а теперь у нас нет модели, а есть состояние формы this.signForm.value

# SnackBar

- в компоненте SignComponent объявите переменную ```snackBar: MatSnackBar = inject(MatSnackBar)```. Для этого в секцию imports поместите модуль ```MatSnackBarModule````.

- далее, создайте метод

```
  openSnackBar(message: string) {
    this.snackBar.open(message, "", { duration: 3000});
  }
```

- теперь можно этот метод вызвать, например, при успешной регистрации пользователя со значением параметра message = "Пользователь успешно зарегистрирован!".

# Пакет ngx-toastr

- установите пакет, добавив в ```package.json``` новую строку в секцию ```dependencies``` под названием  "ngx-toastr": "^19.0.0"
- выполните в командной строке в проекте Angular команду: npm install
- в app.config.ts в секцию providers добавьте новый пункт 

```ts

import { provideToastr } from 'ngx-toastr';

provideToastr({
                timeOut: 10000,
                positionClass: 'toast-bottom-right',
                preventDuplicates: true,
              })
...


```

- в файле angular.json в секцию styles добавьте стили "./node_modules/ngx-toastr/toastr.css"
- теперь вы можете внедрять сервиc всплывающиз сообщений в компоненты. Так, например, для работы в SignComponent нам надо запросить объект в конструкторе


```
constructor(private toast: ToastrService)
```

предварительно импортировав данный класс ```import { ToastrService } from 'ngx-toastr';```

- далее, при успешной регистрации можно показать пользователю сообщение путем вызова метода ```this.toast.success("Пользователь зарегистрирован")```
Замечание: вам также понадобится подключить провайдер `provideAnimationsAsync()`:

app.config.ts
```ts
import {provideAnimationsAsync} from '@angular/platform-browser/animations/async'
```


# Входные и выходные параметры

# Interceptors

# Маршруты по сегментам

# Spinner loading



# Guards

```
ng g guard auth --skip-tests
```

# HttpParams

# HttpHeaders

```ts
    postData(user: User){     
        const myHeaders = new HttpHeaders().set("Accept", "application/json");
        return this.http.post("http://localhost:3000/postuser", user, {headers:myHeaders}); 
    }
```

# query params

```html
  <a routerLink="/item/5" [queryParams]="{>product':'phone', 'price': 200}">Item 5</a>
```

# CanDeactivate на форме регистрации

```canActivate``` проверяет возможность перехода на определенный компонент, а ```сanDeactivate``` проверяет возможность ухода с определенного компонента


# Bootwatch

- https://bootswatch.com/

- npm install bootwatch


# Shared Module

```ng g m shared --flat```


# Задание

- обработать исключение ```Npgsql.PostgresException```, которое вылетает когда база данных не создана.
- обработать исключение соединения с сервером