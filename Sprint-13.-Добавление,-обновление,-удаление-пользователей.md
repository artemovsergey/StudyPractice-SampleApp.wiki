# Добавление

- создайте новый компонент `addUserDialog` для добавления пользователя в виде модального окна `ng g c addUserDialog`

- в шаблоне компонента `addUserDialog`

add-user-dialog.html
```html
<h2 mat-dialog-title>Создание пользователя</h2>

<mat-dialog-content>
  <div style="display: flex">
    <form #empForm="ngForm">
      <mat-form-field>
        <mat-label>Логин</mat-label>
        <input
          matInput
          required
          type="text"
          name="fio"
          #fio="ngModel"
          [(ngModel)]="currentUser.login"
          autocomplete="off"
        />
      </mat-form-field>

      <mat-form-field>
        <mat-label>Пароль</mat-label>
        <input
          matInput
          required
          type="password"
          name="password"
          #fio="ngModel"
          [(ngModel)]="currentUser.password"
          autocomplete="off"
        />
      </mat-form-field>
    </form>
  </div>
</mat-dialog-content>

<mat-dialog-actions>
  <button matButton="outlined" color="primary" (click)="cancell()" cdkFocusInitial>Cancel</button>
  <button type="submit" mat-flat-button color="primary" [disabled]="empForm.invalid" (click)="ok()">
    Ok
  </button>
</mat-dialog-actions>
```

- в компоненте для добавления пользователя

add-user-dialog.ts
```ts
@Component({
  selector: 'app-add-user-dialog',
  imports: [
    MatButtonModule,
    MatInputModule,
    MatFormFieldModule,
    MatDialogModule,
    CommonModule,
    FormsModule,
    MatButtonModule,
  ],
  templateUrl: './add-user-dialog.html',
  styleUrl: './add-user-dialog.scss',
})
export class AddUserDialog {
  dialogRef = inject(MatDialogRef<AddUserDialog>);
  data = inject<any[]>(MAT_DIALOG_DATA);

  currentUser: User = {
    id: 0,
    login:'',
    password:'',
    name:'',
    token:'',
  };

  ok() {
    console.log('Передан: ', this.currentUser);
    this.dialogRef.close(this.currentUser);
  }

  cancell() {
    this.dialogRef.close();
  }
}
```

- создайте кнопку для добавления пользователя в компоненте `users`

```
<button matButton="elevated">Создать</button>
```

- добавьте событие `(click)` по кнопке для привязки метода `addUser`:

- логика метода 

```ts
  addUser() {
    const dialogRef = this.dialog.open(AddUserDialog, {
      data: [],
      autoFocus: true,
      height: 'auto',
      width: '50%',
      maxWidth: '100vw',
    });

    dialogRef.afterClosed().subscribe((result) => {
      if (result as User) {
        console.log(result);

        this.usersService.create(result).subscribe({
          next: (v) => console.log(v),
          error: (e) => console.log(e),
        });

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
    });
  }
```

<img alt="image" src="https://github.com/user-attachments/assets/95863f36-ff3b-4cee-afc9-9887c579fafa" />

# Удаление 

- в таблице пользователей добавьте новую секцию

```html
    <ng-container matColumnDef="delete">
      <th mat-header-cell *matHeaderCellDef>  </th>
      <td mat-cell
          *matCellDef="let element"
          (click)="delete(element)"
          matTooltip="Удалить пользователя"
          width="100px"
          >
          <mat-icon>delete</mat-icon>
      </td>
    </ng-container>
```

- добавьте новый столбец в таблицу

```ts
displayedColumns: string[] = ['id', 'login','delete'];
```

- логика метода по удалению

```
  delete(user: any) {
    console.log(`delete ${user.login}`);
    
    this.usersService.del(user.id).subscribe({
      next: (v) => console.log(v),
      error: (e) => console.log(e),
    });

    this.usersService.getAll().subscribe({
      next: (v) => { this.users.set(v), this.currentUsers.set(v), this.dataSource.data = v},
      error: (e) => console.log(e),
    });
  }
```

- но при удалении пользателя вы можете столкнуться с ошибкой CORS снова

> Access to XMLHttpRequest at 'http://localhost:5083/api/Users/5' from origin 'http://localhost:4200' has been blocked by CORS policy: Method DELETE is not allowed by Access-Control-Allow-Methods in preflight response.

- добавьте разрешения в CORS

Program.cs
```csharp
app.UseCors(o => o.AllowAnyOrigin().AllowAnyHeader().AllowAnyMethod());
```

