- git status
- git switch -c sprint5

# Компоненты Header и Users

- создайте компоненты `header` и `users`. Для этого выполните команды: 

```
ng g c header
ng g c users
```

# Настройка маршрутизации

app.routes.ts
```ts
export const routes: Routes = [
    { path: 'users', component: Users },
    { path: 'home', component: Home },
    { path: '', component: Home },
];
```

- в шаблоне `app` внесите изменения

```html
<app-header/>
<router-outlet/>
```

- в app.ts импортируйте:

```ts
imports: [RouterOutlet, Header]
```

# Настройка темы Angular Material

в `angular.json` в разделе `styles` подключите предустановленную тему:

```json
"styles": [
        "@angular/material/prebuilt-themes/indigo-pink.css",
        "src/styles.scss"
    ],
```

## Material Icons

- установка пакета для локальной разработки `npm install material-design-icons-iconfont`
- подключение пакета в `styles.scss`.

`@import '../node_modules/material-design-icons-iconfont/dist/material-design-icons.css';`

**Замечание**: поместите @import после @use

- подключите в компоненте `header` модули:

```ts
imports: [CommonModule, MatIconModule, MatToolbarModule, MatButtonModule],
```

- в шаблоне компонента header

```html
<mat-toolbar color="primary">

  <button mat-button >
    <mat-icon>
      home
    </mat-icon>
    Home
  </button>

</mat-toolbar>
```

<img alt="image" src="https://github.com/user-attachments/assets/4556a194-36b9-4444-91a5-5e3bcf57f75f" />


# Компонент Users

- добавьте новую кнопку в `mat-toolbar` в `header` для отображения пользователей, а также примените маршрутизацию к этой кнопке к компоненту `users` по нажатию на кнопку. Для этого импортируйте модуль `RouterModule` в компонент `header`.

```html
  <button mat-button [routerLink] = "['/users']">
      <mat-icon>
          people
      </mat-icon>
      Пользователи
  </button>
```

- сделайте ссылку на корневую страницу для кнопки с домом.

<img alt="image" src="https://github.com/user-attachments/assets/e5e290b1-8345-473e-b571-4473ac1e6779" />

**Задание**: перенесите функционал вывода списка пользователей из компонента `home` в компонент `users`. В компоненете `home` в шаблоне оставьте только приветствие пользователя.

home.html
```html
<h1> Добро пожаловать </h1>
```

<img alt="image" src="https://github.com/user-attachments/assets/36d469b0-18e2-4eb6-b31e-19217c8a9085" />

<img alt="image" src="https://github.com/user-attachments/assets/e7da22c8-2991-4b9a-a1af-c971cf86d9fb" />


# Стилизация App

app.scss
```scss
:host{
    display: flex;
    flex: 1;
    flex-direction: column;
    height: 100vh;
}
```

# Стилизация Users

users.scss
```scss
:host{
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 1rem;
    margin: 1rem;
}
```

# Стилизация Home

home.scss
```scss
:host{
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 1rem;
    margin: 1rem;
    justify-content: center;
    align-items: center;
}
```

<img alt="image" src="https://github.com/user-attachments/assets/a6aa399d-49fb-4b0b-bd31-7de385940404" />


# Компонент Auth

- создайте компонент auth: `ng g c auth`
- в шаблоне компонента `auth` создайте форму:

```html
<div class="auth">
    <h1> Авторизация </h1>
    <form (ngSubmit)= "login()">
        <p>
            <input placeholder="Login" name="login" [(ngModel)]="model.login"/>
        </p>
        <p>
            <input placeholder="Password" name="password" [(ngModel)]="model.password"/>
        </p>
       <button type="submit">Отправить</button>
    </form>
</div>
```

в компоненте `auth` создайте свойство `model:any = {}` и метод:

```ts
  login(){
    console.log(this.model)
  }
```

- импортировать модуль `FormsModule` для работы директивы `[(ngModel)]`.
- создайте в `app.routes.ts` новый маршрут `{ path: 'auth', component: Auth }`
- проверьте работу формы в консоли браузера




# Стилизация Auth

auth.scss
```scss
:host{
    flex: 1;
    display: flex;
}

.auth{
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 2rem;
    justify-content: center;
    align-items: center;

    & form{
        display: flex;
        flex-direction: column;
        gap: 1rem;
        width: max-content;
    }
}
```

<img alt="image" src="https://github.com/user-attachments/assets/0bf06ba6-fb65-4ca7-a5f7-319346a1c458" />


# Подключение компонентов Angular Material

- замените тег `input` для логина и пароля:

```html
  <mat-form-field>
      <mat-label>Login</mat-label>
      <input matInput name="login" type="text" [(ngModel)] = "model.login" />
  </mat-form-field>
```

```html
    <mat-form-field>
        <mat-label>Password</mat-label>
        <input matInput name="password" type="password" [(ngModel)] ="model.password" />
    </mat-form-field>
```

- замените отображение кнопки

```html
    <button mat-flat-button color="primary" type="submit">
        <mat-icon>
          login
        </mat-icon>
        Войти
    </button>
```

- проверьте импорт в компоненте `auth`: должны быть `FormsModule, MatInputModule, MatFormFieldModule, MatIconModule, MatButtonModule`

> **Замечание**: в консоли браузера может быть предупреждение про autocompele для полей ввода. Поставьте атрибут `autocomplete="off"` для полей ввода.

