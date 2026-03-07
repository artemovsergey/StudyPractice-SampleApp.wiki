## Создание проекта React

```bash
# Создание нового React проекта с TypeScript
npx create-react-app sample-app-react --template typescript

# Переход в директорию проекта
cd sample-app-react

# Установка необходимых зависимостей
npm install axios react-hot-toast @mui/material @emotion/react @emotion/styled
npm install @fontsource/roboto
```

## Структура проекта

Создадим следующую структуру папок:
```
src/
  ├── environments/
  ├── models/
  ├── interfaces/
  ├── services/
  ├── components/
  ├── pages/
  ├── interceptors/
  └── App.tsx
```

## 1. Настройка окружения

**src/environments/environment.ts:**
```typescript
export const environment = {
    production: true,
    api: "https://localhost:7293/api/v1"
};
```

**src/environments/environment.development.ts:**
```typescript
export const environment = {
    production: false,
    api: "http://localhost:5071/api/v1"
};
```

## 2. Создание модели данных

**src/models/user.entity.ts:**
```typescript
export default interface User {
    id: number;
    name: string;
    login?: string;
    email?: string;
}
```

## 3. Создание интерфейсов (аналог BaseRepository)

**src/interfaces/base.repository.ts:**
```typescript
export interface BaseRepository<T> {
    get(id: number): Promise<T>;
    create(object: T): Promise<T>;
    del(id: number): Promise<boolean>;
    update(t: T): Promise<T>;
    getAll(): Promise<T[]>;
}
```

**src/interfaces/user.repository.ts:**
```typescript
import User from '../models/user.entity';
import { BaseRepository } from './base.repository';

export interface UserRepository extends BaseRepository<User> {
    // Дополнительные методы для пользователей при необходимости
}
```

## 4. Создание сервиса с Axios

**src/services/axios.config.ts:**
```typescript
import axios from 'axios';
import { environment } from '../environments/environment.development';

const api = axios.create({
    baseURL: environment.api,
    headers: {
        'Content-Type': 'application/json'
    }
});

export default api;
```

**src/services/users.service.ts:**
```typescript
import User from '../models/user.entity';
import { UserRepository } from '../interfaces/user.repository';
import api from './axios.config';

class UsersService implements UserRepository {
    async getAll(): Promise<User[]> {
        const response = await api.get<User[]>('/Users');
        return response.data;
    }

    async get(id: number): Promise<User> {
        const response = await api.get<User>(`/Users/${id}`);
        return response.data;
    }

    async create(user: User): Promise<User> {
        const response = await api.post<User>('/Users', user);
        return response.data;
    }

    async update(user: User): Promise<User> {
        const response = await api.put<User>('/Users', user);
        return response.data;
    }

    async del(id: number): Promise<boolean> {
        const response = await api.delete<boolean>(`/Users/${id}`);
        return response.data;
    }
}

// Создаем и экспортируем единственный экземпляр сервиса
export const usersService = new UsersService();
```

## 5. Интерцептор ошибок для React

**src/interceptors/error.interceptor.ts:**
```typescript
import axios, { AxiosError, InternalAxiosRequestConfig } from 'axios';
import toast from 'react-hot-toast';

// Request interceptor
export const requestInterceptor = (config: InternalAxiosRequestConfig) => {
    const token = localStorage.getItem('token');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
};

// Response interceptor (аналог errorInterceptor из Angular)
export const responseInterceptor = (error: AxiosError) => {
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
                window.location.href = '/error-server';
                break;

            default:
                toast.error('Произошла непредвиденная ошибка', { duration: 3000 });
                console.log(error);
                break;
        }
    }
    return Promise.reject(error);
};

// Применяем интерцепторы к axios
api.interceptors.request.use(requestInterceptor);
api.interceptors.response.use(
    response => response,
    responseInterceptor
);
```

## 6. Создание компонента Home с Material UI

