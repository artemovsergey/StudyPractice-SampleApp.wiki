В этом спринте мы создадим глобальный индикатор загрузки для отслеживания HTTP запросов.

## 1. Создание сервиса для управления состоянием загрузки

**src/services/loading.service.ts:**
```typescript
type LoadingListener = (isLoading: boolean) => void;

class LoadingService {
    private listeners: LoadingListener[] = [];
    private isLoading = false;
    private requestCount = 0;

    show() {
        this.requestCount++;
        if (!this.isLoading) {
            this.isLoading = true;
            this.notifyListeners();
        }
    }

    hide() {
        this.requestCount--;
        if (this.requestCount <= 0) {
            this.requestCount = 0;
            this.isLoading = false;
            this.notifyListeners();
        }
    }

    getLoadingState(): boolean {
        return this.isLoading;
    }

    subscribe(listener: LoadingListener) {
        this.listeners.push(listener);
        // Немедленно уведомляем о текущем состоянии
        listener(this.isLoading);
        return () => {
            this.listeners = this.listeners.filter(l => l !== listener);
        };
    }

    private notifyListeners() {
        this.listeners.forEach(listener => listener(this.isLoading));
    }

    reset() {
        this.requestCount = 0;
        this.isLoading = false;
        this.notifyListeners();
    }
}

// Создаем синглтон для использования во всем приложении
export const loadingService = new LoadingService();
```

## 2. Создание контекста загрузки для React

**src/contexts/LoadingContext.tsx:**
```tsx
'use client';

import React, { createContext, useContext, useEffect, useState, ReactNode } from 'react';
import { loadingService } from '@/services/loading.service';

interface LoadingContextType {
    isLoading: boolean;
}

const LoadingContext = createContext<LoadingContextType | undefined>(undefined);

export const useLoading = () => {
    const context = useContext(LoadingContext);
    if (!context) {
        throw new Error('useLoading must be used within a LoadingProvider');
    }
    return context;
};

interface LoadingProviderProps {
    children: ReactNode;
}

export const LoadingProvider: React.FC<LoadingProviderProps> = ({ children }) => {
    const [isLoading, setIsLoading] = useState(false);

    useEffect(() => {
        // Подписываемся на изменения состояния загрузки
        const unsubscribe = loadingService.subscribe((loading) => {
            setIsLoading(loading);
        });

        return () => {
            unsubscribe();
        };
    }, []);

    return (
        <LoadingContext.Provider value={{ isLoading }}>
            {children}
        </LoadingContext.Provider>
    );
};
```

## 3. Создание интерцепторов для Axios

**src/interceptors/loading.interceptor.ts:**
```typescript
import { AxiosError, InternalAxiosRequestConfig, AxiosResponse } from 'axios';
import { loadingService } from '@/services/loading.service';

// Счетчик запросов для отслеживания множественных запросов
let pendingRequests = 0;

// Интерцептор для запросов (аналог HttpInterceptorFn)
export const requestInterceptor = (config: InternalAxiosRequestConfig) => {
    pendingRequests++;
    if (pendingRequests === 1) {
        loadingService.show();
    }
    return config;
};

// Интерцептор для ответов
export const responseInterceptor = (response: AxiosResponse) => {
    pendingRequests--;
    if (pendingRequests === 0) {
        // Добавляем задержку в 1 секунду как в Angular примере
        setTimeout(() => {
            loadingService.hide();
        }, 1000);
    }
    return response;
};

// Интерцептор для ошибок
export const errorInterceptor = (error: AxiosError) => {
    pendingRequests--;
    if (pendingRequests === 0) {
        setTimeout(() => {
            loadingService.hide();
        }, 1000);
    }
    return Promise.reject(error);
};
```

## 4. Обновление Axios конфигурации с интерцепторами

