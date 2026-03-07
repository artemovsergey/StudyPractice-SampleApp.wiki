## 1. Система всплывающих сообщений (Toast)

В React наиболее популярные аналоги `MatSnackBar`:

### Вариант 1: React Hot Toast (рекомендуется)
```bash
npm install react-hot-toast
```

### Вариант 2: React Toastify
```bash
npm install react-toastify
```

## Реализация с React Hot Toast

### 1. Настройка Toast в приложении

**App.tsx или main.tsx:**
```tsx
import { Toaster } from 'react-hot-toast';

function App() {
  return (
    <>
      <Toaster 
        position="bottom-center"
        toastOptions={{
          duration: 3000,
          style: {
            background: '#363636',
            color: '#fff',
          },
        }}
      />
      {/* Остальные компоненты */}
    </>
  );
}
```

### 2. Использование в компоненте Sign

**SignComponent.tsx:**
```tsx
import toast from 'react-hot-toast';

const SignComponent = () => {
  
  const openToast = (message: string) => {
    toast.success(message);
  }

  const handleRegister = async () => {
    try {
      // Логика регистрации
      await registerUser(userData);
      openToast("Пользователь успешно зарегистрирован!");
    } catch (error) {
      // Ошибка будет обработана в интерцепторе
    }
  }

  return (
    // JSX компонента
  );
};
```

## 3. Интерцептор ошибок на React

В React для перехвата ошибок используется axios interceptor (аналог HttpInterceptor в Angular):

### Установка необходимых пакетов
```bash
npm install axios react-router-dom react-hot-toast
```

### Создание интерцептора

**services/axios.interceptor.ts:**
```tsx
import axios, { AxiosError, InternalAxiosRequestConfig } from 'axios';
import toast from 'react-hot-toast';

// Создаем экземпляр axios с базовой конфигурацией
const api = axios.create({
  baseURL: process.env.REACT_APP_API_URL || 'http://localhost:5000/api',
});

// Request interceptor
api.interceptors.request.use(
  (config: InternalAxiosRequestConfig) => {
    const token = localStorage.getItem('token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// Response interceptor (аналог errorInterceptor из Angular)
api.interceptors.response.use(
  (response) => response,
  (error: AxiosError) => {
    if (error.response) {
      console.log('Error:', error.response.data);
      
      switch (error.response.status) {
        case 400:
          const errorData = error.response.data as any;
          if (errorData.errors) {
            const modalStateErrors: string[] = [];
            Object.keys(errorData.errors).forEach(key => {
              if (errorData.errors[key]) {
                modalStateErrors.push(...errorData.errors[key]);
              }
            });
            toast.error(modalStateErrors.join(', '), { duration: 3000 });
            return Promise.reject(modalStateErrors);
          } else {
            toast.error(`${error.response.statusText}: ${errorData.message}`, { duration: 3000 });
          }
          break;

        case 401:
          toast.error('Не авторизован', { duration: 3000 });
          localStorage.removeItem('token');
          window.location.href = '/login';
          break;

        case 404:
          toast.error('Ресурс не найден', { duration: 3000 });
          window.location.href = '/not-found';
          break;

        case 500:
          toast.error('Ошибка сервера', { duration: 3000 });
          const navigationState = { state: { error: error.response.data } };
          window.location.href = '/error-server';
          break;

        default:
          toast.error('Произошла непредвиденная ошибка', { duration: 3000 });
          console.log(error);
          break;
      }
    }
    return Promise.reject(error);
  }
);

export default api;
```

### 4. Использование в компонентах

**services/auth.service.ts:**
```tsx
import api from './axios.interceptor';

export const authService = {
  async register(userData: any) {
    try {
      const response = await api.post('/auth/register', userData);
      return response.data;
    } catch (error) {
      throw error;
    }
  },

  async login(credentials: any) {
    try {
      const response = await api.post('/auth/login', credentials);
      return response.data;
    } catch (error) {
      throw error;
    }
  }
};
```

**components/SignUp.tsx:**
```tsx
import React, { useState } from 'react';
import { authService } from '../services/auth.service';
import toast from 'react-hot-toast';

const SignUp = () => {
  const [formData, setFormData] = useState({
    email: '',
    password: '',
    confirmPassword: ''
  });

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    try {
      await authService.register(formData);
      toast.success("Пользователь успешно зарегистрирован!");
      // Дополнительная логика после успешной регистрации
    } catch (error) {
      // Ошибка уже обработана в интерцепторе
      // Дополнительная обработка если нужно
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        placeholder="Email"
        value={formData.email}
        onChange={(e) => setFormData({...formData, email: e.target.value})}
      />
      <input
        type="password"
        placeholder="Пароль"
        value={formData.password}
        onChange={(e) => setFormData({...formData, password: e.target.value})}
      />
      <input
        type="password"
        placeholder="Подтвердите пароль"
        value={formData.confirmPassword}
        onChange={(e) => setFormData({...formData, confirmPassword: e.target.value})}
      />
      <button type="submit">Зарегистрироваться</button>
    </form>
  );
};

export default SignUp;
```

## 5. Создание страниц ошибок

**pages/NotFound.tsx:**
```tsx
const NotFound = () => {
  return (
    <div>
      <h1>404 - Страница не найдена</h1>
      <p>Запрашиваемая страница не существует</p>
    </div>
  );
};
```

**pages/ErrorServer.tsx:**
```tsx
import { useLocation } from 'react-router-dom';

const ErrorServer = () => {
  const location = useLocation();
  const error = location.state?.error;

  return (
    <div>
      <h1>500 - Ошибка сервера</h1>
      <pre>{JSON.stringify(error, null, 2)}</pre>
    </div>
  );
};
```

## 6. Настройка роутинга

**App.tsx:**
```tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { Toaster } from 'react-hot-toast';
import SignUp from './components/SignUp';
import NotFound from './pages/NotFound';
import ErrorServer from './pages/ErrorServer';

function App() {
  return (
    <BrowserRouter>
      <Toaster 
        position="bottom-center"
        toastOptions={{
          duration: 3000,
          style: {
            background: '#363636',
            color: '#fff',
          },
        }}
      />
      <Routes>
        <Route path="/signup" element={<SignUp />} />
        <Route path="/not-found" element={<NotFound />} />
        <Route path="/error-server" element={<ErrorServer />} />
        {/* Другие маршруты */}
      </Routes>
    </BrowserRouter>
  );
}
```

## Сравнение Angular vs React подходов

| Angular | React |
|---------|-------|
| `MatSnackBar` из @angular/material | `react-hot-toast` или `react-toastify` |
| HttpInterceptorFn | axios interceptors |
| Router для навигации | react-router-dom useNavigate или window.location |
| inject() для DI | прямые импорты и хуки |
| RxJS pipe(), catchError() | Promise.catch() или try/catch |

Основное отличие в том, что React использует более декларативный подход с хуками и контекстом, в то время как Angular полагается на внедрение зависимостей и RxJS.