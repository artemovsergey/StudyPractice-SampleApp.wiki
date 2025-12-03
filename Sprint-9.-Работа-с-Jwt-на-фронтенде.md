# Расширение модели user

- добавьте новое поле в модель `user.entity.ts`:

```ts
export default interface User {
    id: number;
    name: string;
    login: string;
    token: string; // новое свойство
}
```

# Реализация jwt-перехватчика

- создайте новый перехватчик jwt-interceptror.ts: `ng g interceptor ../interceptors/jwt`

- добавьте следующий код в `jwt-interceptor.ts`:

```ts
export const jwtInterceptor: HttpInterceptorFn = (req, next) => {
  
  console.log("jwtInterceptor ... ")

  const authService = inject(AuthService);
  if(authService.currentUser()){
    req = req.clone({
      setHeaders:{
        Authorization: `Bearer ${authService.currentUser()?.token}`
      }
    })
  }

  return next(req);
};
```

# Обновление AuthService

- добавьте метод, который будет проверять существование токена в `localStorage`:

```ts
  private initializeUser() {
    const userJson = localStorage.getItem('user');
    if (userJson) {
      const user: User = JSON.parse(userJson);
      this.currentUser.set(user);
      console.log('Отправили данные пользователя из localStorage');
    } else {
      this.currentUser.set(null);
      console.log('localStorage не содержит данных о пользователе');
    }
  }
```

- включите вызов метода в конструкторе сервиса

```ts
  constructor() {
    this.initializeUser();
  }
```

- подключите `jwtInterceptor` в `app.config.ts`:

```ts
provideHttpClient(withInterceptors([errorInterceptor, loadingInterceptor, jwtInterceptor]))
```

Результат: 
- при обновлении страницы не будет сбрасываться текущий пользователь
- jwt токен будет автоматически подставляться в заголовок запроса:  `Authorization`

- проверьте работу `jwt-interceptor.ts` защитив конечные точки API атрибутом `[Authorize]`

- при успешном запросе API будет предоставлять данные фронтенту:

<img alt="image" src="https://github.com/user-attachments/assets/eca32062-3433-4c1a-8be5-a8714a970eac" />

- при неуспешном запросе будет выведено сообщение, а консоли браузера вы увидите ошибку `401 Unauthorized`:

<img alt="image" src="https://github.com/user-attachments/assets/f92ada57-a05e-414d-b390-b14e90df9d26" />

# Commit

- git add -A
- git commit - m "Выполнен sprint9: Работа с jwt на фронтенде"
- git switch master
- git rebase sprint4
