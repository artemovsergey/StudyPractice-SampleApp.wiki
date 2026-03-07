В React для реализации JWT авторизации мы будем использовать:
- **Axios interceptors** для добавления токена к запросам
- **Контекст** для хранения состояния пользователя
- **LocalStorage** для персистентности данных

## 1. Расширение модели User

**src/models/user.entity.ts:**
```typescript
export default interface User {
    id: number;
    name: string;
    login: string;
    token: string; // JWT токен
}
```

## 2. Обновление AuthService с инициализацией из localStorage

**src/services/auth.service.ts:**
```typescript
import api from './axios.config';
import User from '../models/user.entity';

class AuthService {
    private currentUserValue: User | null = null;
    private listeners: Array<(user: User | null) => void> = [];

    constructor() {
        // Инициализация пользователя из localStorage при создании сервиса
        this.initializeUser();
    }

    private initializeUser() {
        const userJson = localStorage.getItem('user');
        if (userJson) {
            try {
                const user: User = JSON.parse(userJson);
                this.currentUserValue = user;
                console.log('Отправили данные пользователя из localStorage');
                this.notifyListeners();
            } catch (error) {
                console.error('Ошибка парсинга пользователя из localStorage', error);
                this.currentUserValue = null;
                localStorage.removeItem('user');
            }
        } else {
            this.currentUserValue = null;
            console.log('localStorage не содержит данных о пользователе');
        }
    }

    async login(credentials: { login: string; password: string }): Promise<User | null> {
        const response = await api.post<User>('/Users/Login', credentials);
        const user = response.data;
        if (user && user.token) {
            localStorage.setItem('user', JSON.stringify(user));
            this.currentUserValue = user;
            this.notifyListeners();
            return user;
        }
        return null;
    }

    async register(userData: any): Promise<any> {
        const response = await api.post('/Users', userData);
        return response.data;
    }

    logout(): void {
        localStorage.removeItem('user');
        this.currentUserValue = null;
        this.notifyListeners();
    }

    getCurrentUser(): User | null {
        return this.currentUserValue;
    }

    // Для подписки на изменения пользователя (для компонентов)
    subscribe(listener: (user: User | null) => void) {
        this.listeners.push(listener);
        listener(this.currentUserValue); // Немедленно вызвать с текущим значением
        return () => {
            this.listeners = this.listeners.filter(l => l !== listener);
        };
    }

    private notifyListeners() {
        this.listeners.forEach(listener => listener(this.currentUserValue));
    }
}

export const authService = new AuthService();
```

## 3. Создание JWT Interceptor для Axios

**src/interceptors/jwt.interceptor.ts:**
```typescript
import { AxiosError, InternalAxiosRequestConfig } from 'axios';
import { authService } from '../services/auth.service';

export const jwtRequestInterceptor = (config: InternalAxiosRequestConfig) => {
    console.log("jwtInterceptor ...");
    
    const currentUser = authService.getCurrentUser();
    
    if (currentUser && currentUser.token) {
        config.headers = config.headers || {};
        config.headers.Authorization = `Bearer ${currentUser.token}`;
        console.log('JWT токен добавлен к запросу');
    } else {
        console.log('Пользователь не авторизован, токен не добавлен');
    }
    
    return config;
};

export const jwtResponseInterceptor = (error: AxiosError) => {
    if (error.response?.status === 401) {
        console.log('Получена ошибка 401 Unauthorized');
        // Опционально: автоматический выход при 401 ошибке
        // authService.logout();
    }
    return Promise.reject(error);
};
```

## 4. Обновление Axios конфигурации с JWT интерцептором

