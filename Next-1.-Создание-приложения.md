# Перевод Sprint 1 на Next.js

В этом спринте мы создадим базовое Next.js приложение с аналогичной функциональностью Angular проекта.

## 1. Создание проекта Next.js

```bash
# Создание нового Next.js проекта с TypeScript и App Router
npx create-next-app@latest sample-app-next --typescript --tailwind --app

# Переход в директорию проекта
cd sample-app-next

# Установка дополнительных зависимостей
npm install axios
npm install @mui/material @emotion/react @emotion/styled @mui/icons-material
npm install @fontsource/robust
```

## 2. Структура проекта

Создадим следующую структуру папок:
```
src/
  ├── app/
  │   ├── api/
  │   ├── home/
  │   │   └── page.tsx
  │   ├── layout.tsx
  │   ├── page.tsx
  │   └── globals.css
  ├── components/
  ├── models/
  ├── services/
  ├── interfaces/
  └── environments/
```

## 3. Настройка окружения

**src/environments/environment.ts:**
```typescript
export const environment = {
    api: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:5071/api/v1'
};
```

**.env.local:**
```env
NEXT_PUBLIC_API_URL=http://localhost:5071/api/v1
```

**.env.production:**
```env
NEXT_PUBLIC_API_URL=https://localhost:7293/api/v1
```

## 4. Создание модели данных

**src/models/user.entity.ts:**
```typescript
export default interface User {
    id: number;
    name: string;
    login?: string;
    email?: string;
}
```

## 5. Создание интерфейсов (аналог BaseRepository)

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

## 6. Создание сервиса с Axios

**src/services/axios.config.ts:**
```typescript
import axios from 'axios';
import { environment } from '../environments/environment';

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

## 7. Создание компонента Header

**src/components/Header.tsx:**
```tsx
'use client';

import React from 'react';
import Link from 'next/link';
import { usePathname } from 'next/navigation';
import AppBar from '@mui/material/AppBar';
import Toolbar from '@mui/material/Toolbar';
import Button from '@mui/material/Button';
import Box from '@mui/material/Box';
import HomeIcon from '@mui/icons-material/Home';
import PeopleIcon from '@mui/icons-material/People';

const Header: React.FC = () => {
    const pathname = usePathname();

    return (
        <AppBar position="static" color="primary">
            <Toolbar>
                <Box sx={{ display: 'flex', gap: 2 }}>
                    <Button
                        component={Link}
                        href="/"
                        color="inherit"
                        startIcon={<HomeIcon />}
                        variant={pathname === '/' ? 'outlined' : 'text'}
                        sx={{
                            borderColor: pathname === '/' ? 'white' : 'transparent',
                            '&:hover': {
                                borderColor: 'white',
                            }
                        }}
                    >
                        Home
                    </Button>

                    <Button
                        component={Link}
                        href="/users"
                        color="inherit"
                        startIcon={<PeopleIcon />}
                        variant={pathname === '/users' ? 'outlined' : 'text'}
                        sx={{
                            borderColor: pathname === '/users' ? 'white' : 'transparent',
                            '&:hover': {
                                borderColor: 'white',
                            }
                        }}
                    >
                        Пользователи
                    </Button>
                </Box>
            </Toolbar>
        </AppBar>
    );
};

export default Header;
```

## 8. Создание компонента Home

**src/app/home/page.tsx:**
```tsx
'use client';

import React from 'react';
import { Container, Typography, Box, Paper } from '@mui/material';
import './home.css';

const HomePage: React.FC = () => {
    return (
        <Container maxWidth="lg" className="home-container">
            <Paper elevation={3} className="home-paper">
                <Typography variant="h2" component="h1" gutterBottom align="center">
                    Добро пожаловать
                </Typography>
                <Typography variant="h5" component="p" align="center" color="textSecondary">
                    SampleApp на Next.js
                </Typography>
                <Box className="home-content">
                    <Typography variant="body1" paragraph>
                        Это демонстрационное приложение, показывающее пользователей из API.
                    </Typography>
                </Box>
            </Paper>
        </Container>
    );
};

export default HomePage;
```

**src/app/home/home.css:**
```css
.home-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: calc(100vh - 64px);
    padding: 2rem;
}

.home-paper {
    padding: 3rem;
    text-align: center;
    max-width: 800px;
    width: 100%;
}

.home-content {
    margin-top: 2rem;
}
```

## 9. Создание страницы Users

**src/app/users/page.tsx:**
```tsx
'use client';

import React, { useEffect, useState } from 'react';
import {
    Container,
    Typography,
    Paper,
    Table,
    TableBody,
    TableCell,
    TableContainer,
    TableHead,
    TableRow,
    Alert,
    CircularProgress,
    Box
} from '@mui/material';
import { usersService } from '@/services/users.service';
import User from '@/models/user.entity';
import './users.css';

const UsersPage: React.FC = () => {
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
            setError('Не удалось загрузить пользователей. Сервер API не активен.');
            console.error(err);
        } finally {
            setLoading(false);
        }
    };

    const displayedColumns = ['id', 'name', 'login'];

    if (loading) {
        return (
            <Container className="users-container">
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="60vh">
                    <CircularProgress />
                </Box>
            </Container>
        );
    }

    return (
        <Container maxWidth="lg" className="users-container">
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
                        <Table sx={{ minWidth: 650 }} aria-label="users table">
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
        </Container>
    );
};

export default UsersPage;
```

**src/app/users/users.css:**
```css
.users-container {
    flex: 1;
    padding: 2rem 1rem;
    min-height: calc(100vh - 64px);
}
```

## 10. Создание корневой страницы

**src/app/page.tsx:**
```tsx
import { redirect } from 'next/navigation';

