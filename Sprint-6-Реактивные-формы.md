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

- настройте цвет текста

```
<h1 style="font-size: 2rem; color:#3F51B5; font-weight:500"> Регистрация </h1>
```

- примените условие включения кнопки, если валидация формы пройдена

`
[disabled]="!signForm.valid"
`

- проверьте стили для формы и сообщений валидации

```scss
.sign{
    margin:1rem;
    padding-top: 10rem;
    justify-items: center;
}

.alert{
    color: red;
    text-align: center;
    margin: 1rem;
}
```

