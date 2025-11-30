- объявите в компоненте `sign` переменную `signForm: FormGroup`
- в папке `src` создайте новую папку `validators` и создайте в ней пользовательский валидатор:

```ts
import { AbstractControl, ValidationErrors, ValidatorFn } from "@angular/forms";

  export const loginForbiddenValidator: ValidatorFn = (control: AbstractControl): ValidationErrors | null => {
    const login = control.get('login');
    return login?.value === 'admin' ? { checkConfirmLogin: true } : null;
  };
```
- в конструкторе компонента мы на поля с именем `login` и `password` привязываем встроенные валидаторы, а также на всю форму привязываем наш собственный валидатор для проверки логина пользователя.

```ts
    this.signForm = new FormGroup({
      login: new FormControl("", [Validators.required]),
      password: new FormControl("", [Validators.maxLength(8)])
    }, {validators: [loginForbiddenValidator]})
```

# Пример валидаторов (опционально)
- валидаторы для отдельного контрола в форме, тогда их надо привязывать отдельно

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

- подключите модуль `ReactiveFormsModule` для включения валидации на форме надо написать атрибут ```[formGroup]="signForm"```, также убрать явную привязку данных в `input`. Теперь `input` будет выглядеть та:

- в шаблоне `sign.html` в форме подключите атрибут `[formGroup]="signForm"`

```
<input matInput formControlName="login" type="text" autocomplete="off" />
```
- также сделайте для других полей (password), которым нужна валидация

Ниже приводится блок кода, который показывает информацию, если срабатывают валидаторы

```html
  <div class="alert">
    @if(signForm.hasError('checkConfirmLogin') && (signForm.touched || signForm.dirty)) {
    <label> Недопустимый логин пользователя! </label>
    }
  </div>
```

- передайте в метод `register()` вместо `this.model`, состояние формы `this.signForm.value`

- настройте цвет текста

```
<h1 style="font-size: 2rem; color:#3F51B5; font-weight:500"> Регистрация </h1>
```

- примените условие включения кнопки, если валидация формы пройдена

`
[disabled]="!signForm.valid"
`

- проверьте стили для формы и сообщений валидации

sign.scss
```scss
.alert{
    color: red;
    text-align: center;
    margin: 1rem;
}
```

<img alt="image" src="https://github.com/user-attachments/assets/357021c7-df58-48fb-9cf8-a8d121315042" />

- пользовательский валидатор

<img alt="image" src="https://github.com/user-attachments/assets/6b8817c5-7b3e-44b9-a722-5aa5658982a4" />



## Блок кода для отладочной информации (для отладки)

```html
  <div>
    @if(signForm.invalid){
        <p>Значение формы: {{ signForm.value | json }}</p>
        <p>Статус формы: {{ signForm.status | json }}</p>
        <p>Проверка логина: {{ signForm.hasError('checkConfirmLogin') | json }}</p>
    }
  </div>
```

<img alt="image" src="https://github.com/user-attachments/assets/2022ae42-778b-4d8b-a0dc-25cb6fb3c1f4" />


- добавьте подписи ошибок под каждым полем
- для login

```html
      <mat-error>
        @if(signForm.touched && signForm.get('login')?.hasError('required')) { Логин обязателен. }
      </mat-error>
```

- для password

```html
      <mat-error>
        @if(signForm.get('password')?.hasError('maxlength')) {
           Максимум 8 символов. 
        }
      </mat-error>
```

<img alt="image" src="https://github.com/user-attachments/assets/6ba80881-7059-4f09-9c35-6213014d49b8" />

# Задание

- напишите асинхронный валидатор
- для этого создайте endpoint в API, который проверяет логин пользователя на уникальность
- создайте асинхронный валидатор на фронтенде, который будет обращаться к новому endpoint и выводить сообщение в компонент регистрации


# Commit 

- git add -A
- git commit -m "Выполнен sprint6: Валидация на фронтенде"
- git switch master
- git rebase sprint6

