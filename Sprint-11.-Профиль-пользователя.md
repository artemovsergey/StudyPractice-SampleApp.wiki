
# Создание меню профиля пользователя

- добавьте в шаблон компонента `header` меню:

header.component.html
```ts
  <button mat-button [matMenuTriggerFor]="menu" style="margin-left: auto">
    {{ authService.currentUser()?.login }}
  </button>

  <mat-menu #menu="matMenu">
    <button mat-menu-item [routerLink]="['/users', authService.currentUser()?.id]">Профиль</button>
    <button mat-menu-item>Обновление</button>
    <button (click)="authService.logout()" mat-menu-item type="button">
      <mat-icon>logout</mat-icon>
      Выход
    </button>
  </mat-menu>
```

[](sprint11_1)

# Создание профиля пользователя

- создайте компонент `profile`

# Настройка маршрута

app.routes.ts
```ts
{ path: 'users/:id', component: Profile }
```

- для получения в компоненте `profile` идентификатора из маршрута можно воспользоваться `ActiveRouter`:

```ts
  constructor(private route: ActivatedRoute) {
    const id = this.route.snapshot.paramMap.get('id'); // Получаем id из URL
  }
```

[](sprint11_2)

- обновите компонента `profile` для получение с API пользователя по id

profile.ts
```ts
export class Profile implements OnInit {
  
  public profileUser = signal<User | null>(null)
  usersService = inject(UsersService)

  constructor(private route: ActivatedRoute) {
    const id = this.route.snapshot.paramMap.get('id'); // Получаем id из URL
    console.log(id);
  }

  ngOnInit(): void {
    const id = this.route.snapshot.paramMap.get('id')
    this.usersService.get(Number(id)).subscribe({
      next: (r) => {console.log(r); this.profileUser.set(r)},
      error: (e) => console.log(e)
    })
  }
}
```

- в шаблоне компонента профиля пользователя выведите пользователя

profile.html
```ts
<div class="profile">
  @if(profileUser() != null){
  <p> Profile User:  {{ profileUser()?.login }}</p>
  }@else{
  <p>Нет пользователя по идентификатору </p>
  }
</div>
```

- стили 

profile.scss
```ts
.profile{
    padding: 1rem;
}
```

- защитите маршрут

app.routes.ts
```ts
{ path: 'users/:id', component: Profile, canActivate: [authGuard] }
```
