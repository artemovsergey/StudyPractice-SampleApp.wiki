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

- в шаблоне `app` внесите изменения. Также импортируйте компонент `header` в шаблон `app.html`.

```html
<app-header/>
<router-outlet/>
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


- подключите в компоненте ```header``` модули:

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

# Компонент Users

- добавьте новую кнопку в ```mat-toolbar``` в ```header``` для отображения пользователей, а также примените маршрутизацию к этой кнопке к компоненту ```users``` по нажатию на кнопку. Для этого импортируйте модуль ```RouterLink``` в компонент ```header```.

```html
  <button mat-button [routerLink] = "['/users']">
      <mat-icon>
          people
      </mat-icon>
      Пользователи
  </button>
```

- сделайте ссылку на корневую страницу для кнопки с домом.

**Задание**: перенесите функционал вывода списка пользователей из компонента ```home``` в компонент ```users```. В компоненете ```home``` в шаблоне оставьте только приветствие пользователя.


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



# Компонент Auth

- создайте компонент auth: `ng g c auth`
- в шаблоне компонента ```auth``` создайте форму:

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

в компоненте ```auth``` создайте свойство ```model:any = {}``` и метод:

```ts
  login(){
    console.log(this.model)
  }
```

- импортировать модуль ```FormsModule``` для работы директивы ```[(ngModel)]```.
- создайте в `app.routes.ts` новый маршрут `{ path: 'auth', component: Auth }`
- проверьте работу формы в консоли браузера

<img alt="image" src="https://github.com/user-attachments/assets/db31421a-55f8-4822-9061-4bd0009df1ec" />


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
<img width="1366" height="721" alt="image" src="https://github.com/user-attachments/assets/92ea756b-ad87-4172-9ea6-95c5a4752445" />


# Подключение компонентов Angular Material

- замените тег ```input``` для логина и пароля:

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

<img alt="image" src="https://github.com/user-attachments/assets/78750487-0110-4883-b840-334855ed1774" />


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

<img alt="image" src="https://github.com/user-attachments/assets/cd6fa4a6-11f8-473a-8bb3-e986027b0f8f" />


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

<img alt="image" src="https://github.com/user-attachments/assets/9393533b-31ed-4e95-8af3-c679001634bb" />

- проверьте `localStorage` на предмет объекта по ключу `user`

<img alt="image" src="https://github.com/user-attachments/assets/5aec9cf3-75e2-4525-a56c-9a33b4f1eb31" />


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

<img alt="image" src="https://github.com/user-attachments/assets/5e7f8379-ff07-43ad-aeed-0e7e1a4966f7" />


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

<img alt="image" src="https://github.com/user-attachments/assets/300b8c08-7580-4b78-95a5-e1afcb86f8ef" />

<img alt="image" src="https://github.com/user-attachments/assets/5127d540-8ec3-428a-b4c2-9f18a3d838e6" />


# Стилизация

- глобальные стили `styles.scss`

```scss
// Include theming for Angular Material with `mat.theme()`.
// This Sass mixin will define CSS variables that are used for styling Angular Material
// components according to the Material 3 design spec.
// Learn more about theming and how to use it for your application's
// custom components at https://material.angular.dev/guide/theming
@use '@angular/material' as mat;

:root {
  --primary: orange;
  --secondary: rgb(250, 215, 149);
  --hover: rgb(250, 215, 149,0.5);

  @include mat.snack-bar-overrides((
      button-color: #FAD795,
      container-color: var(--primary),
      supporting-text-color: white
    ));
}

html {
  @include mat.theme((color: (primary: mat.$azure-palette,
        tertiary: mat.$blue-palette,
      ),
      typography: Roboto,
      density: 0,
    ));
}

body {
  // Default the application to a light color theme. This can be changed to
  // `dark` to enable the dark color theme, or to `light dark` to defer to the
  // user's system settings.
  color-scheme: light;

  // Set a default background, font and text colors for the application using
  // Angular Material's system-level CSS variables. Learn more about these
  // variables at https://material.angular.dev/guide/system-variables
  background-color: var(--mat-sys-surface);
  color: var(--mat-sys-on-surface);
  font: var(--mat-sys-body-medium);

  // Reset the user agent margin.
  margin: 0;
  box-sizing: border-box;

}

button {
  background-color: var(--primary) !important;
  color: #313131 !important;
}

.container {
  width: 1400px;
  margin: 0 auto;
}



// html, body { height: 100%; }
// body { margin: 0; font-family: Roboto, "Helvetica Neue", sans-serif; }
```

- app.scss

```scss
:host {
    display: flex;
    flex-direction: column;
    height: 100vh;
}
```

- header.scss

```scss
:host{
    mat-toolbar{
        gap: 1rem;
        justify-content: space-between;
        background-color: var(--secondary);

        & div{
            display: flex;
            gap: 1rem;
        }

        & button:not[type="button"]{
            background-color: white !important; 
        }

        & mat-menu{
            justify-content: center;
            align-items: center;
        }
    }
}
```

- auth.scss

```scss
:host {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;

    button {
        width: 100%;
    }

    button[disabled] {
        background-color: #b7b7b7 !important;
    }
}

- sign.scss

```scss
@use '@angular/material' as mat;

:host {

    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;

    button {
        width: 100%;
    }

    button[disabled] {
        background-color: #b7b7b7 !important;
    }

    .alert {
        color: red;
        text-align: center;
        margin: 1rem;
    }
}
```

- users.scss

```
:host {
    display: block;
    padding: 1rem;
    width: 1200px;
    margin: auto auto;
}

.active {
    background-color: var(--primary);
}

tr:not(:last-child[mat-header-row]):hover {
    background-color: var(--secondary);
    cursor: pointer;
}
```

- home.scss

```scss
:host {

    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;

    a:link,
    a:visited {
        color: white;
        font-size: 1.1rem;
        padding: 1rem;
        background-color: var(--primary);
        border-radius: 8px;
        text-decoration: none;
    }

    a:hover,
    a:active {
        color: var(--primary);
        background-color: white;
        // border: 1px solid var(--primary);
        box-shadow: 0px 0px 8px orange;
        transition: all 0.3s ease-in;
    }



    h1 {
        font-size: 4rem;
        font-weight: 700;
        color: var(--primary);
        line-height: 8rem;
        text-align: center;
    }

    #auth{
        margin-left: 1rem;
        border: 1px solid var(--primary);
        background-color: white;
        color: var(--primary);

    }
}
```
