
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

- для получения в компоненте профиля идентификатора из маршрута можно воспользоваться `ActiveRouter`:

```ts
  constructor(private route: ActivatedRoute) {
    const id = this.route.snapshot.paramMap.get('id'); // Получаем id из URL
  }
```

[](sprint11_2)


