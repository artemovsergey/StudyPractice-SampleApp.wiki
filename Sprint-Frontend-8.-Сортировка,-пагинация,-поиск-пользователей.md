# Сортировка

- добавьте переменную `_liveAnnouncer`  в компонент users

users.ts
```ts
 _liveAnnouncer = inject(LiveAnnouncer);
```
- добавьте переменную `matSort`

users.ts
```ts
  // Используем setter для ViewChild
  @ViewChild(MatSort) set matSort(sort: MatSort) {
    if (sort) {
      this.dataSource.sort = sort;
    }
  }
```
- создайте переменную источника данных

users.ts
```ts
dataSource = new MatTableDataSource<User>([]);
```
- измените метод `ngOnInit`:

```ts
  ngOnInit() {
    this.usersService.getAll().subscribe({
      next: (v) => {console.log(v); this.users.set(v);  this.dataSource.data = v;},
      error: (e) => console.error(e),
      complete: () => console.info('complete'),
    });
  }
```

- для работы сортировки добавьте метод

```ts
  announceSortChange(sortState: Sort) {

    if (sortState.direction) {
      this._liveAnnouncer.announce(`Sorted ${sortState.direction}ending`);
    } else {
      this._liveAnnouncer.announce('Sorting cleared');
    }
  }
```

- добавьте новые атрибуты в table: `matSort` и `(matSortChange)="announceSortChange($event)"`

- для каждого тега `th` добавьте новые атрибуты `mat-sort-header` и `sortActionDescription="Sort by id"`
- сделайте так для все столбцов в таблице users
- импортируйте модуль в `users`

```ts
imports: [CommonModule, MatTableModule, MatSortModule]
``` 

<img alt="sprint12_1" src="https://github.com/user-attachments/assets/e74dc302-5ac7-4084-8dfb-ec7c71b85ced" />


# Пагинация. Настройка постраничного просмотра на фронтенде

- в компоненте `users` добавьте новые переменные:

users.ts
```ts  
    @ViewChild(MatPaginator) set matPaginator(paginator: MatPaginator){
    if (paginator) {
      this.dataSource.paginator = paginator;
    }
  };
```

- добавьте исмпорт модуля для работы пагинатора:

```ts
imports: [CommonModule, MatTableModule, MatSortModule, MatPaginatorModule]
```

- в шаблоне добавьте тег для работы пагинатора:

```html
  <mat-paginator [pageSizeOptions]="[5, 10, 20]"
                 showFirstLastButtons aria-label="Select page of periodic elements">
  </mat-paginator>
```

- проверьте работу пагинатора

<img alt="sprint12_2" src="https://github.com/user-attachments/assets/3aac4f69-6a50-4889-9033-fbbbadbadbc2" />


# Поиск

- добавьте переменную `searchText` в компонент `users`:

```ts
searchText: string = ""
```

- в шаблоне создайте контейнер div с тегом input
- сделайте у `input` тип `search`
- импортируйте модуль `FormsModule`
- c помощью `ngModel` осуществите привязку к свойству `searchText`
- создайте в компоненте метод `search()` и привяжите его к событияю `keyUp` для тега input
- создайте в компоненте метод `clearSearch()` и привяжите его к событияю `search` для тега input
- добавьте на контейнер div класс:

```scss
.search {
  margin: 1rem;
  padding: 1rem;
}
```

- реализация метода search:

```ts
  search() {
    console.log(this.searchText)
    var result = this.users().filter(u => (u.login).includes(this.searchText))
    this.dataSource.data = result
  }
```

- реализация метода clearSearch:

```ts
  clearSearch() {
    this.dataSource.data = this.users().filter((u) => u.login.includes(''));
    this.searchText = '';
  }
```

- измените дизайн стандартного тега input на Material

```html
    <mat-form-field class="example-form-field">
      <mat-label>Поиск</mat-label>
      <input matInput
             type="text"
             name="search"
             [(ngModel)]="searchText"
             (keyup)="search()">
      @if (searchText) {
        <button matSuffix mat-icon-button aria-label="Clear" (click)="clearSearch()">
          <mat-icon>close</mat-icon>
        </button>
      }
    </mat-form-field>
```

- стили

users.scss
```scss
button{
   margin-right: 1rem;
}
```

- проверьте итоговые импорты для компонента users

```ts
imports: [MatInputModule, MatIconModule, MatFormFieldModule, FormsModule, CommonModule, MatTableModule, MatSortModule, MatPaginatorModule]
```

# Вывод количества текущих пользователей

- добавьте переменную

```ts
currentUsers = signal<User[]>([])
```

- при создании компонента обновите значение `currentUsers`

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
      complete: () => console.info('complete'),
    });
  }
```

- обновите метод поиска

```ts
  search() {
    console.log(this.searchText);
    var result = this.users().filter((u) => u.login.includes(this.searchText));
    this.currentUsers.set(result)
    this.dataSource.data = this.currentUsers();
  }
```

- в шаблоне компонента users обновите количество текущих пользователей

```ts
<h1>Пользователи: {{currentUsers().length}} из {{ users().length }}</h1>
```

<img alt="sprint12_3" src="https://github.com/user-attachments/assets/71cb924f-e92c-4a0a-a966-f534799ba1e6" />


# Commit

- git add -A
- git commit - m "Выполнен sprint12: Сортировка, пагинация и поиск"
- git switch master
- git rebase sprint12
