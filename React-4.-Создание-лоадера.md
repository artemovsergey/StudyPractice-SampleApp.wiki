В React для создания глобального лоадера мы будем использовать:
- **Контекст** для управления состоянием загрузки
- **Axios interceptors** для отслеживания HTTP запросов
- **Material UI CircularProgress** для спиннера

## 1. Создание сервиса Busy (аналог BusyService)

**src/contexts/LoadingContext.tsx:**
```tsx
import React, { createContext, useState, useContext, ReactNode } from 'react';

interface LoadingContextType {
    loading: boolean;
    busy: () => void;
    idle: () => void;
    busyRequestCount: number;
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
    const [busyRequestCount, setBusyRequestCount] = useState(0);
    const [loading, setLoading] = useState(false);

    const busy = () => {
        setBusyRequestCount(prev => {
            const newCount = prev + 1;
            setLoading(true);
            return newCount;
        });
    };

    const idle = () => {
        setBusyRequestCount(prev => {
            const newCount = prev - 1;
            if (newCount <= 0) {
                setLoading(false);
                return 0;
            }
            return newCount;
        });
    };

    const value = {
        loading,
        busy,
        idle,
        busyRequestCount
    };

    return (
        <LoadingContext.Provider value={value}>
            {children}
        </LoadingContext.Provider>
    );
};
```

## 2. Создание Loading Interceptor для Axios

**src/interceptors/loading.interceptor.ts:**
```typescript
import { AxiosError, InternalAxiosRequestConfig, AxiosResponse } from 'axios';
import { loadingService } from '../services/loading.service';

// Счетчик запросов для отслеживания множественных запросов
let pendingRequests = 0;

export const requestInterceptor = (config: InternalAxiosRequestConfig) => {
    pendingRequests++;
    if (pendingRequests === 1) {
        loadingService.show();
    }
    return config;
};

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

## 3. Создание сервиса для управления лоадером

**src/services/loading.service.ts:**
```typescript
type LoadingListener = (isLoading: boolean) => void;

class LoadingService {
    private listeners: LoadingListener[] = [];
    private isLoading = false;

    show() {
        this.isLoading = true;
        this.notifyListeners();
    }

    hide() {
        this.isLoading = false;
        this.notifyListeners();
    }

    getLoadingState(): boolean {
        return this.isLoading;
    }

    subscribe(listener: LoadingListener) {
        this.listeners.push(listener);
        return () => {
            this.listeners = this.listeners.filter(l => l !== listener);
        };
    }

    private notifyListeners() {
        this.listeners.forEach(listener => listener(this.isLoading));
    }
}

export const loadingService = new LoadingService();
```

## 4. Обновление Axios конфигурации с интерцепторами

**src/services/axios.config.ts:**
```typescript
import axios from 'axios';
import { environment } from '../environments/environment.development';
import { requestInterceptor, responseInterceptor, errorInterceptor } from '../interceptors/loading.interceptor';
import { errorInterceptor as httpErrorInterceptor } from '../interceptors/error.interceptor';

const api = axios.create({
    baseURL: environment.api,
    headers: {
        'Content-Type': 'application/json'
    }
});

