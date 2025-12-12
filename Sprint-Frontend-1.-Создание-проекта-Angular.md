- проверьте фиксацию изменений в master
- создайте ветку `sprint2`

# Подготовка бекенда
## Cors. Подключение и конфигурация

По умолчанию политика браузера такова, что он не разрешает совершать запросы к ресурсу, который находится в другом домене, если принимающая сторона явно не разрешает это. То есть наше приложение Angular не сможет получить ответ от API, пока API не разрешит это.  Эта политика назыаветяс CORS (Cross-Origin Resource Sharing).

Теперь вернитесь в проект API и разрешите обращение к нему от всех источников и заголовков.

Program.cs
```Csharp
builder.Services.AddCors();
...
app.UseCors(o => o.AllowAnyOrigin().AllowAnyHeader());
```

# Создание проекта Angular

- создайте новый проект Angular с помощью команды `ng new SampleApp.Angular --skip-tests --standalone`
- при создании проекта надо выбрать конфигурации: SCSS, No, y, None

# Обзор архитектуры приложения Angular

- создайте новый терминал и назовите его `angular`
- перейдите в проект SampleApp.Angular и проверьте работоспособность сервера командой `ng serve -o`. Приложение откроется по `http://localhost:4200`

**Замечание**: при первом запуске не отправлять данные по статистике: No

<img  alt="image" src="https://github.com/user-attachments/assets/e6ce286d-f6a7-49f4-8509-92f0fed068e8" />

# Создание окружения

- создайте новый терминал и назовите его `ng`
- выполните команду `ng cache clean`
- выполните команду `ng update`
- выполните команду для создания окружения: `ng g environments`

- добавьте базовый адрес бекенда в `environment.development.ts`:

```ts
export const environment = {
    api: "http://localhost:[port]/api"
};
```

# Создание модели данных

- в папке `src` создайте папку `models`, в которой создайте файл `user.entity.ts`

- базовая модель и модель пользователя
```ts
export default interface User {
    id: number
    name: string;
}
```

# Интерфейсы

- в папке `src` создайте папку `interfaces`, в которой создайте файл `base.repository.ts`

- создайте общий асинхронный интерфейс CRUD

```ts
import { Observable } from "rxjs";

export interface BaseRepository<T> {

    get(id: number): Observable<T>;

    create(object: T): Observable<T>;
    
    del(id: number): Observable<boolean>;
    
    update(t: T): Observable<T>;

    getAll(): Observable<T[]>

}
```

- создайте интерфейс для пользователей `user.repository.ts`

```ts
export interface UserRepository extends BaseRepository<User>{

}
```


# Сервисы

- в папке `src` создайте папку `services` и выполните команду `ng g s ../services/users --type service`

В результате сгенерируется файл сервиса.

```ts
@Injectable({
  providedIn: 'root'
})
export class UsersService {
}
```

теперь надо реализовать в сервисе наши интерфейсы. Таким образом, сервис будет выглядеть так:


```ts
@Injectable({
  providedIn: 'root'
})
export class UsersService implements UserRepository {

  http = inject(HttpClient)

  getAll(): Observable<User[]> {
      return this.http.get<User[]>(`${environment.api}/Users`)
  }

  get(id: number): Observable<User> {
    return this.http.get<User>(`${environment.api}/Users/${id}`)
  }

  create(u: User): Observable<User> {
    return this.http.post<User>(`${environment.api}/Users`, u, this.generateHeaders())
  }

  del(id: number): Observable<boolean> {
    return this.http.delete<boolean>(`${environment.api}/Users/${id}`)
  }

  update(u: User): Observable<User> {
    return this.http.put<User>(`${environment.api}/Users`, u, this.generateHeaders())
  }

  private generateHeaders = () => {
    return {
      headers: new HttpHeaders({'Content-Type': 'application/json'})
    }
  }

}
```

# Создание компонента Home

- создайте новый компонент `home` командой `ng g c home`. 
- в компоненте `app` импортируйте компонент `home`

