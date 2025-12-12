# Настройка безопасности

- создайте папку guards и `auth-guard.ts`: `ng g g ../guards/auth`
- выберите `CanActivate`

<img alt="image" src="https://github.com/user-attachments/assets/842ead92-b734-4ecc-b862-22a956b27715" />


auth.guard.ts
```ts
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);
  const snackBar: MatSnackBar = inject(MatSnackBar);

  if (authService.currentUser() == null) {
    snackBar.open('Пользователь не авторизован', '', { duration: 3000 });
    router.navigate(['/auth'], { queryParams: { returnUrl: state.url } });
    return false;
  }
  return true;
};
```

# Включение защитника на маршрут `users`:

app.routes.ts

```ts
export const routes: Routes = [
    { path: 'sign', component: Sign },
    { path: 'auth', component: Auth },
    { path: 'users', component: Users, canActivate: [authGuard] },
    { path: 'home', component: Home },
    { path: '', component: Home },
];
```
- теперь перейдите по прямой ссылкее на маршрут users:

<img alt="image" src="https://github.com/user-attachments/assets/6b16741b-30ed-43d2-89de-f261daffa4ad" />

- должен сработать защитник `authGuard`:

<img alt="image" src="https://github.com/user-attachments/assets/b40ef45e-7cc2-4fae-8da5-14b8415d7165" />


# Предупреждение об несохраненных изменениях

- создайте нового защитника

prevent-unsaved-changed.guard.ts
```ts
export const preventUnsavedChangesGuard: CanDeactivateFn<Sign> = (component: Sign) => {
  if (component.signForm.dirty) {
    return confirm('Вы хотите продолжить?');
  }
  return true;
};
```

# Включение защитника на маршрут sign:

app.routes.ts

```ts
export const routes: Routes = [
    { path: 'sign', component: Sign, canDeactivate: [preventUnsavedChangesGuard]},
    { path: 'auth', component: Auth },
    { path: 'users', component: Users, canActivate: [authGuard] },
    { path: 'home', component: Home },
    { path: '', component: Home },
];
```
- теперь при попытке уйти с формы регистрации пользователя будет выводиться предупредительное сообщение:

<img alt="image" src="https://github.com/user-attachments/assets/8527ac79-4f41-4af8-9051-40345e17110e" />

# Commit

- git add -A
- git commit - m "Выполнен sprint10: Защитники маршрутов"
- git switch master
- git rebase sprint10