**src/services/axios.config.ts:**
```typescript
import axios from 'axios';
import { environment } from '../environments/environment.development';
import { requestInterceptor as loadingRequestInterceptor, 
         responseInterceptor as loadingResponseInterceptor,
         errorInterceptor as loadingErrorInterceptor } from '../interceptors/loading.interceptor';
import { errorInterceptor as httpErrorInterceptor } from '../interceptors/error.interceptor';
import { jwtRequestInterceptor, jwtResponseInterceptor } from '../interceptors/jwt.interceptor';

const api = axios.create({
    baseURL: environment.api,
    headers: {
        'Content-Type': 'application/json'
    }
});

// Порядок важен: сначала JWT, потом Loading, потом остальные

// Request interceptors (выполняются в порядке добавления)
api.interceptors.request.use(jwtRequestInterceptor);
api.interceptors.request.use(loadingRequestInterceptor);

// Response interceptors (выполняются в обратном порядке)
api.interceptors.response.use(
    (response) => {
        // Сначала обрабатываем loading, потом возвращаем response
        const result = loadingResponseInterceptor(response);
        return result;
    },
    (error) => {
        // Обрабатываем ошибки в порядке: loading -> jwt -> http
        loadingErrorInterceptor(error);
        jwtResponseInterceptor(error);
        return httpErrorInterceptor(error);
    }
);

export default api;
```

## 5. Обновление AuthContext для работы с JWT

**src/contexts/AuthContext.tsx:**
```tsx
import React, { createContext, useState, useContext, useEffect } from 'react';
import User from '../models/user.entity';
import { authService } from '../services/auth.service';
import toast from 'react-hot-toast';

interface AuthContextType {
    currentUser: User | null;
    login: (login: string, password: string) => Promise<User | null>;
    register: (userData: any) => Promise<any>;
    logout: () => void;
    loading: boolean;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const useAuth = () => {
    const context = useContext(AuthContext);
    if (!context) {
        throw new Error('useAuth must be used within an AuthProvider');
    }
    return context;
};

export const AuthProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
    const [currentUser, setCurrentUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        // Подписываемся на изменения пользователя из authService
        const unsubscribe = authService.subscribe((user) => {
            setCurrentUser(user);
            setLoading(false);
        });

        return () => {
            unsubscribe();
        };
    }, []);

    const login = async (login: string, password: string): Promise<User | null> => {
        try {
            const user = await authService.login({ login, password });
            if (user) {
                toast.success('Успешная авторизация!');
                return user;
            }
            return null;
        } catch (error: any) {
            const message = error.response?.data?.message || 'Ошибка авторизации';
            toast.error(message);
            throw error;
        }
    };

    const register = async (userData: any) => {
        try {
            const response = await authService.register(userData);
            toast.success('Регистрация успешна! Теперь войдите в систему');
            return response;
        } catch (error: any) {
            const errors = error.response?.data?.errors;
            if (errors) {
                Object.values(errors).forEach((err: any) => {
                    toast.error(err[0]);
                });
            } else {
                toast.error(error.response?.data?.message || 'Ошибка регистрации');
            }
            throw error;
        }
    };

    const logout = () => {
        authService.logout();
        toast.success('Вы вышли из системы');
    };

    const value = {
        currentUser,
        login,
        register,
        logout,
        loading
    };

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
};
```

## 6. Обновление компонента Auth для работы с JWT