```ts
@Component({
  selector: 'app-root',
  imports: [Home],
  templateUrl: './app.html',
  styleUrl: './app.scss'
})
export class App {
  protected readonly title = signal('SampleApp.Angular');
}

```

**Важно**: при создании компонента через `ng g c` в зависимости от версии инструмента командной строки компоненты могут не содержать параметр автономности ```standalone: true,```. Убедитесь, что все компоненты содержат такой параметр.

В шаблоне компонента (app.html) `app` подключите новый компонент `home`. Полностью удалите все, что там было.

**Примечание**. Удобно осуществлять навигацию по файлам в Visual Code не мышкой в обозревателе, а через `Ctrl + P` и поиском нужного файла.

app.html
```html
<app-home/>
```


# Настройка HttpClient

Найдите в проекте файл конфигурации главного компонента `app.config.ts` и замените в нем код. Здесь определяется провайдер для работы с http.

app.config.ts
```ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideZonelessChangeDetection(),
    provideRouter(routes),
    provideHttpClient(withInterceptorsFromDi())
  ]
};
```

# Observable

Сделайте запрос к коллекции пользователей из API в компоненте `home`;

home.ts
```ts
@Component({
  selector: 'app-home',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './home.html',
  styleUrl: './home.scss'
})


export class Home implements OnInit {

  users = signal<User[]>([])
  usersService = inject(UsersService)

  ngOnInit() {
    this.usersService.getAll().subscribe({
      next: (v) => this.users.set(v),
      error: (e) => console.error(e),
      complete: () => console.info('complete') 
  })
  }
}
```

# Управляющие конструкции в шаблоне компонента

- в шаблоне компонента `home` поместите следующий код:

```
@for (u of users(); track $index) {
    <ul>
        <li> {{u.name}}</li>
    </ul>
}
```

Но данные не будут выведены на экран. Посмотрите в консоль браузера.




**Примечание**: установите расширение для браузера Chrome - Angular Dev, в консоли браузера появится новый функционал

<img  alt="image" src="https://github.com/user-attachments/assets/4d4a0e96-1abc-4729-9c07-f7bf19c958bd" />


# Установка пакета Angular Material

- Выполните установку пакета командой `ng add @angular/material`.
- При установке вас попросят выбрать тему. 
- Выберите тему: Azure/Blue


# Вывод пользователей в виде таблицы 

В шаблоне компонента `home` применяются элементы из библиотеки пользовательского интерфейса `Angular Material`. Для отображения таблицы нужно импортировать модуль`MatTableModule`,

home.ts
```ts
imports: [CommonModule, MatTableModule]
```

а также объявить новое свойство `displayedColumns` в компоненте `home`, которое нужно для отображение таблицы.

```ts
displayedColumns: string[] = ['id', 'name'];
```

home.html
```html
@if(users().length === 0) {
  <p>Сервер API не активен</p>
} @else {
<h1>Пользователи: {{ users().length }}</h1>

<table mat-table [dataSource]="users()" class="mat-elevation-z8">
  <ng-container matColumnDef="id">
    <th mat-header-cell *matHeaderCellDef>Id</th>
    <td mat-cell *matCellDef="let element">{{ element.id }}</td>
  </ng-container>

  <ng-container matColumnDef="login">
    <th mat-header-cell *matHeaderCellDef>Login</th>
    <td mat-cell *matCellDef="let element">{{ element.login }}</td>
  </ng-container>

  <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
  <tr mat-row *matRowDef="let row; columns: displayedColumns"></tr>
</table>
}
```

<img alt="image" src="https://github.com/user-attachments/assets/0e4886dc-a58d-4677-afdf-1883152eb045" />

# Стилизация styles.scss

```scss
@use '@angular/material' as mat;

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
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
  color-scheme: light;
  background-color: var(--mat-sys-surface);
  color: var(--mat-sys-on-surface);
  font: var(--mat-sys-body-medium);
}

body {
  font-family: Roboto, "Helvetica Neue", sans-serif;
}
```

# Стилизация home.scss

```scss
:host{
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 1rem;
    margin: 1rem;
}
```

# Настройка https сертификата для localhost (опционально)

