# Создание лоадера

- установите пакет `ngx-spinner`: `npm install ngx-spinner`

- настройте стили для загрузчика в angular.json в секции styles:

`"./node_modules/ngx-spinner/animations/line-scale-party.css"`

- cоздание `BusyService`:

```ts
import { Injectable } from '@angular/core';
import { NgxSpinnerService} from 'ngx-spinner'

@Injectable({
  providedIn: 'root'
})


export class BusyService {

  busyRequestCount = 0

  constructor(private busyService: NgxSpinnerService) { }

  busy(){
    this.busyRequestCount++;
    this.busyService.show(undefined, {
      type: "line-scale-party",
      bdColor: 'rgba(255,255,255,0)',
      color:'rgb(63,81,181)'
    })
  }

  idle(){
    this.busyRequestCount--;
    if(this.busyRequestCount <= 0){
      this.busyRequestCount = 0;
      this.busyService.hide()
    }
  }
}
```


- создание loading.interceptor.ts:

```ts
import { HttpInterceptorFn } from '@angular/common/http';

import { inject } from '@angular/core';
import { delay, finalize } from 'rxjs';
import { BusyService } from '../services/busy.service';

export const loadingInterceptor: HttpInterceptorFn = (req, next) => {

  const loadingService = inject(BusyService);

  loadingService.busy();

  return next(req).pipe(delay(1000), finalize(() =>  { loadingService.idle()}));
};
```

- конфигурация `loadingInterceptor`:

app.config.ts:
```ts
    provideHttpClient(
      withInterceptors([errorInterceptor, jwtInterceptor, loadingInterceptor]),
    ),
```

- в шаблоне главного компонента надо добавить элемент лоадера. В компонент надо добавить модуль NgxSpinnerModule:

app.component.html
```html
<ngx-spinner type="line-scale-party">
    <h3> Loading ... </h3>
</ngx-spinner>

<app-header/>
<router-outlet/>
```