**src/services/axios.config.ts:**
```typescript
import axios from 'axios';
import { environment } from '@/environments/environment';
import { requestInterceptor, responseInterceptor, errorInterceptor } from '@/interceptors/loading.interceptor';
import { errorInterceptor as httpErrorInterceptor } from '@/interceptors/error.interceptor';

const api = axios.create({
    baseURL: environment.api,
    headers: {
        'Content-Type': 'application/json'
    },
    timeout: 10000, // 10 секунд таймаут
});

// Request interceptors (выполняются в порядке добавления)
api.interceptors.request.use(requestInterceptor);
api.interceptors.request.use((config) => {
    // Добавляем токен авторизации если есть
    if (typeof window !== 'undefined') {
        const token = localStorage.getItem('token');
        if (token) {
            config.headers.Authorization = `Bearer ${token}`;
        }
    }
    return config;
});

// Response interceptors (выполняются в обратном порядке)
api.interceptors.response.use(
    (response) => responseInterceptor(response),
    (error) => {
        // Сначала обрабатываем ошибку лоадера, затем пробрасываем дальше
        errorInterceptor(error);
        return httpErrorInterceptor(error);
    }
);

export default api;
```

## 5. Создание компонента LoadingSpinner

**src/components/LoadingSpinner.tsx:**
```tsx
'use client';

import React from 'react';
import { CircularProgress, Box, Fade } from '@mui/material';
import { useLoading } from '@/contexts/LoadingContext';
import './LoadingSpinner.css';

const LoadingSpinner: React.FC = () => {
    const { isLoading } = useLoading();

    return (
        <Fade in={isLoading} unmountOnExit>
            <Box className="loading-overlay">
                <Box className="loading-container">
                    <CircularProgress 
                        size={60} 
                        thickness={4}
                        className="loading-spinner"
                    />
                    <Box className="loading-text">
                        Загрузка...
                    </Box>
                </Box>
            </Box>
        </Fade>
    );
};

export default LoadingSpinner;
```

**src/components/LoadingSpinner.css:**
```css
.loading-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    background: rgba(255, 255, 255, 0.8);
    z-index: 9999;
    backdrop-filter: blur(3px);
    animation: fadeIn 0.3s ease-in-out;
}

.loading-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    padding: 2rem;
    background: white;
    border-radius: 12px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

.loading-spinner {
    color: #3f51b5 !important;
}

.loading-text {
    color: #3f51b5;
    font-size: 1.1rem;
    font-weight: 500;
}

@keyframes fadeIn {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}

/* Для поддержки темной темы */
@media (prefers-color-scheme: dark) {
    .loading-overlay {
        background: rgba(0, 0, 0, 0.8);
    }
    
    .loading-container {
        background: #1e1e1e;
        box-shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
    }
    
    .loading-text {
        color: #90caf9;
    }
}

/* Адаптивность */
@media (max-width: 600px) {
    .loading-container {
        padding: 1.5rem;
    }
    
    .loading-spinner {
        width: 40px !important;
        height: 40px !important;
    }
}
```

## 6. Создание компонента для демонстрации загрузки