<img alt="image" src="https://github.com/user-attachments/assets/6b0a3a5e-e05f-458a-9496-ff16ec7a6c0b" />



# Создание метода авторизации в API

- добавьте сингнатуру в интерфейс IUserRepository и метод `User FindUserByLogin(string login)`
- реализуйте логику метода в `UserRepository`
- создайте метод `POST /api/Users/Login` в `UsersController`.

```Csharp
    [HttpPost("Login")]
    public ActionResult Login(UserDto userDto)
    {
        var user = _repo.FindUserByLogin(userDto.Login);
        return CheckPasswordHash(userDto, user);
    }
```

- проверку логики пароля вынесите в отдельный приватный метод, который поместите в `Users Controller`

```Csharp
private ActionResult CheckPasswordHash(UserDto userDto, User user)
    {

        using var hmac = new HMACSHA256(user.PasswordSalt);
        var computedHash = hmac.ComputeHash(Encoding.UTF8.GetBytes(userDto.Password));

        for (int i = 0; i < computedHash.Length; i++)
        {
            if (computedHash[i] != user.PasswordHash[i])
            {
                return Unauthorized($"Неправильный пароль");
            }
        }

        return Ok(user);
    }
```

- проверьте работу метода в API в swagger




# AuthService

- создайте сервис ```auth.service.ts```:

```
ng g s ../services/auth --type=service
```

```ts
@Injectable({
  providedIn: 'root'
})
export class AuthService {

  http = inject(HttpClient)
  currentUser = signal<User | null>(null)

  login(model: any) : Observable<User | null> {
     return this.http.post<User>(`${environment.api}/Users/Login`, model, this.generateHeaders()).pipe(
      map((response: User) => {
        const user = response;
        if(user){
          localStorage.setItem("user",JSON.stringify(user))
          this.currentUser.set(user)
          return user;
        }
        else{
          console.log(response)
          return null;
        }
      })
    )
  }

  private generateHeaders = () => {
    return {
      headers: new HttpHeaders({'Content-Type': 'application/json','Authorization': ""})
    }
  }

}
```

- в компонента `auth` вызовите метод `auth` сервиса `authService`, предварительно запросив его в конструкторе компонента `authService = inject(AuthService).

```ts
  login(){
      this.authService.login(this.model).subscribe({
        next: (v) => console.log(v),
        error: (e) => console.error(e),
        complete: () => console.info('complete') 
    })
  }
```

**Замечание**: Observable-объекты - это ленивые объекты, на которые надо подписаться, чтобы получить результат. После успешного ответа от API, мы сохраняем пользователя в ```localStorage``` браузера, сериализуя json в строку.

- после успешной авторизации надо выполнить переход на компонент `home`. Для этого создайте объект роутера:

```ts
router = inject(Router)
```
- добавьте логику перехода в методе `login` компонента `auth`:

```ts
  login() {
    this.authService.login(this.model).subscribe({
      next: (v) => {console.log(v); this.router.navigate(["/"]) },
      error: (e) => console.error(e),
      complete: () => console.info('complete'),
    });
  }
```



- проверьте `localStorage` на предмет объекта по ключу `user`




# Регистрация

- создайте новый компонент `sign`
- добавьте в `authService` метод `register`:

```ts
  register(model: any) {
    return this.http.post(environment.api + '/Users', model);
  }
```

- теперь в компоненте `sign` создайте метод `sign`, который вызывает метод `register` сервиса `AuthService`:
- создайте в `sign` модель `model: any = {}`

```ts
  sign() {
    this.authService
      .register(this.model)
      .subscribe({ next: (r) => console.log(r), error: (e) => console.log(e.error) });
  }
```

- в шаблоне компонента `sign` в форме примените метод `sign` в качестве обработчика кнопки через событие `(click)`:

```html
<div class="sign">
    <h1> Регистрация </h1>
    <form (ngSubmit)= "sign()" autocomplete="off">
        <p>
            <mat-form-field>
                <mat-label>Login</mat-label>
                <input matInput name="login" type="text" [(ngModel)] = "model.login" autocomplete="off" />
            </mat-form-field>
        </p>
        <p>
            <mat-form-field>
                <mat-label>Password</mat-label>
                <input matInput name="password" type="password" [(ngModel)] ="model.password" autocomplete="off" />
            </mat-form-field>
        </p>
        <button color="primary" mat-flat-button type="submit">
            Создать
        </button>
    </form>
</div>
```

- проверьте импорт модулей в компоненте `sign`

```ts
imports: [CommonModule, FormsModule, MatInputModule, MatIconModule, MatButtonModule]
```

**Задание**: при успешной регистрации перейдите на компонент авторизации.


# Условный рендеринг и работа с состоянием

- создайте кнопку выхода в шаблоне компонента `header`

```html
    <button mat-button type="button">
        <mat-icon>
          logout
        </mat-icon>
        Выход
    </button>
```

- если пользователь авторизован, то надо показывать кнопку выхода и кнопку списка всех пользоватлей,а если нет, то не показывать кнопки

```ts
  @if(authService.currentUser() != null){

  }
```

- в сервисе `authService` напишите логику метода `logout`для выхода:

```ts
  logout() {
    localStorage.removeItem('user');
    this.currentUser.set(null);
  }
```

- далее метод будет выполняться по событию `(click)`:

**Задание**: после выполения метода `logout()` надо перейти на компонент авторизации
**Задание**: добавьте кнопку "Авторизация" в компонент `header`, которую показывать, если польватель не авторизован




