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

- для включения валидации на форме надо в атрибуте теге form написать атрибту ```[formGroup]="signForm"```, также убрать явную привязку данных в input. Теперь input будет выглядеть так:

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



# Входные и выходные параметры

# Interceptors

# Маршруты по сегментам

# Spinner loading

# Пакет ngx-toastr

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