# Настройка безопасности

- создайте папку guards и auth.guard.ts:


auth.guard.ts
```ts
import { ActivatedRouteSnapshot, CanActivate, Router, RouterStateSnapshot } from '@angular/router';
import { AuthService } from '../services/auth.service';
import { ToastrService } from 'ngx-toastr';
import { map, Observable } from 'rxjs';
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})

export class authGuard implements CanActivate{
  
  // guard автоматически подписывается на Observable
  constructor(private authService: AuthService, 
              private toast: ToastrService,
              private router: Router){ 
  }

  canActivate(next: ActivatedRouteSnapshot, state: RouterStateSnapshot): Observable<boolean> {

    const storedUser = JSON.parse(localStorage.getItem("user")!);
    if (storedUser) {
      this.authService.currentUser$.next(storedUser)
    }
    else{
      this.authService.currentUser$.next(null!)
    }

    return this.authService.currentUser$.pipe(
      map(user => {
        
        if (!user) {
          this.toast.error("Пользователь не авторизован");
          this.router.navigate(["/sign"], { queryParams: { returnUrl: state.url } });
          return false;
        }
        
        return true;
      })

    );
  }
}
```

# Предупреждение об несохраненных изменениях

prevent-unsaved-changed.guard.ts
```ts
import { CanDeactivateFn } from '@angular/router';
import { HomeComponent } from '../app/home/home.component';

export const preventUnsavedChangesGuard: CanDeactivateFn<HomeComponent> = (component:HomeComponent) => {

//   if(component.editForm.dirty){
//     return confirm("Вы хотите продолжить?")
//   }

    return true;
};
```

# Включение защитников на маршруты компонентов

app.routes.ts

```ts
export const routes: Routes = [

    {
        path:'',
        runGuardsAndResolvers: "always",
        canActivate:[authGuard],
        children:[
            { path: 'profile', component: HomeComponent},
            { path: 'user/edit', component: HomeComponent, canDeactivate:[preventUnsavedChangesGuard]},
            { path: 'users', component: UsersComponent },
    
        ]
    },

    { path: 'header', component: HeaderComponent },
    { path: 'users/:id', component: ProfileComponent },
    { path: 'home', component: HomeComponent },
    { path: 'auth', component: AuthComponent },
    { path: 'sign', component: SignComponent },
    { path: '', component: HomeComponent },
];
```