**src/components/LoadingDemo.tsx:**
```tsx
'use client';

import React, { useState } from 'react';
import {
    Button,
    Paper,
    Typography,
    Box,
    Alert,
    CircularProgress,
    Stack
} from '@mui/material';
import { usersService } from '@/services/users.service';
import { useLoading } from '@/contexts/LoadingContext';
import './LoadingDemo.css';

const LoadingDemo: React.FC = () => {
    const [loading, setLoading] = useState(false);
    const [result, setResult] = useState<string | null>(null);
    const { isLoading: globalLoading } = useLoading();

    const simulateRequest = async () => {
        setLoading(true);
        setResult(null);
        
        try {
            // Имитация загрузки данных
            await usersService.getAll();
            setResult('Данные успешно загружены!');
        } catch (error) {
            setResult('Ошибка при загрузке данных');
        } finally {
            setLoading(false);
        }
    };

    const simulateMultipleRequests = async () => {
        setLoading(true);
        setResult(null);
        
        try {
            // Выполняем несколько запросов одновременно
            await Promise.all([
                usersService.getAll(),
                usersService.get(1),
                usersService.getAll()
            ]);
            setResult('Все запросы выполнены успешно!');
        } catch (error) {
            setResult('Ошибка при выполнении запросов');
        } finally {
            setLoading(false);
        }
    };

    return (
        <Paper elevation={3} className="loading-demo">
            <Typography variant="h5" component="h2" gutterBottom>
                Демонстрация глобального лоадера
            </Typography>
            
            <Typography variant="body2" color="textSecondary" paragraph>
                Глобальный лоадер: {globalLoading ? 'Активен' : 'Не активен'}
            </Typography>

            <Stack direction="row" spacing={2} className="demo-actions">
                <Button
                    variant="contained"
                    color="primary"
                    onClick={simulateRequest}
                    disabled={loading}
                    startIcon={loading ? <CircularProgress size={20} /> : null}
                >
                    {loading ? 'Загрузка...' : 'Загрузить данные'}
                </Button>

                <Button
                    variant="contained"
                    color="secondary"
                    onClick={simulateMultipleRequests}
                    disabled={loading}
                >
                    Множественные запросы
                </Button>
            </Stack>

            {result && (
                <Alert 
                    severity={result.includes('Ошибка') ? 'error' : 'success'}
                    className="result-alert"
                >
                    {result}
                </Alert>
            )}

            <Box className="info-box">
                <Typography variant="subtitle2" gutterBottom>
                    Как это работает:
                </Typography>
                <ul className="info-list">
                    <li>При каждом HTTP запросе счетчик увеличивается</li>
                    <li>При первом запросе появляется лоадер</li>
                    <li>После завершения всех запросов лоадер скрывается с задержкой 1 сек</li>
                    <li>Лоадер отображается поверх всего приложения</li>
                </ul>
            </Box>
        </Paper>
    );
};

export default LoadingDemo;
```

**src/components/LoadingDemo.css:**
```css
.loading-demo {
    padding: 2rem;
    max-width: 600px;
    margin: 2rem auto;
}

.demo-actions {
    margin: 2rem 0 !important;
    flex-wrap: wrap;
    gap: 1rem !important;
}

.result-alert {
    margin: 1rem 0;
}

.info-box {
    margin-top: 2rem;
    padding: 1rem;
    background-color: #f5f5f5;
    border-radius: 8px;
}

.info-list {
    margin: 0.5rem 0 0 1.5rem;
    padding: 0;
}

.info-list li {
    margin: 0.25rem 0;
    font-size: 0.9rem;
    color: #666;
}

@media (prefers-color-scheme: dark) {
    .info-box {
        background-color: #2d2d2d;
    }
    
    .info-list li {
        color: #999;
    }
}
```

## 7. Обновление сервиса Users с поддержкой задержки

**src/services/users.service.ts:**
```typescript
import User from '../models/user.entity';
import api from './axios.config';

class UsersService {
    async getAll(): Promise<User[]> {
        // API запрос, задержка уже добавлена в интерцепторе
        const response = await api.get<User[]>('/Users');
        return response.data;
    }

    async get(id: number): Promise<User> {
        const response = await api.get<User>(`/Users/${id}`);
        return response.data;
    }

    async create(user: Partial<User>): Promise<User> {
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

export const usersService = new UsersService();
```

## 8. Создание страницы для демонстрации лоадера

**src/app/loading-demo/page.tsx:**
```tsx
'use client';

import React from 'react';
import { Container, Typography, Box } from '@mui/material';
import LoadingDemo from '@/components/LoadingDemo';
import './loading-demo.css';

const LoadingDemoPage: React.FC = () => {
    return (
        <Container maxWidth="lg" className="loading-demo-page">
            <Box className="page-header">
                <Typography variant="h3" component="h1" gutterBottom>
                    Демонстрация лоадера
                </Typography>
                <Typography variant="subtitle1" color="textSecondary">
                    Глобальный индикатор загрузки для HTTP запросов
                </Typography>
            </Box>

            <LoadingDemo />

            <Box className="info-section">
                <Typography variant="h6" gutterBottom>
                    Где используется:
                </Typography>
                <ul>
                    <li>Страница пользователей - при загрузке списка</li>
                    <li>Профиль пользователя - при загрузке данных</li>
                    <li>Редактирование - при сохранении</li>
                    <li>Все HTTP запросы автоматически отслеживаются</li>
                </ul>
            </Box>
        </Container>
    );
};

export default LoadingDemoPage;
```

