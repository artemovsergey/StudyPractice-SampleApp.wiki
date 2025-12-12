- cоздайте сервис `BusyService`: `ng g s ../services/busy --type=service`

```ts
import { Injectable, signal } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class BusyService {
  busyRequestCount = 0;

  private _loading = signal<boolean>(false);

  get loading() {
    return this._loading;
  }

  busy() {
    this.busyRequestCount++;
    this._loading.set(true);
  }

  idle() {
    this.busyRequestCount--;
    if (this.busyRequestCount <= 0) {
      this.busyRequestCount = 0;
      this._loading.set(false);
    }
  }
}
```


- создайте `loading-interceptor.ts`: `ng g interceptor ../interceptors/loading`

```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { delay, finalize } from 'rxjs';
import { BusyService } from '../services/busy.service';

export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const loadingService = inject(BusyService);

  loadingService.busy();

  return next(req).pipe(
    delay(1000), 
    finalize(() => loadingService.idle())
  );
};

```

- внесите interceptor в app.config.ts:
```ts
provideHttpClient(withInterceptors([errorInterceptor, loadingInterceptor]))
```

- создайте компонент `loading-spinner`: `ng g c loading-spinner`
- в компоненте внедрите сервис `public busyService = inject(BusyService);`
- импортируйте `MatProgressSpinnerModule`
- в шаблоне loading-spinner:

loading-spinner.html
```html
<div [class.overlay]="busyService.loading()">
  @if(busyService.loading()){ 
    <mat-spinner diameter="50"></mat-spinner>
  }
</div>
```

- настройте стили для loading-spinner

loading-spinner.scss
```scss
.overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  background: rgba(255, 255, 255, 0.6);
  z-index: 100;
}
```

- в шаблоне главного компонента надо добавить компонент `loading-spinner`:

app.component.html
```html
<app-loading-spinner/>
<app-header/>
<router-outlet/>
```

- проверьте работу индикатора загрузки, перейдите на компонент `users`, который выполнит запрос к API:

<img alt="image" src="https://github.com/user-attachments/assets/98841a41-2b6f-40dd-8f09-07dbaf0865ec" />

# Commit

- git add -A
- git commit - m "Выполнен sprint8: Создание лоадера"
- git switch master
- git rebase sprint8