# Клиентская пагинация на основе Angular Material

- откройте компонент `users`

Сейчас используется пагинация с данными, которые полностью загружаются с API. Такой подход работат при небольшом количестве данных.

- данные загружаются с сервера в хуке `ngOnInit`:

```ts
  ngOnInit() {
    this.usersService.getAll().subscribe({
      next: (v) => {
        console.log(v);
        this.users.set(v);
        this.currentUsers.set(v);
        this.dataSource.data = v;
      },
      error: (e) => console.error(e),
    });
```

- дальше в шаблоне компоннета подключается селектор `mat-paginator`

```html
<mat-paginator
  aria-label="Select page of periodic elements"
  showFirstLastButtons
  [pageSizeOptions]="[5, 10, 25, 50]">
</mat-paginator>
```



## Применение метода на фронтенде

- в сервисе `users.service` создайте метод 

```ts
  getAllbyParams(pageSize: number, pageNumber: number): Observable<any> {
    
    const params = new HttpParams()
      .set('PageSize', pageSize.toString())
      .set('PageNumber', pageNumber.toString());

    return this.http.get<any>(`${environment.api}/Users/option`,{params});
  }
```

- в компоненте `users` создайте отдельный метод получения данных `loadData()`. Этот метод будет обращаться к конечной точке API, которая ответственна за серверную пагинацию данных.

```ts
  loadData() {
    this.usersService.getAllbyParams(this.pageSize(), this.pageNumber()).subscribe({
      next: (apiResult) => {
        console.log(apiResult);
        this.users.set(apiResult.data);
        this.currentUsers.set(apiResult.data);
        this.dataSource.data = apiResult.data;
        this.totalItems.set(apiResult.count);
      },
      error: (e) => console.error(e),
    });
  }
```
- в хуке `ngOnInit` вызовите этот метод:

```ts
  ngOnInit() {
    this.loadData();
  }
```

- в компоненте `users` создайте переменные:

```ts
  pageSize = signal<number>(5);
  pageNumber = signal<number>(1);
  totalItems = signal<number>(0);
```

- закомментируйте сеттер `matPaginaror`, это отключит клиентскую пагинацию

```ts
  @ViewChild(MatPaginator) set matPaginator(paginator: MatPaginator) {
    if (paginator) {
      this.dataSource.paginator = paginator;
    }
  }
```

- создайте обработчик события `onPageChange`. В API пагинация начинается от 1, а в Angular Material от 0.

```ts
  onPageChange(event: PageEvent) {
    this.pageNumber.set(event.pageIndex + 1);
    this.pageSize.set(event.pageSize);
    this.loadData();
  }
```

- в шаблоне компонента `users` обновите параметры селектора `mat-paginator`:

```html
<mat-paginator
  [length]="totalItems()"
  [pageIndex]="pageNumber() - 1"
  [pageSize]="pageSize()"
  (page)="onPageChange($event)"
  aria-label="Select page of periodic elements"
  showFirstLastButtons
  [pageSizeOptions]="[5, 10, 25, 50]">
</mat-paginator>
```

<img alt="spritn15_2" src="https://github.com/user-attachments/assets/6d4ee44c-968d-451d-9520-25b70a3552e1" />

- в компоненте `users` обновите методе `addUser()` и `deleteUser()`, чтобы в них использовался метод `loadData()`
- при добавлении или удалении пользователя покажите сообщение с помощью `message.service`

# Задание

- посмотрите документацию по уведомлениям https://material.angular.dev/components/snack-bar/styling
- измените цвет уведомления на #3F51B5