**src/app/loading-demo/loading-demo.css:**
```css
.loading-demo-page {
    flex: 1;
    padding: 2rem 1rem;
}

.page-header {
    text-align: center;
    margin-bottom: 3rem;
    padding: 2rem 0;
    background: linear-gradient(135deg, rgba(63, 81, 181, 0.1) 0%, rgba(245, 0, 87, 0.1) 100%);
    border-radius: 16px;
}

.info-section {
    margin-top: 3rem;
    padding: 2rem;
    background-color: #f5f5f5;
    border-radius: 8px;
}

.info-section ul {
    margin: 1rem 0 0 2rem;
}

.info-section li {
    margin: 0.5rem 0;
    color: #666;
}

@media (max-width: 600px) {
    .page-header {
        padding: 1rem;
    }
    
    .page-header h1 {
        font-size: 2rem;
    }
    
    .info-section {
        padding: 1rem;
    }
}
```

## 9. Обновление корневого макета

**src/app/layout.tsx:**
```tsx
import type { Metadata } from 'next';
import { Roboto } from 'next/font/google';
import { AppRouterCacheProvider } from '@mui/material-nextjs/v14-appRouter';
import { ThemeProvider } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { Toaster } from 'react-hot-toast';
import theme from '@/theme';
import Header from '@/components/Header';
import LoadingSpinner from '@/components/LoadingSpinner';
import { AuthProvider } from '@/contexts/AuthContext';
import { LoadingProvider } from '@/contexts/LoadingContext';
import './globals.css';

const roboto = Roboto({
    weight: ['300', '400', '500', '700'],
    subsets: ['latin', 'cyrillic'],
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
                        <LoadingProvider>
                            <AuthProvider>
                                <div className="app">
                                    <LoadingSpinner />
                                    <Header />
                                    <main className="main-content">
                                        {children}
                                    </main>
                                </div>
                            </AuthProvider>
                        </LoadingProvider>
                    </ThemeProvider>
                </AppRouterCacheProvider>
            </body>
        </html>
    );
}
```

## 10. Обновление страницы Users с отображением состояния загрузки

**src/app/users/page.tsx:**
```tsx
'use client';

import React, { useEffect, useState } from 'react';
import { useRouter } from 'next/navigation';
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
    Box,
    Button,
    Chip
} from '@mui/material';
import { Refresh as RefreshIcon } from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { useAuth } from '@/contexts/AuthContext';
import { useLoading } from '@/contexts/LoadingContext';
import User from '@/models/user.entity';
import './users.css';

const UsersPage: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [localLoading, setLocalLoading] = useState<boolean>(false);
    const [error, setError] = useState<string | null>(null);
    const { currentUser } = useAuth();
    const { isLoading: globalLoading } = useLoading();
    const router = useRouter();

    useEffect(() => {
        if (!currentUser) {
            router.push('/auth');
            return;
        }
        loadUsers();
    }, [currentUser, router]);

    const loadUsers = async () => {
        try {
            setLocalLoading(true);
            setError(null);
            const data = await usersService.getAll();
            setUsers(data);
        } catch (err) {
            setError('Не удалось загрузить пользователей');
            console.error(err);
        } finally {
            setLocalLoading(false);
        }
    };

    if (!currentUser) {
        return null;
    }

    return (
        <Container maxWidth="lg" className="users-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
                <Typography variant="h4" component="h1">
                    Пользователи: {users.length}
                </Typography>
                <Box display="flex" gap={2} alignItems="center">
                    {globalLoading && (
                        <Chip 
                            label="Загрузка..." 
                            color="primary" 
                            size="small"
                            icon={<CircularProgress size={16} color="inherit" />}
                        />
                    )}
                    <Button
                        variant="contained"
                        color="primary"
                        startIcon={<RefreshIcon />}
                        onClick={loadUsers}
                        disabled={localLoading || globalLoading}
                    >
                        Обновить
                    </Button>
                </Box>
            </Box>

            {error && (
                <Alert severity="error" sx={{ mb: 2 }}>
                    {error}
                </Alert>
            )}
            
            {users.length === 0 && !localLoading ? (
                <Alert severity="warning">
                    Сервер API не активен или нет пользователей
                </Alert>
            ) : (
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
            )}
        </Container>
    );
};

export default UsersPage;
```