<img alt="image" src="https://github.com/user-attachments/assets/2e5affdf-fc35-4848-b82e-a4dca55805d8" />


# Обновление

## Обновление в репозитории UserRepository

```Csharp
    public User EditUser(User editedUser, int id)
    {
        if (_db.Users.Find(id) == null)
            throw new Exception($"Нет пользователя с id={id}");

        _db.Users.Update(editedUser);
        _db.SaveChanges();
        return editedUser;
    }
```

## Обновление в контроллере UsersController

```csharp
[SwaggerOperation(
        Summary = "Обновление пользователя",
        Description = "Возвращает отредактированного пользователя",
        OperationId = "UpdateUser"
    )]
    [SwaggerResponse(200, "Пользователь обновлен успешно", typeof(EditUserDto))]
    [SwaggerResponse(500, "Пользователь не найден")]
    [HttpPut]
    public ActionResult<User> UpdateUser(EditUserDto editUserDto)
    {
        var currentUser = _repo.FindUserById(editUserDto.Id);

        currentUser.Name = editUserDto.Name;
        currentUser.Login = editUserDto.Login;

        return Ok(_repo.EditUser(currentUser, currentUser.Id));
    }
```

## Обновление на фронтенде

- создайте компонент `edit-user.ts`: `ng g c editUser`
- создайте маршрут `edit/:id` и примените к нему защитник `authGuard`
- добавьте в компоненте `header` переход на компонент обновления `edit-user`

```ts
<button mat-menu-item [routerLink]="['/edit', authService.currentUser()?.id]">Обновление</button>
```

- в шаблоне `edit-user`

edit-user.html
```html
<div class="editUser">
  <h1 style="font-size: 2rem; color: #3f51b5; font-weight: 500">Обновление</h1>
  <form (ngSubmit)="edit()">
    <p>
      <mat-form-field>
        <mat-label>Имя</mat-label>
        <input
          matInput
          name="name"
          type="text"
          form
          [(ngModel)]="editUser().name"
          autocomplete="off"
        />
      </mat-form-field>
    </p>
    <p>
      <mat-form-field>
        <mat-label>Логин</mat-label>
        <input
          matInput
          name="login"
          type="text"
          form
          [(ngModel)]="editUser().login"
          autocomplete="off"
        />
      </mat-form-field>
    </p>
    
    <button
      [disabled]="!editUser().login || !editUser().name"
      mat-flat-button
      color="primary"
      type="submit"
    >
      <mat-icon> update </mat-icon>
      Сохранить
    </button>
  </form>
</div>

```

<img alt="image" src="https://github.com/user-attachments/assets/add3c7b1-7d33-4d4c-a30c-b2e581a0aa4e" />

- компонент `edit-user`

```ts
@Component({
  selector: 'app-edit-user',
  imports: [MatButtonModule, CommonModule, FormsModule, MatFormFieldModule, MatInputModule, MatIconModule],
  templateUrl: './edit-user.html',
  styleUrl: './edit-user.scss',
})
export class EditUser implements OnInit {
  public editUser = signal<User>({
    id: 0,
    name: '',
    login: '',
    password: '',
    token: ''
  });
  public usersService = inject(UsersService)
  public messageService = inject(MessageService)

  constructor(private route: ActivatedRoute) {
    const id = this.route.snapshot.paramMap.get('id'); // Получаем id из URL
    console.log(id);
  }

  ngOnInit(): void {
    const id = this.route.snapshot.paramMap.get('id');
    this.usersService.get(Number(id)).subscribe({
      next: (r) => {
        console.log(r);
        this.editUser.set(r);
      },
      error: (e) => console.log(e),
    });
  }

  edit() {
    this.usersService.update(this.editUser()).subscribe({
      next: (r) => this.messageService.message("Пользователь обновлен"),
      error: (e) => console.log(e)
    })
  }
}
```

- стили

```edit-user.scss
:host{
    flex: 1;
    display: flex;
}

.editUser{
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

# Задание

При обновлении на экране показываетя сообщение об успешном обновлении данных пользователя (логин и имя)

```ts
this.messageService.message("Пользователь обновлен")
```

- посмотрите как выводилось сообщение в компоненте `sign`
- создайте отдельный сервис `message.service.ts`, который будет отвечать за формирование сообщений

<img alt="image" src="https://github.com/user-attachments/assets/6650bcd0-3a2c-4278-960f-19218974c92c" />

# Задание

- при удалении пользователя спросите подтверждение


# Commit

- git add -A
- git commit - m "Выполнен sprint13: Добавление, удаление и обновление"
- git switch master
- git rebase sprint13