**src/pages/Home.tsx:**
```tsx
import React, { useEffect, useState } from 'react';
import {
    Table,
    TableBody,
    TableCell,
    TableContainer,
    TableHead,
    TableRow,
    Paper,
    Typography,
    Alert,
    CircularProgress,
    Box
} from '@mui/material';
import { usersService } from '../services/users.service';
import User from '../models/user.entity';
import toast from 'react-hot-toast';
import '../styles/Home.css';

const Home: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(true);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        loadUsers();
    }, []);

    const loadUsers = async () => {
        try {
            setLoading(true);
            const data = await usersService.getAll();
            setUsers(data);
            setError(null);
        } catch (err) {
            setError('Не удалось загрузить пользователей');
            console.error(err);
        } finally {
            setLoading(false);
        }
    };

    const displayedColumns = ['id', 'name', 'login'];

    if (loading) {
        return (
            <Box display="flex" justifyContent="center" alignItems="center" minHeight="200px">
                <CircularProgress />
            </Box>
        );
    }

    return (
        <div className="home-container">
            {error && (
                <Alert severity="error" sx={{ mb: 2 }}>
                    {error}
                </Alert>
            )}
            
            {users.length === 0 ? (
                <Alert severity="warning">
                    Сервер API не активен или нет пользователей
                </Alert>
            ) : (
                <>
                    <Typography variant="h4" component="h1" gutterBottom>
                        Пользователи: {users.length}
                    </Typography>

                    <TableContainer component={Paper} elevation={3}>
                        <Table sx={{ minWidth: 650 }} aria-label="simple table">
                            <TableHead>
                                <TableRow>
                                    <TableCell>ID</TableCell>
                                    <TableCell>Имя</TableCell>
                                    <TableCell>Логин</TableCell>
                                </TableRow>
                            </TableHead>
                            <TableBody>
                                {users.map((user) => (
                                    <TableRow
                                        key={user.id}
                                        sx={{ '&:last-child td, &:last-child th': { border: 0 } }}
                                    >
                                        <TableCell component="th" scope="row">
                                            {user.id}
                                        </TableCell>
                                        <TableCell>{user.name}</TableCell>
                                        <TableCell>{user.login || '-'}</TableCell>
                                    </TableRow>
                                ))}
                            </TableBody>
                        </Table>
                    </TableContainer>
                </>
            )}
        </div>
    );
};

export default Home;
```

**src/styles/Home.css:**
```css
.home-container {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 1rem;
    margin: 1rem;
    padding: 1rem;
}
```

## 7. Создание компонента App с Material UI темой

**src/App.tsx:**
```tsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import { ThemeProvider, createTheme } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { Toaster } from 'react-hot-toast';
import Home from './pages/Home';
import NotFound from './pages/NotFound';
import ErrorServer from './pages/ErrorServer';
import '@fontsource/roboto/300.css';
import '@fontsource/roboto/400.css';
import '@fontsource/roboto/500.css';
import '@fontsource/roboto/700.css';

// Создаем тему Azure/Blue как в Angular Material
const theme = createTheme({
    palette: {
        primary: {
            main: '#0078d4', // Azure blue
        },
        secondary: {
            main: '#106ebe',
        },
    },
    typography: {
        fontFamily: 'Roboto, "Helvetica Neue", sans-serif',
    },
});

function App() {
    return (
        <ThemeProvider theme={theme}>
            <CssBaseline />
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
            <Router>
                <Routes>
                    <Route path="/" element={<Home />} />
                    <Route path="/home" element={<Home />} />
                    <Route path="/not-found" element={<NotFound />} />
                    <Route path="/error-server" element={<ErrorServer />} />
                </Routes>
            </Router>
        </ThemeProvider>
    );
}

export default App;
```

## 8. Создание страниц ошибок

**src/pages/NotFound.tsx:**
```tsx
import React from 'react';
import { Container, Typography, Paper, Button } from '@mui/material';
import { useNavigate } from 'react-router-dom';

const NotFound: React.FC = () => {
    const navigate = useNavigate();

    return (
        <Container maxWidth="md" sx={{ mt: 4 }}>
            <Paper elevation={3} sx={{ p: 4, textAlign: 'center' }}>
                <Typography variant="h1" component="h1" gutterBottom>
                    404
                </Typography>
                <Typography variant="h4" component="h2" gutterBottom>
                    Страница не найдена
                </Typography>
                <Typography variant="body1" paragraph>
                    Запрашиваемая страница не существует
                </Typography>
                <Button 
                    variant="contained" 
                    color="primary" 
                    onClick={() => navigate('/')}
                >
                    Вернуться на главную
                </Button>
            </Paper>
        </Container>
    );
};

export default NotFound;
```

