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







# Пагинация

# Настройка постраничного просмотра


- в компоненте users добавьте новые переменные:

```ts
  dataSource = new MatTableDataSource<User>();
  
  @ViewChild(MatPaginator) paginator!: MatPaginator;
```

- импорт модулей для работы пагинатора:

```ts
import { MatPaginator, MatPaginatorModule } from '@angular/material/paginator';
```

- добавьте хук жизненного цикла ngAfterViewInit:

```ts
  ngAfterViewInit() {
    this.dataSource.paginator = this.paginator;
  }
```

- в шаблоне добавьте тег для работы пагинатора:

```html
  <mat-paginator [pageSizeOptions]="[5, 10, 20]"
                 showFirstLastButtons aria-label="Select page of periodic elements">
  </mat-paginator>
```

- измените источник для таблицы пользователей в шаблоне на `dataSource`

- проверьте работу пагинатора

# Поиск

# Поиск

- добавьте переменную в компоннет users:

```ts
searchText: string = ""
```

- в шаблоне создайте контейнер div с тегом input
- сделайте у input тип search
- c помощью ngModel осуществите привязку к свойству searchText
- создайте в компоненте метод `search()` и привяжите его к событияю keyUp для тега input
- создайте в компоненте метод `clearSearch()` и привяжите его к событияю search для тега input
- добавьте на контейнер div класс scss с названием `search` (margin - 1rem, padding - 1rem)


- реализация метода search:

```ts
  search() {
    console.log(this.searchText)
    var result = this.users.filter(u => (u.login).includes(this.searchText))
    this.dataSource.data = result
  }
```

- реализация метода clearSearch:

```ts
  clearSearch() {
    this.dataSource.data = this.users.filter(u => (u.login).includes(""))
  }
```

- переделайте метод ngOnInit для начальной реализации поиска:

```ts
  ngOnInit() {
    this.userService.getAll().subscribe({
      next: (r => {this.dataSource.data = r; this.users = r}),
      error: (e => console.log(e)),
      complete: (() => console.log("Операция завершена"))
    })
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

- проверьте итоговые импорты для компонента users

```ts
  imports: [MatIconModule, MatButtonModule, MatInputModule, FormsModule, MatTableModule, MatPaginatorModule]
```