**src/pages/Auth.tsx:**
```tsx
import React, { useState } from 'react';
import { useForm, Controller } from 'react-hook-form';
import {
    Container,
    Paper,
    Typography,
    TextField,
    Button,
    IconButton,
    InputAdornment,
    Alert,
    Box
} from '@mui/material';
import { Visibility, VisibilityOff, Login as LoginIcon } from '@mui/icons-material';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate } from 'react-router-dom';
import './Auth.css';

interface AuthFormData {
    login: string;
    password: string;
}

const Auth: React.FC = () => {
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const [loginError, setLoginError] = useState<string | null>(null);
    const { login, currentUser } = useAuth();
    const navigate = useNavigate();

    // Если пользователь уже авторизован, перенаправляем на главную
    React.useEffect(() => {
        if (currentUser) {
            navigate('/');
        }
    }, [currentUser, navigate]);

    const {
        control,
        handleSubmit,
        formState: { errors, isValid }
    } = useForm<AuthFormData>({
        mode: 'onChange',
        defaultValues: {
            login: '',
            password: ''
        }
    });

    const validateLogin = (value: string) => {
        if (!value) {
            return 'Логин обязателен';
        }
        return undefined;
    };

    const validatePassword = (value: string) => {
        if (!value) {
            return 'Пароль обязателен';
        }
        if (value.length < 3) {
            return 'Пароль должен содержать минимум 3 символа';
        }
        return undefined;
    };

    const onSubmit = async (data: AuthFormData) => {
        try {
            setLoading(true);
            setLoginError(null);
            const user = await login(data.login, data.password);
            if (user) {
                navigate('/');
            }
        } catch (error: any) {
            setLoginError(error.response?.data?.message || 'Неверный логин или пароль');
        } finally {
            setLoading(false);
        }
    };

    return (
        <Container maxWidth="sm" className="auth-container">
            <Paper elevation={3} className="auth-paper">
                <Typography 
                    variant="h4" 
                    component="h1" 
                    gutterBottom 
                    align="center"
                    style={{ color: '#3F51B5', fontWeight: 500 }}
                >
                    Авторизация
                </Typography>
                
                <form onSubmit={handleSubmit(onSubmit)} className="auth-form">
                    {loginError && (
                        <Alert severity="error" onClose={() => setLoginError(null)}>
                            {loginError}
                        </Alert>
                    )}
                    
                    <Controller
                        name="login"
                        control={control}
                        rules={{ validate: validateLogin }}
                        render={({ field }) => (
                            <TextField
                                {...field}
                                fullWidth
                                label="Login"
                                variant="outlined"
                                error={!!errors.login}
                                helperText={errors.login?.message}
                                disabled={loading}
                                autoComplete="off"
                                required
                            />
                        )}
                    />
                    
                    <Controller
                        name="password"
                        control={control}
                        rules={{ validate: validatePassword }}
                        render={({ field }) => (
                            <TextField
                                {...field}
                                fullWidth
                                label="Password"
                                type={showPassword ? 'text' : 'password'}
                                variant="outlined"
                                error={!!errors.password}
                                helperText={errors.password?.message}
                                disabled={loading}
                                autoComplete="off"
                                required
                                InputProps={{
                                    endAdornment: (
                                        <InputAdornment position="end">
                                            <IconButton
                                                onClick={() => setShowPassword(!showPassword)}
                                                edge="end"
                                            >
                                                {showPassword ? <VisibilityOff /> : <Visibility />}
                                            </IconButton>
                                        </InputAdornment>
                                    )
                                }}
                            />
                        )}
                    />
                    
                    <Button
                        fullWidth
                        type="submit"
                        variant="contained"
                        color="primary"
                        size="large"
                        disabled={!isValid || loading}
                        startIcon={<LoginIcon />}
                        className="submit-button"
                    >
                        {loading ? 'Вход...' : 'Войти'}
                    </Button>

                    <Button
                        fullWidth
                        variant="text"
                        onClick={() => navigate('/sign')}
                        disabled={loading}
                    >
                        Нет аккаунта? Зарегистрироваться
                    </Button>
                </form>
            </Paper>
        </Container>
    );
};

export default Auth;
```