**src/pages/ErrorServer.tsx:**
```tsx
import React from 'react';
import { Container, Typography, Paper, Button } from '@mui/material';
import { useLocation, useNavigate } from 'react-router-dom';

const ErrorServer: React.FC = () => {
    const location = useLocation();
    const navigate = useNavigate();
    const error = location.state?.error;

    return (
        <Container maxWidth="md" sx={{ mt: 4 }}>
            <Paper elevation={3} sx={{ p: 4 }}>
                <Typography variant="h1" component="h1" gutterBottom>
                    500
                </Typography>
                <Typography variant="h4" component="h2" gutterBottom>
                    Ошибка сервера
                </Typography>
                <Typography variant="body1" paragraph>
                    Произошла внутренняя ошибка сервера
                </Typography>
                {error && (
                    <Paper 
                        elevation={1} 
                        sx={{ 
                            p: 2, 
                            backgroundColor: '#f5f5f5',
                            overflow: 'auto',
                            maxHeight: '200px'
                        }}
                    >
                        <pre>{JSON.stringify(error, null, 2)}</pre>
                    </Paper>
                )}
                <Button 
                    variant="contained" 
                    color="primary" 
                    onClick={() => navigate('/')}
                    sx={{ mt: 2 }}
                >
                    Вернуться на главную
                </Button>
            </Paper>
        </Container>
    );
};

export default ErrorServer;
```

## 9. Главный файл index.tsx

**src/index.tsx:**
```tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';

const root = ReactDOM.createRoot(
    document.getElementById('root') as HTMLElement
);

root.render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
);
```

**src/index.css:**
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html, body {
    height: 100%;
}

body {
    font-family: 'Roboto', 'Helvetica Neue', sans-serif;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    background-color: #f5f5f5;
}

#root {
    height: 100%;
}
```

## 10. Настройка CORS в package.json (для разработки)

**package.json** (добавить в секцию scripts):
```json
{
  "scripts": {
    "start": "set HTTPS=true&&set SSL_CRT_FILE=../crt/localhost.crt&&set SSL_KEY_FILE=../crt/localhost.key&&react-scripts start",
    "start:prod": "set HTTPS=true&&set SSL_CRT_FILE=../crt/localhost.crt&&set SSL_KEY_FILE=../crt/localhost.key&&set REACT_APP_ENV=production&&react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
}
```

## 11. Файл .env для окружений

**.env.development:**
```
REACT_APP_API_URL=http://localhost:5071/api/v1
HTTPS=true
SSL_CRT_FILE=../crt/localhost.crt
SSL_KEY_FILE=../crt/localhost.key
```

**.env.production:**
```
REACT_APP_API_URL=https://localhost:7293/api/v1
HTTPS=true
SSL_CRT_FILE=../crt/localhost.crt
SSL_KEY_FILE=../crt/localhost.key
```

## 12. Обновленный сервис с использованием переменных окружения

**src/services/axios.config.ts:**
```typescript
import axios from 'axios';

const api = axios.create({
    baseURL: process.env.REACT_APP_API_URL || 'http://localhost:5071/api/v1',
    headers: {
        'Content-Type': 'application/json'
    }
});

export default api;
```

## Запуск приложения

```bash
# Разработка (http)
npm start

# Продакшн режим (https)
npm run start:prod

# Сборка
npm run build
```

## Git команды

```bash
# Проверка текущей ветки
git branch

# Создание новой ветки sprint2
git checkout -b sprint2

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint2"

# Переключение на master
git checkout master

# Ребейз sprint2 в master
git rebase sprint2
```

## Основные отличия от Angular подхода:

| Angular | React |
|---------|-------|
| `ng g c home` | Создание компонента вручную |
| `@Injectable()` с dependency injection | Простой экспорт класса/функции |
| `HttpClient` с RxJS Observable | `axios` с Promise |
| `MatTableModule` | `@mui/material` Table |
| `environment.ts` через Angular CLI | `.env` файлы с React |
| `signals()` для реактивности | `useState()` hook |
| `@if` в шаблоне | Тернарные операторы в JSX |

Этот код полностью воспроизводит функциональность Angular приложения на React с использованием современных практик и библиотек.