## 11. Добавление маршрута для демонстрации

**src/app/page.tsx:**
```tsx
'use client';

import { useEffect } from 'react';
import { useRouter } from 'next/navigation';

export default function Home() {
    const router = useRouter();

    useEffect(() => {
        router.push('/home');
    }, [router]);

    return null;
}
```

## 12. Обновление страницы Home с ссылкой на демо

**src/app/home/page.tsx:**
```tsx
'use client';

import React from 'react';
import { Container, Typography, Box, Paper, Button } from '@mui/material';
import Link from 'next/link';
import { useAuth } from '@/contexts/AuthContext';
import './home.css';

const HomePage: React.FC = () => {
    const { currentUser } = useAuth();

    return (
        <Container maxWidth="lg" className="home-container">
            <Paper elevation={3} className="home-paper">
                {currentUser ? (
                    <>
                        <Typography variant="h2" component="h1" gutterBottom align="center">
                            Добро пожаловать, {currentUser.login}!
                        </Typography>
                        <Typography variant="h5" component="p" align="center" color="textSecondary">
                            Рады видеть вас снова
                        </Typography>
                        <Box mt={4}>
                            <Button
                                component={Link}
                                href="/loading-demo"
                                variant="outlined"
                                color="primary"
                            >
                                Посмотреть демо лоадера
                            </Button>
                        </Box>
                    </>
                ) : (
                    <>
                        <Typography variant="h2" component="h1" gutterBottom align="center">
                            Добро пожаловать
                        </Typography>
                        <Typography variant="h5" component="p" align="center" color="textSecondary">
                            Войдите или зарегистрируйтесь чтобы продолжить
                        </Typography>
                    </>
                )}
            </Paper>
        </Container>
    );
};

export default HomePage;
```

## 13. Тестирование функциональности

1. **Глобальный лоадер**:
   - Перейдите на страницу пользователей
   - Должен появиться глобальный лоадер на 1 секунду
   - Лоадер отображается поверх всего приложения

2. **Множественные запросы**:
   - На странице демо нажмите "Множественные запросы"
   - Лоадер будет активен до завершения всех запросов

3. **Индикатор в компоненте**:
   - На странице пользователей отображается чип "Загрузка..."
   - Кнопка "Обновить" блокируется во время загрузки

## Сравнение Angular vs Next.js подходов

| Angular | Next.js |
|---------|---------|
| `BusyService` с сигналами | `LoadingService` с подписками |
| `loadingInterceptor` с `finalize` | Axios interceptors |
| `delay(1000)` в интерцепторе | `setTimeout` в responseInterceptor |
| `MatProgressSpinnerModule` | Material UI `CircularProgress` |
| `@if(busyService.loading())` | Условный рендеринг |
| `inject(BusyService)` | `useLoading()` хук |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint4
git checkout -b sprint4

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint4: Создание лоадера"

# Переключение на master
git checkout master

# Ребейз sprint4 в master
git rebase sprint4
```

Эта реализация полностью воспроизводит функциональность Angular лоадера на Next.js с:
- Счетчиком запросов для множественных запросов
- Задержкой в 1 секунду перед скрытием
- Глобальным оверлеем с полупрозрачным фоном
- Интеграцией с Material UI компонентами
- Поддержкой темной темы