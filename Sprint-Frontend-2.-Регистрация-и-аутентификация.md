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

- проверьте работу метода аутентификации по логину в swagger

<img alt="image" src="https://github.com/user-attachments/assets/c7ab4f36-d13c-4dc5-ac0d-83ddd0f1e6f6" />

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

- в компонента `auth` вызовите метод `auth` сервиса `authService`, предварительно запросив его в конструкторе компонента:
```ts
authService = inject(AuthService)
```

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

<img alt="image" src="https://github.com/user-attachments/assets/7269d974-f4b5-4f92-9d45-2678aaa1188d" />

- проверьте во вкладке инструментов браузера Application:  `Local Storage` на предмет объекта по ключу `user`

<img alt="image" src="https://github.com/user-attachments/assets/32d31a31-f792-45f8-8323-402b597c0d5e" />

- добавьте условие активности кнопки в компоненте `auth`

auth.html
```html
    <button [disabled]="!model.login || !model.password" mat-flat-button color="primary" type="submit">
      <mat-icon> login </mat-icon>
      Войти
    </button>
```

app.scss
```scss
button[disabled]{
    background-color: #b7b7b7;
}
```

<img alt="image" src="https://github.com/user-attachments/assets/728967a1-e56c-407b-9395-1ea31d702538" />
<img alt="image" src="https://github.com/user-attachments/assets/9a8e6fc3-b0de-4ef0-9154-a5849b94712e" />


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

<img alt="image" src="https://github.com/user-attachments/assets/d153113a-3e0a-430b-9b4d-9540d4743a9c" />

**Задание**: 

- создайте маршрут `sign` в `app.routes.ts`
- настройте стили для компонента `sign`, также как для `auth`
- при успешной регистрации перейдите на компонент авторизации


# Условный рендеринг и работа с состоянием

- создайте кнопку выхода в шаблоне компонента `header`

```html
<mat-toolbar color="primary">

  <div>
    <button mat-button [routerLink]="['/']">
      <mat-icon> home </mat-icon>
      Home
    </button>

    <button mat-button [routerLink]="['/users']">
      <mat-icon> people </mat-icon>
      Пользователи
    </button>
  </div>

  <button mat-button type="button">
    <mat-icon> logout </mat-icon>
    Выход
  </button>
  
</mat-toolbar>
```

- добавьте стили для header

header.scss
```scss
mat-toolbar{
    display: flex;
    justify-content: space-between;
}
```

<img alt="image" src="https://github.com/user-attachments/assets/61b167e5-ac83-4b44-9511-b308f6607e6d" />

- если пользователь авторизован, то надо показывать кнопку выхода и кнопку списка всех пользоватлей, кнопку `Home`, а если нет, то показывать кнопку `Авторизация`

```ts
  @if(authService.currentUser() != null){

  }@else{

  }
```

<img alt="image" src="https://github.com/user-attachments/assets/699378bd-12e3-44da-96ee-2d66d16f722c" />

<img alt="image" src="https://github.com/user-attachments/assets/cbd3d80b-9d3e-4a0e-881d-41e13ddeb4f2" />



- в сервисе `authService` напишите логику метода `logout`для выхода:

```ts
  logout() {
    localStorage.removeItem('user');
    this.currentUser.set(null);
  }
```

- далее метод `logout()` будет выполняться по событию `(click)` в компоненте header:

header.html
```html
  <button mat-button type="button" (click)="authService.logout()">
    <mat-icon> logout </mat-icon>
    Выход
  </button>
```


**Задание**: после выполения метода `logout()` надо перейти на компонент авторизации, используйте `router`

- в компоненте home заведите authService:

home.ts
```ts
 public authService = inject(AuthService);
```

- в шаблоне home проверьте текущего пользователя

home.html
```html
@if(authService.currentUser() != null) {
    <h1> Добро пожаловать, {{ authService.currentUser()?.login }} </h1>
}
@else {
<h1> Добро пожаловать </h1>
}
```

- пользователь не авторизован
<img alt="image" src="https://github.com/user-attachments/assets/e7ce0237-8350-4a54-8e9c-073f8d3f807b" />

- пользователь авторизован
<img alt="image" src="https://github.com/user-attachments/assets/046bc7e2-1cf8-4f29-9904-6bb46dc0d775" />

# Commit

- git add -A
- git commit -m "Выполнен sprint5"
- git switch master
- git rebase sprint5