export default function Home() {
    redirect('/home');
}
```

## 11. Создание корневого макета

**src/app/layout.tsx:**
```tsx
import type { Metadata } from 'next';
import { Roboto } from 'next/font/google';
import { AppRouterCacheProvider } from '@mui/material-nextjs/v14-appRouter';
import { ThemeProvider } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import theme from '@/theme';
import Header from '@/components/Header';
import './globals.css';

const roboto = Roboto({
    weight: ['300', '400', '500', '700'],
    subsets: ['latin'],
    display: 'swap',
    variable: '--font-roboto',
});

export const metadata: Metadata = {
    title: 'SampleApp Next.js',
    description: 'Демонстрационное приложение на Next.js',
};

export default function RootLayout({
    children,
}: {
    children: React.ReactNode;
}) {
    return (
        <html lang="ru" className={roboto.variable}>
            <body>
                <AppRouterCacheProvider>
                    <ThemeProvider theme={theme}>
                        <CssBaseline />
                        <div className="app">
                            <Header />
                            <main className="main-content">
                                {children}
                            </main>
                        </div>
                    </ThemeProvider>
                </AppRouterCacheProvider>
            </body>
        </html>
    );
}
```

## 12. Создание глобальных стилей

**src/app/globals.css:**
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html,
body {
    height: 100%;
    font-family: var(--font-roboto), sans-serif;
}

.app {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.main-content {
    flex: 1;
    display: flex;
    flex-direction: column;
}

/* Стили для скроллбара */
::-webkit-scrollbar {
    width: 8px;
    height: 8px;
}

::-webkit-scrollbar-track {
    background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
    background: #3f51b5;
    border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
    background: #303f9f;
}
```

## 13. Создание темы Material UI

**src/theme.ts:**
```typescript
'use client';

import { createTheme } from '@mui/material/styles';
import { Roboto } from 'next/font/google';

const roboto = Roboto({
    weight: ['300', '400', '500', '700'],
    subsets: ['latin'],
    display: 'swap',
});

const theme = createTheme({
    palette: {
        primary: {
            main: '#3f51b5',
        },
        secondary: {
            main: '#f50057',
        },
    },
    typography: {
        fontFamily: roboto.style.fontFamily,
    },
    components: {
        MuiButton: {
            styleOverrides: {
                root: {
                    textTransform: 'none',
                },
            },
        },
    },
});

export default theme;
```

## 14. API маршрут для прокси (опционально)

**src/app/api/users/route.ts:**
```typescript
import { NextResponse } from 'next/server';
import axios from 'axios';

export async function GET() {
    try {
        const response = await axios.get(`${process.env.API_URL}/Users`);
        return NextResponse.json(response.data);
    } catch (error) {
        return NextResponse.json(
            { error: 'Failed to fetch users' },
            { status: 500 }
        );
    }
}
```

## 15. Настройка next.config.js

**next.config.js:**
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
    reactStrictMode: true,
    swcMinify: true,
    images: {
        domains: ['localhost'],
    },
    async rewrites() {
        return [
            {
                source: '/api/:path*',
                destination: `${process.env.NEXT_PUBLIC_API_URL}/:path*`,
            },
        ];
    },
};

module.exports = nextConfig;
```

## 16. Скрипты для запуска

**package.json (фрагмент):**
```json
{
    "scripts": {
        "dev": "next dev",
        "build": "next build",
        "start": "next start",
        "lint": "next lint"
    }
}
```

## 17. Настройка CORS (если нужно)

**next.config.js (дополнение):**
```javascript
const nextConfig = {
    // ... существующие настройки
    async headers() {
        return [
            {
                source: '/api/:path*',
                headers: [
                    { key: 'Access-Control-Allow-Credentials', value: 'true' },
                    { key: 'Access-Control-Allow-Origin', value: '*' },
                    { key: 'Access-Control-Allow-Methods', value: 'GET,DELETE,PATCH,POST,PUT' },
                    { key: 'Access-Control-Allow-Headers', value: 'X-CSRF-Token, X-Requested-With, Accept, Accept-Version, Content-Length, Content-MD5, Content-Type, Date, X-Api-Version' },
                ],
            },
        ];
    },
};
```

## 18. Запуск приложения

```bash
# Режим разработки
npm run dev

# Сборка для продакшн
npm run build

# Запуск продакшн сборки
npm run start
```

Приложение будет доступно по адресу: http://localhost:3000

## 19. Git команды

```bash
# Инициализация git репозитория
git init

# Проверка текущей ветки
git branch

# Создание ветки sprint1
git checkout -b sprint1

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint1: Создание Next.js приложения"

# Переключение на master
git checkout master

# Ребейз sprint1 в master
git rebase sprint1
```

## Сравнение Angular vs Next.js подходов

| Angular | Next.js |
|---------|---------|
| `ng new` | `create-next-app` |
| Компоненты с `@Component` | React компоненты с 'use client' |
| `ng serve` | `npm run dev` |
| `environment.ts` | `.env.local` + `environment.ts` |
| `HttpClient` + RxJS | `axios` + Promise/async-await |
| Модули и DI | Простой импорт/экспорт |
| Роутинг через `app.routes.ts` | Файловая система в `app/` |

## Особенности Next.js реализации

1. **'use client' директива** - нужна для клиентских компонентов с хуками и состоянием
2. **Файловая маршрутизация** - страницы автоматически создаются из папок в `app/`
3. **SSR поддержка** - страницы по умолчанию рендерятся на сервере
4. **API Routes** - можно создавать бэкенд эндпоинты прямо в Next.js
5. **Оптимизация** - автоматический код-сплиттинг и оптимизация изображений

Эта реализация полностью воспроизводит функциональность Angular приложения на Next.js с использованием современных практик и App Router.