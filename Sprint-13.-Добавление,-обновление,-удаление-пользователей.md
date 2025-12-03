# Добавление пользователей

- добавьте в сервис UserService наблюдаемый поток `users$`

```ts
users$ = new BehaviorSubject<User[]>([])
```

- в хуке ngOnit выполните подпику на данный поток

```
this.userService.users$.subscribe()
```



- создайте новый компонент для добавления пользователя в виде модального окна `ng g c addUserDialog`

- в шаблоне компонента

```html
<h2 mat-dialog-title> Создание пользователя </h2>

<mat-dialog-content>

<div style="display: flex">
  <form #empForm="ngForm">
    
    <mat-form-field>
        <mat-label>Логин</mat-label>
        <input matInput
               required
               type="text"
               name="fio"
               #fio="ngModel"
               [(ngModel)]="currentUser.login"
               >    
    </mat-form-field>
  
  
    <!-- Уведомление пользователя -->
    <div *ngIf="fio.invalid && (fio.dirty || fio.touched)">
      <div *ngIf="fio.errors?.['required']">ФИО обязательно для заполнения.</div>
      <div *ngIf="fio.errors?.['minlength']">ФИО должно содержать минимум 3 символа.</div>
      <div *ngIf="fio.errors?.['maxlength']">ФИО должно содержать не более 100 символов.</div>
    </div>

  </form>  
</div>

</mat-dialog-content>

<mat-dialog-actions>
  <button mat-stroked-button color="primary" (click) = "cancell()" cdkFocusInitial>Cancel</button>
  <button type="submit" mat-flat-button color="primary" [disabled]="empForm.invalid"  (click) = "ok()">Ok</button>
</mat-dialog-actions>
```

- в компоненте для добавления пользователя

```ts
import { Component, inject } from '@angular/core';
import {MAT_DIALOG_DATA, MatDialogModule, MatDialogRef} from '@angular/material/dialog'
import { User } from '../../models/user';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatFormFieldModule } from '@angular/material/form-field';


@Component({
  selector: 'app-add-user-dialog',
  imports: [MatButtonModule, MatInputModule, MatFormFieldModule, MatDialogModule, CommonModule, FormsModule, MatButtonModule],
  templateUrl: './add-user-dialog.component.html',
  styleUrl: './add-user-dialog.component.scss'
})
export class AddUserDialogComponent {

  dialogRef = inject(MatDialogRef<AddUserDialogComponent>)
  data = inject<any[]>(MAT_DIALOG_DATA)

  currentUser: User = {
    id: 0,
    login: ' ',
    name: ' '
  }

  ok() {
    console.log("Передан сотрудник: ", this.currentUser)
    this.dialogRef.close(this.currentUser)
  }
  
  cancell() {
    this.dialogRef.close()
  }

}

```

- создайте кнопку для добавления пользователя в компоненте users

```
  <button matTooltip="Добавить пользователя"
          mat-flat-button
          color="primary"
          type="button">
    <mat-icon>add</mat-icon>
  </button>
```

- добавьте событие по кнопке для привязки метода `addUser`:

- логика метода 

```ts
  addUser(){
    const dialogRef = this.dialog.open(
      AddUserDialogComponent,
      {data: [], autoFocus: true, height: 'auto', width: '50%',maxWidth:'100vw'}
    );

    dialogRef.afterClosed().subscribe(result => { 
      this.users.push(result)
      this.dataSource.data = this.users;
      this.userService.users$.next(this.users)
    });
  }
```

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

- логика метода по удалению

```
  delete(user:any) {
    console.log(`delete ${user.login}`)
    this.users = this.users.filter(u => u.id != user.id)
    this.dataSource.data = this.users;
    this.userService.users$.next(this.users)
  }
```

**Задание**: переделайте методы добавления и удаления пользователй в базу данных 