## Создание центра сертификации

- создайте файл `openssl.conf`

```
[req]
distinguished_name = req_distinguished_name
prompt = no
default_bits = 2048
default_md = sha256
[req_distinguished_name]
CN = localhost
emailAddress = test@git.scc
```

- выполните команду только в `Git Bash` в директории, где находится файл `openssl.conf`:

```
openssl req -x509 -newkey rsa:4096 -days 365 -nodes -keyout root_ca.key -out root_ca.crt -config openssl.conf
```
На выходе генерируются два файла: `root_ca.key` и `root_ca.crt`


## Генерация приватного ключа

```
openssl genrsa -out localhost.key 2048
```
На выходе генерируются `localhost.key`

## Создание запроc на подписывание ключа к центру сертификации

```
openssl req -new -key localhost.key -out localhost.csr -config openssl.conf
```
На выходе генерируются `localhost.csr`

## Подпись запроса нашим центром сертификации 

- создайте файл `localhost.ext`

```
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
subjectAltName=@alt_names
[alt_names]
DNS.1=localhost
DNS.2=backend
IP.1=127.0.0.1
IP.2= {id}
```
**Замечание**: вместо {ip} подставьте ip вашего компьютера


- выполните команду (это одна команда)

openssl x509 -req \
-CA root_ca.crt \
-CAkey root_ca.key \
-in localhost.csr \
-out localhost.crt \
-days 365 \
-CAcreateserial \
-extfile localhost.ext

На выходе генерируются `localhost.crt`

# Установить центр сертификации в Chrome

- Настройки -> Конфиденциальность и безопасность -> Безопасность -> Настроить сертификаты

- найдите доверенные центры сертификации и импортируйте файл `localhost.crt`

![](http://192.168.4.90/asv/StudPractice-SampleAppSpa/raw/master/images/crt.png)


# Настройка ssl для localhost в приложении Angular:

- в файле `angular.json` вставьте в `options` в секцию `serve` c указанием пути папке crt, где находятся ssl сертификат и ключ.

angular.json
```json
"serve": {
          "builder": "@angular/build:dev-server",
          "options": {
            "sslCert": "../crt/localhost.crt",
            "sslKey": "../crt/localhost.key",
            "ssl": true
          },
...
}
```

- запустите приложение `npm run start` или `ng serve`. Приложение должно работать на https

**Примечание**:
В этой статье описывается подробно процесс создания самоподписанного сертфиката для localhost.
https://dzen.ru/a/ZQ4nAsQZ6GkuFw7_

**Примечание**: Также есть путь более быстрого создания сертификата для localhost с приминением mkcert

- создание СА: `mkcert -install`
- Генерация сертификата для localhost: `mkcert localhost 127.0.0.1 ::1`


**Задание**: настройте работу API по протоколу https. Добавьте адрес в Properties/launchSettings.json

```
  "applicationUrl": "http://localhost:5137;https://localhost:5138"
```

- Отредактируйте настройки https профиля запуска, измените среду на `Production`:

```
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "http://localhost:5071",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "https": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "https://localhost:7293;http://localhost:5071",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Production"
      }
    }
  }
}

```

- Запуск API на https. 

`dotnet watch run --launch-profile "https"`

- Теперь надо настроить переменные окружения Angular:

environment.ts
```ts
export const environment = {
    production: true,
    api: "https://localhost:7293/api/v1"
};
```

environment.development.ts
```ts
export const environment = {
    production: false,
    api: "http://localhost:5071/api/v1"
};
```

При этом проверьте, что в angular.json есть настройки:

```
       "development": {
              "optimization": false,
              "extractLicenses": false,
              "sourceMap": true,
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.development.ts"
                }
              ]
            }
```

- запустите Angular приложение в режиме production `ng serve --configuration=production`. Теперь и бекенд и фронтенд работают на https. Проверьте работу в браузере. Убедитесь, что фронтенд получает данные с https сервера API.


# Commit 

- git add -A
- git commit -m "Выполнен sprint2"
- git switch master
- git rebase sprint2