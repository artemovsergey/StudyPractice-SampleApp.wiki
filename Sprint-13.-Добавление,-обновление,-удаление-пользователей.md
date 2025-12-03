# Добавление пользователей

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
  <button matTooltip="Добавить пользователя"
          mat-flat-button
          color="primary"
          type="button">
    <mat-icon>add</mat-icon>
  </button>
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

# Удаление пользователей 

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



