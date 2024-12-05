# Валидация в формах Angular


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