## 7. Обновление компонента Users для проверки авторизации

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
        } catch (err: any) {
            if (err.response?.status === 401) {
                setError('Не авторизован. Пожалуйста, войдите в систему.');
            } else {
                setError('Не удалось загрузить пользователей');
            }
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
                                <TableCell>Токен (первые символы)</TableCell>
                            </TableRow>
                        </TableHead>
                        <TableBody>
                            {users.map((user) => (
                                <TableRow key={user.id}>
                                    <TableCell>{user.id}</TableCell>
                                    <TableCell>{user.name}</TableCell>
                                    <TableCell>{user.login || '-'}</TableCell>
                                    <TableCell>
                                        {user.token ? `${user.token.substring(0, 15)}...` : '-'}
                                    </TableCell>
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

## 8. Обновление компонента Home для отображения информации о пользователе

**src/pages/Home.tsx:**
```tsx
import React from 'react';
import { Typography, Box, Paper, Chip } from '@mui/material';
import { useAuth } from '../contexts/AuthContext';
import './Home.css';

const Home: React.FC = () => {
    const { currentUser } = useAuth();

    return (
        <Box className="home-container">
            <Paper elevation={3} className="home-paper">
                {currentUser ? (
                    <>
                        <Typography variant="h3" component="h1" gutterBottom>
                            Добро пожаловать, {currentUser.login}!
                        </Typography>
                        <Box mt={2} display="flex" gap={2} justifyContent="center">
                            <Chip 
                                label={`ID: ${currentUser.id}`} 
                                color="primary" 
                                variant="outlined" 
                            />
                            <Chip 
                                label="JWT токен активен" 
                                color="success" 
                                variant="outlined" 
                            />
                        </Box>
                        <Box mt={3} p={2} bgcolor="#f5f5f5" borderRadius={1}>
                            <Typography variant="body2" color="textSecondary">
                                Токен: {currentUser.token ? `${currentUser.token.substring(0, 30)}...` : 'Нет токена'}
                            </Typography>
                        </Box>
                    </>
                ) : (
                    <Typography variant="h3" component="h1" align="center">
                        Добро пожаловать
                    </Typography>
                )}
            </Paper>
        </Box>
    );
};

export default Home;
```

**src/pages/Home.css:**
```css
.home-container {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 1rem;
    margin: 1rem;
    justify-content: center;
    align-items: center;
    min-height: 80vh;
}

.home-paper {
    padding: 3rem;
    max-width: 600px;
    width: 100%;
    text-align: center;
}
```

## 9. Обновление компонента Header для отображения статуса авторизации

**src/components/Header.tsx:**
```tsx
import React from 'react';
import { useNavigate } from 'react-router-dom';
import {
    AppBar,
    Toolbar,
    Button,
    Box,
    Chip,
    Avatar,
    Menu,
    MenuItem,
    IconButton,
    Tooltip
} from '@mui/material';
import HomeIcon from '@mui/icons-material/Home';
import PeopleIcon from '@mui/icons-material/People';
import LoginIcon from '@mui/icons-material/Login';
import LogoutIcon from '@mui/icons-material/Logout';
import AccountCircleIcon from '@mui/icons-material/AccountCircle';
import { useAuth } from '../contexts/AuthContext';
import { useGlobalLoading } from '../hooks/useLoading';
import './Header.css';

const Header: React.FC = () => {
    const navigate = useNavigate();
    const { currentUser, logout } = useAuth();
    const isLoading = useGlobalLoading();
    const [anchorEl, setAnchorEl] = React.useState<null | HTMLElement>(null);

    const handleMenu = (event: React.MouseEvent<HTMLElement>) => {
        setAnchorEl(event.currentTarget);
    };

    const handleClose = () => {
        setAnchorEl(null);
    };

    const handleLogout = () => {
        handleClose();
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
                            startIcon={<PeopleIcon />}
                            disabled={isLoading}
                        >
                            Пользователи
                        </Button>
                    )}
                </Box>

                <Box display="flex" alignItems="center" gap={2}>
                    {currentUser && (
                        <>
                            <Chip 
                                label={`${currentUser.login}`}
                                size="small"
                                variant="outlined"
                                sx={{ color: 'white', borderColor: 'white' }}
                            />
                            <Tooltip title="Профиль">
                                <IconButton
                                    size="large"
                                    aria-label="account of current user"
                                    aria-controls="menu-appbar"
                                    aria-haspopup="true"
                                    onClick={handleMenu}
                                    color="inherit"
                                >
                                    <Avatar sx={{ width: 32, height: 32, bgcolor: 'secondary.main' }}>
                                        {currentUser.login.charAt(0).toUpperCase()}
                                    </Avatar>
                                </IconButton>
                            </Tooltip>
                            <Menu
                                id="menu-appbar"
                                anchorEl={anchorEl}
                                anchorOrigin={{
                                    vertical: 'bottom',
                                    horizontal: 'right',
                                }}
                                keepMounted
                                transformOrigin={{
                                    vertical: 'top',
                                    horizontal: 'right',
                                }}
                                open={Boolean(anchorEl)}
                                onClose={handleClose}
                            >
                                <MenuItem disabled>
                                    <Typography variant="caption">
                                        ID: {currentUser.id}
                                    </Typography>
                                </MenuItem>
                                <MenuItem onClick={handleLogout}>
                                    <LogoutIcon fontSize="small" sx={{ mr: 1 }} />
                                    Выйти
                                </MenuItem>
                            </Menu>
                        </>
                    )}
                    
                    {!currentUser && (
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

## 10. Обновление Error Interceptor для обработки 401 ошибок

**src/interceptors/error.interceptor.ts:**
```typescript
import { AxiosError } from 'axios';
import toast from 'react-hot-toast';

export const errorInterceptor = (error: AxiosError) => {
    if (error.response) {
        console.log('Error in interceptor:', error.response.data);
        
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
                } else {
                    toast.error(`${error.response.statusText}: ${errorData.message}`, { duration: 3000 });
                }
                break;

            case 401:
                console.log('401 Unauthorized - проверьте JWT токен');
                toast.error('Не авторизован. Пожалуйста, войдите в систему.', { duration: 3000 });
                // Можно добавить автоматический редирект на страницу входа
                // window.location.href = '/auth';
                break;

            case 403:
                toast.error('Доступ запрещен', { duration: 3000 });
                break;

            case 404:
                toast.error('Ресурс не найден', { duration: 3000 });
                break;

            case 500:
                toast.error('Ошибка сервера', { duration: 3000 });
                break;

            default:
                toast.error('Произошла непредвиденная ошибка', { duration: 3000 });
                console.log(error);
                break;
        }
    }
    return Promise.reject(error);
};
```

## 11. Тестирование JWT авторизации

Для тестирования защищенного endpoint'а на бекенде:

**UsersController.cs (на бекенде):**
```csharp
[Authorize]
[HttpGet]
public IActionResult GetUsers()
{
    var users = _context.Users.ToList();
    return Ok(users);
}
```

## Проверка работы:

1. **При обновлении страницы** - пользователь не сбрасывается (данные из localStorage)
2. **JWT токен автоматически добавляется** к каждому запросу
3. **При 401 ошибке** - показывается уведомление
4. **При успешном запросе** - данные загружаются с токеном в заголовке

## Сравнение Angular vs React подходов для JWT

| Angular | React |
|---------|-------|
| `HttpInterceptorFn` для JWT | Axios request interceptor |
| `inject(AuthService)` | Прямой импорт `authService` |
| `authService.currentUser()` сигнал | `authService.subscribe()` + контекст |
| `localStorage.getItem('user')` | `localStorage.getItem('user')` |
| `Bearer ${authService.currentUser()?.token}` | `Bearer ${currentUser.token}` |
| `[Authorize]` атрибут на API | Та же защита на API |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint9
git switch -c sprint9

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint9: Работа с jwt на фронтенде"

# Переключение на master
git switch master

# Ребейз sprint9 в master
git rebase sprint9
```

Эта реализация полностью повторяет функциональность Angular JWT подхода с:
- Персистентностью пользователя при обновлении страницы
- Автоматическим добавлением JWT токена к запросам
- Обработкой 401 ошибок
- Интеграцией с Material UI компонентами