// Request interceptors
api.interceptors.request.use(requestInterceptor);
api.interceptors.request.use((config) => {
    const token = localStorage.getItem('token');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

// Response interceptors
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
import React, { useState, useEffect } from 'react';
import { CircularProgress, Box, Fade } from '@mui/material';
import { loadingService } from '../services/loading.service';
import './LoadingSpinner.css';

const LoadingSpinner: React.FC = () => {
    const [loading, setLoading] = useState(false);

    useEffect(() => {
        // Подписываемся на изменения состояния загрузки
        const unsubscribe = loadingService.subscribe((isLoading) => {
            setLoading(isLoading);
        });

        // Отписываемся при размонтировании
        return () => {
            unsubscribe();
        };
    }, []);

    return (
        <Fade in={loading} unmountOnExit>
            <Box className="loading-overlay">
                <CircularProgress 
                    size={50} 
                    thickness={4}
                    sx={{
                        color: 'primary.main',
                    }}
                />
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
    background: rgba(255, 255, 255, 0.7);
    z-index: 9999;
    backdrop-filter: blur(2px);
}
```

## 6. Обновление App компонента

**src/App.tsx:**
```tsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { ThemeProvider, createTheme } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { Toaster } from 'react-hot-toast';
import { AuthProvider } from './contexts/AuthContext';
import { LoadingProvider } from './contexts/LoadingContext';
import Header from './components/Header';
import LoadingSpinner from './components/LoadingSpinner';
import Home from './pages/Home';
import Users from './pages/Users';
import Auth from './pages/Auth';
import Sign from './pages/Sign';
import NotFound from './pages/NotFound';
import ErrorServer from './pages/ErrorServer';
import '@fontsource/roboto/300.css';
import '@fontsource/roboto/400.css';
import '@fontsource/roboto/500.css';
import '@fontsource/roboto/700.css';
import './App.css';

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
            <LoadingProvider>
                <AuthProvider>
                    <Router>
                        <div className="app">
                            <LoadingSpinner />
                            <Header />
                            <main className="main-content">
                                <Routes>
                                    <Route path="/" element={<Home />} />
                                    <Route path="/home" element={<Navigate to="/" replace />} />
                                    <Route path="/users" element={<Users />} />
                                    <Route path="/auth" element={<Auth />} />
                                    <Route path="/sign" element={<Sign />} />
                                    <Route path="/not-found" element={<NotFound />} />
                                    <Route path="/error-server" element={<ErrorServer />} />
                                    <Route path="*" element={<Navigate to="/not-found" replace />} />
                                </Routes>
                            </main>
                        </div>
                    </Router>
                </AuthProvider>
            </LoadingProvider>
        </ThemeProvider>
    );
}

export default App;
```

## 7. Обновление сервиса Users с использованием задержки

**src/services/users.service.ts:**
```typescript
import User from '../models/user.entity';
import { UserRepository } from '../interfaces/user.repository';
import api from './axios.config';

class UsersService implements UserRepository {
    async getAll(): Promise<User[]> {
        // API запрос, задержка уже добавлена в интерцепторе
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

export const usersService = new UsersService();
```

## 8. Тестирование с компонентом Users

**src/pages/Users.tsx:**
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
    Box,
    Button,
    Chip
} from '@mui/material';
import RefreshIcon from '@mui/icons-material/Refresh';
import { usersService } from '../services/users.service';
import User from '../models/user.entity';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate } from 'react-router-dom';
import { useLoading } from '../contexts/LoadingContext';
import './Users.css';

const Users: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [error, setError] = useState<string | null>(null);
    const [refreshKey, setRefreshKey] = useState(0);
    const { currentUser } = useAuth();
    const { loading } = useLoading();
    const navigate = useNavigate();

    useEffect(() => {
        if (!currentUser) {
            navigate('/auth');
            return;
        }
        loadUsers();
    }, [currentUser, navigate, refreshKey]);

    const loadUsers = async () => {
        try {
            setError(null);
            const data = await usersService.getAll();
            setUsers(data);
        } catch (err) {
            setError('Не удалось загрузить пользователей');
            console.error(err);
        }
    };

    const handleRefresh = () => {
        setRefreshKey(prev => prev + 1);
    };

    if (!currentUser) {
        return null;
    }

    return (
        <div className="users-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={2}>
                <Typography variant="h4" component="h1">
                    Пользователи: {users.length}
                </Typography>
                <Button
                    variant="contained"
                    color="primary"
                    startIcon={<RefreshIcon />}
                    onClick={handleRefresh}
                    disabled={loading}
                >
                    Обновить
                </Button>
            </Box>

            {loading && (
                <Chip 
                    label="Загрузка данных..." 
                    color="info" 
                    size="small" 
                    sx={{ mb: 2 }}
                />
            )}
            
            {error && (
                <Alert severity="error" sx={{ mb: 2 }}>
                    {error}
                </Alert>
            )}
            
            {users.length === 0 && !loading && !error ? (
                <Alert severity="warning">
                    Сервер API не активен или нет пользователей
                </Alert>
            ) : (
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
                                <TableRow key={user.id}>
                                    <TableCell>{user.id}</TableCell>
                                    <TableCell>{user.name}</TableCell>
                                    <TableCell>{user.login || '-'}</TableCell>
                                </TableRow>
                            ))}
                        </TableBody>
                    </Table>
                </TableContainer>
            )}
        </div>
    );
};

export default Users;
```

## 9. Альтернативный вариант с использованием хука

**src/hooks/useLoading.ts:**
```tsx
import { useState, useEffect } from 'react';
import { loadingService } from '../services/loading.service';

export const useGlobalLoading = () => {
    const [isLoading, setIsLoading] = useState(loadingService.getLoadingState());

    useEffect(() => {
        const unsubscribe = loadingService.subscribe((loading) => {
            setIsLoading(loading);
        });
        return unsubscribe;
    }, []);

    return isLoading;
};
```

## 10. Обновление компонента Header для отображения статуса загрузки

**src/components/Header.tsx:**
```tsx
import React from 'react';
import { useNavigate } from 'react-router-dom';
import {
    AppBar,
    Toolbar,
    Button,
    Box,
    Badge,
    CircularProgress
} from '@mui/material';
import HomeIcon from '@mui/icons-material/Home';
import PeopleIcon from '@mui/icons-material/People';
import LoginIcon from '@mui/icons-material/Login';
import LogoutIcon from '@mui/icons-material/Logout';
import { useAuth } from '../contexts/AuthContext';
import { useGlobalLoading } from '../hooks/useLoading';
import './Header.css';

const Header: React.FC = () => {
    const navigate = useNavigate();
    const { currentUser, logout } = useAuth();
    const isLoading = useGlobalLoading();

    const handleLogout = () => {
        logout();
        navigate('/auth');
    };

    return (
        <AppBar position="static" color="primary">
            <Toolbar className="toolbar">
                <Box className="nav-buttons">
                    <Button
                        color="inherit"
                        onClick={() => navigate('/')}
                        startIcon={<HomeIcon />}
                        disabled={isLoading}
                    >
                        Home
                    </Button>

                    {currentUser && (
                        <Button
                            color="inherit"
                            onClick={() => navigate('/users')}
                            startIcon={
                                <Badge color="secondary" variant="dot" invisible={!isLoading}>
                                    <PeopleIcon />
                                </Badge>
                            }
                            disabled={isLoading}
                        >
                            Пользователи
                        </Button>
                    )}
                </Box>

                <Box display="flex" alignItems="center" gap={2}>
                    {isLoading && (
                        <CircularProgress size={24} color="inherit" />
                    )}
                    
                    {currentUser ? (
                        <Button
                            color="inherit"
                            onClick={handleLogout}
                            startIcon={<LogoutIcon />}
                            disabled={isLoading}
                        >
                            Выход
                        </Button>
                    ) : (
                        <Button
                            color="inherit"
                            onClick={() => navigate('/auth')}
                            startIcon={<LoginIcon />}
                            disabled={isLoading}
                        >
                            Авторизация
                        </Button>
                    )}
                </Box>
            </Toolbar>
        </AppBar>
    );
};

export default Header;
```

## 11. Стили для лоадера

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
        background: rgba(0, 0, 0, 0.7);
    }
}
```

## Установка дополнительных зависимостей

```bash
# Убедитесь, что все необходимые пакеты установлены
npm install @mui/material @emotion/react @emotion/styled
npm install axios react-hot-toast
```

## Проверка работы

1. Запустите приложение
2. Перейдите на страницу Users
3. Вы должны увидеть спиннер загрузки на 1 секунду (как в Angular примере)
4. Спиннер отображается поверх всего приложения с полупрозрачным фоном

## Сравнение Angular vs React подходов

| Angular | React |
|---------|-------|
| `BusyService` с сигналами | `LoadingContext` + `loadingService` |
| `loadingInterceptor` с `finalize` | Axios interceptors |
| `delay(1000)` в интерцепторе | `setTimeout` в responseInterceptor |
| `MatProgressSpinnerModule` | Material UI `CircularProgress` |
| `@if(busyService.loading())` | Условный рендеринг + `Fade` компонент |
| `inject(BusyService)` | `useLoading()` хук |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint8
git switch -c sprint8

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint8: Создание лоадера"

# Переключение на master
git switch master

# Ребейз sprint8 в master
git rebase sprint8
```

Эта реализация полностью повторяет функциональность Angular лоадера с:
- Счетчиком запросов для множественных запросов
- Задержкой в 1 секунду перед скрытием
- Глобальным оверлеем с полупрозрачным фоном
- Интеграцией с Material UI компонентами