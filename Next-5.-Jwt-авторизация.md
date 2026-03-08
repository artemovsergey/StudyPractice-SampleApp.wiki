В этом спринте мы реализуем JWT авторизацию с сохранением токена в localStorage и автоматическим добавлением в заголовки запросов.

## 1. Расширение модели User

**src/models/user.entity.ts:**
```typescript
export default interface User {
    id: number;
    name: string;
    login: string;
    token: string; // JWT токен
    password?: string; // Опционально, не храним в localStorage
}
```

## 2. Обновление сервиса Auth с поддержкой JWT

**src/services/auth.service.ts:**
```typescript
import api from './axios.config';
import User from '../models/user.entity';

class AuthService {
    private currentUserValue: User | null = null;
    private listeners: Array<(user: User | null) => void> = [];

    constructor() {
        // Инициализация пользователя из localStorage при создании сервиса
        if (typeof window !== 'undefined') {
            this.initializeUser();
        }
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

    getToken(): string | null {
        return this.currentUserValue?.token || null;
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

// Экспортируем синглтон
export const authService = new AuthService();
```

## 3. Создание JWT интерцептора для Axios

**src/interceptors/jwt.interceptor.ts:**
```typescript
import { AxiosError, InternalAxiosRequestConfig } from 'axios';
import { authService } from '@/services/auth.service';

export const jwtRequestInterceptor = (config: InternalAxiosRequestConfig) => {
    // Не добавляем токен для запросов авторизации и регистрации
    const isAuthRequest = config.url?.includes('/Users/Login') || 
                          config.url?.includes('/Users/Register');
    
    if (!isAuthRequest) {
        console.log("jwtInterceptor ... Проверка токена");
        
        const token = authService.getToken();
        
        if (token) {
            config.headers = config.headers || {};
            config.headers.Authorization = `Bearer ${token}`;
            console.log('JWT токен добавлен к запросу');
        } else {
            console.log('Пользователь не авторизован, токен не добавлен');
        }
    }

    return config;
};

export const jwtResponseInterceptor = (error: AxiosError) => {
    if (error.response?.status === 401) {
        console.log('Получена ошибка 401 Unauthorized');
        // При 401 ошибке можно автоматически выйти из системы
        // Но не делаем это автоматически, чтобы не сбрасывать сессию при временных проблемах
    }
    return Promise.reject(error);
};
```

## 4. Обновление конфигурации Axios с JWT интерцептором

**src/services/axios.config.ts:**
```typescript
import axios from 'axios';
import { environment } from '@/environments/environment';
import { requestInterceptor as loadingRequestInterceptor, 
         responseInterceptor as loadingResponseInterceptor,
         errorInterceptor as loadingErrorInterceptor } from '@/interceptors/loading.interceptor';
import { errorInterceptor as httpErrorInterceptor } from '@/interceptors/error.interceptor';
import { jwtRequestInterceptor, jwtResponseInterceptor } from '@/interceptors/jwt.interceptor';

const api = axios.create({
    baseURL: environment.api,
    headers: {
        'Content-Type': 'application/json'
    },
    timeout: 10000,
});

// Request interceptors (выполняются в порядке добавления)
// Сначала JWT, потом Loading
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

## 5. Обновление Auth Context с поддержкой JWT

**src/contexts/AuthContext.tsx:**
```tsx
'use client';

import React, { createContext, useState, useContext, useEffect, ReactNode } from 'react';
import { useRouter } from 'next/navigation';
import User from '@/models/user.entity';
import { authService } from '@/services/auth.service';
import toast from 'react-hot-toast';

interface AuthContextType {
    currentUser: User | null;
    login: (login: string, password: string) => Promise<User | null>;
    register: (userData: any) => Promise<any>;
    logout: () => void;
    loading: boolean;
    token: string | null;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const useAuth = () => {
    const context = useContext(AuthContext);
    if (!context) {
        throw new Error('useAuth must be used within an AuthProvider');
    }
    return context;
};

interface AuthProviderProps {
    children: ReactNode;
}

export const AuthProvider: React.FC<AuthProviderProps> = ({ children }) => {
    const [currentUser, setCurrentUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);
    const router = useRouter();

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

    const register = async (userData: any): Promise<any> => {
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
        router.push('/auth');
    };

    const value = {
        currentUser,
        login,
        register,
        logout,
        loading,
        token: authService.getToken()
    };

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
};
```

## 6. Создание защищенного маршрута (Auth Guard)

**src/components/ProtectedRoute.tsx:**
```tsx
'use client';

import { useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { useAuth } from '@/contexts/AuthContext';
import { CircularProgress, Box } from '@mui/material';

interface ProtectedRouteProps {
    children: React.ReactNode;
}

export const ProtectedRoute: React.FC<ProtectedRouteProps> = ({ children }) => {
    const { currentUser, loading } = useAuth();
    const router = useRouter();

    useEffect(() => {
        if (!loading && !currentUser) {
            router.push('/auth');
        }
    }, [currentUser, loading, router]);

    if (loading) {
        return (
            <Box display="flex" justifyContent="center" alignItems="center" minHeight="60vh">
                <CircularProgress />
            </Box>
        );
    }

    return currentUser ? <>{children}</> : null;
};
```

## 7. Обновление страницы Users с проверкой авторизации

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
    Box,
    Button,
    Chip
} from '@mui/material';
import { Refresh as RefreshIcon } from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { useAuth } from '@/contexts/AuthContext';
import { ProtectedRoute } from '@/components/ProtectedRoute';
import User from '@/models/user.entity';
import './users.css';

const UsersContent: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(false);
    const [error, setError] = useState<string | null>(null);
    const { currentUser, token } = useAuth();

    useEffect(() => {
        loadUsers();
    }, []);

    const loadUsers = async () => {
        try {
            setLoading(true);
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
        } finally {
            setLoading(false);
        }
    };

    return (
        <Container maxWidth="lg" className="users-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
                <Typography variant="h4" component="h1">
                    Пользователи: {users.length}
                </Typography>
                <Box display="flex" gap={2} alignItems="center">
                    {token && (
                        <Chip 
                            label="JWT активен" 
                            color="success" 
                            size="small"
                            variant="outlined"
                        />
                    )}
                    <Button
                        variant="contained"
                        color="primary"
                        startIcon={<RefreshIcon />}
                        onClick={loadUsers}
                        disabled={loading}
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
            
            {loading ? (
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="200px">
                    <CircularProgress />
                </Box>
            ) : users.length === 0 ? (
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
                                <TableCell>Токен (первые символы)</TableCell>
                            </TableRow>
                        </TableHead>
                        <TableBody>
                            {users.map((user) => (
                                <TableRow key={user.id}>
                                    <TableCell>{user.id}</TableCell>
                                    <TableCell>{user.name}</TableCell>
                                    <TableCell>{user.login}</TableCell>
                                    <TableCell>
                                        {user.token ? `${user.token.substring(0, 15)}...` : '-'}
                                    </TableCell>
                                </TableRow>
                            ))}
                        </TableBody>
                    </Table>
                </TableContainer>
            )}
        </Container>
    );
};

const UsersPage: React.FC = () => {
    return (
        <ProtectedRoute>
            <UsersContent />
        </ProtectedRoute>
    );
};

export default UsersPage;
```

## 8. Обновление страницы Profile с отображением токена

**src/app/users/[id]/page.tsx:**
```tsx
'use client';

import React, { useEffect, useState } from 'react';
import { useParams, useRouter } from 'next/navigation';
import {
    Container,
    Paper,
    Typography,
    Avatar,
    Box,
    Chip,
    CircularProgress,
    Alert,
    Button,
    Card,
    CardContent,
    Divider
} from '@mui/material';
import {
    Person as PersonIcon,
    Badge as BadgeIcon,
    ArrowBack as ArrowBackIcon,
    VpnKey as VpnKeyIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { useAuth } from '@/contexts/AuthContext';
import { ProtectedRoute } from '@/components/ProtectedRoute';
import User from '@/models/user.entity';
import './profile.css';

const ProfileContent: React.FC = () => {
    const { id } = useParams();
    const router = useRouter();
    const { currentUser, token } = useAuth();
    
    const [profileUser, setProfileUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        if (id) {
            loadUserProfile(parseInt(id as string));
        }
    }, [id]);

    const loadUserProfile = async (userId: number) => {
        try {
            setLoading(true);
            setError(null);
            console.log('Загрузка профиля пользователя с ID:', userId);
            const user = await usersService.get(userId);
            console.log('Получен пользователь:', user);
            setProfileUser(user);
        } catch (err: any) {
            console.error('Ошибка загрузки профиля:', err);
            setError('Не удалось загрузить профиль пользователя');
        } finally {
            setLoading(false);
        }
    };

    const handleBack = () => {
        router.back();
    };

    if (loading) {
        return (
            <Container className="profile-container">
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="60vh">
                    <CircularProgress />
                </Box>
            </Container>
        );
    }

    if (error || !profileUser) {
        return (
            <Container className="profile-container">
                <Alert severity="error" className="profile-error">
                    {error || 'Нет пользователя по идентификатору'}
                </Alert>
                <Button
                    startIcon={<ArrowBackIcon />}
                    onClick={handleBack}
                    variant="contained"
                    sx={{ mt: 2 }}
                >
                    Назад
                </Button>
            </Container>
        );
    }

    const isOwnProfile = currentUser?.id === profileUser.id;

    return (
        <Container maxWidth="md" className="profile-container">
            <Button
                startIcon={<ArrowBackIcon />}
                onClick={handleBack}
                className="back-button"
                variant="text"
            >
                Назад
            </Button>

            <Paper elevation={3} className="profile-paper">
                <Box className="profile-header">
                    <Avatar 
                        className="profile-avatar"
                        sx={{ 
                            width: 120, 
                            height: 120,
                            bgcolor: isOwnProfile ? 'primary.main' : 'secondary.main',
                            fontSize: '3rem'
                        }}
                    >
                        {profileUser.login?.charAt(0).toUpperCase() || 'U'}
                    </Avatar>
                    
                    <Typography variant="h4" component="h1" className="profile-name">
                        {profileUser.name || profileUser.login}
                    </Typography>
                    
                    {isOwnProfile && (
                        <Chip 
                            label="Это вы" 
                            color="primary" 
                            icon={<PersonIcon />}
                            className="profile-chip"
                        />
                    )}
                </Box>

                <Divider className="profile-divider" />

                <Box className="profile-info">
                    <Card variant="outlined" className="info-card">
                        <CardContent>
                            <Box display="flex" alignItems="center" gap={1} mb={2}>
                                <BadgeIcon color="primary" />
                                <Typography variant="h6">
                                    Основная информация
                                </Typography>
                            </Box>
                            
                            <Box className="info-row">
                                <Typography variant="body2" color="textSecondary">
                                    ID:
                                </Typography>
                                <Typography variant="body1">
                                    {profileUser.id}
                                </Typography>
                            </Box>
                            
                            <Box className="info-row">
                                <Typography variant="body2" color="textSecondary">
                                    Логин:
                                </Typography>
                                <Typography variant="body1">
                                    {profileUser.login}
                                </Typography>
                            </Box>
                            
                            <Box className="info-row">
                                <Typography variant="body2" color="textSecondary">
                                    Имя:
                                </Typography>
                                <Typography variant="body1">
                                    {profileUser.name || 'Не указано'}
                                </Typography>
                            </Box>

                            {isOwnProfile && token && (
                                <Box className="info-row token-info">
                                    <Typography variant="body2" color="textSecondary">
                                        JWT токен:
                                    </Typography>
                                    <Typography variant="caption" className="token-value">
                                        {token.substring(0, 30)}...
                                    </Typography>
                                </Box>
                            )}
                        </CardContent>
                    </Card>

                    <Card variant="outlined" className="info-card">
                        <CardContent>
                            <Box display="flex" alignItems="center" gap={1} mb={2}>
                                <VpnKeyIcon color="primary" />
                                <Typography variant="h6">
                                    Статус авторизации
                                </Typography>
                            </Box>
                            
                            <Box className="info-row">
                                <Typography variant="body2" color="textSecondary">
                                    Статус:
                                </Typography>
                                <Chip 
                                    size="small"
                                    label={profileUser.token ? "Активен" : "Не активен"}
                                    color={profileUser.token ? "success" : "default"}
                                />
                            </Box>

                            {profileUser.token && (
                                <Box className="info-row">
                                    <Typography variant="body2" color="textSecondary">
                                        Токен:
                                    </Typography>
                                    <Typography variant="caption" className="token-value">
                                        {profileUser.token.substring(0, 20)}...
                                    </Typography>
                                </Box>
                            )}
                        </CardContent>
                    </Card>
                </Box>
            </Paper>
        </Container>
    );
};

const ProfilePage: React.FC = () => {
    return (
        <ProtectedRoute>
            <ProfileContent />
        </ProtectedRoute>
    );
};

export default ProfilePage;
```

## 9. Обновление компонента Header с отображением статуса JWT

**src/components/Header.tsx:**
```tsx
'use client';

import React, { useState } from 'react';
import Link from 'next/link';
import { usePathname, useRouter } from 'next/navigation';
import {
    AppBar,
    Toolbar,
    Button,
    Box,
    IconButton,
    Menu,
    MenuItem,
    Avatar,
    Typography,
    Divider,
    Chip,
    Tooltip
} from '@mui/material';
import {
    Home as HomeIcon,
    People as PeopleIcon,
    Login as LoginIcon,
    Logout as LogoutIcon,
    AccountCircle as AccountCircleIcon,
    Edit as EditIcon,
    VpnKey as VpnKeyIcon
} from '@mui/icons-material';
import { useAuth } from '@/contexts/AuthContext';
import './Header.css';

const Header: React.FC = () => {
    const pathname = usePathname();
    const router = useRouter();
    const { currentUser, logout, token } = useAuth();
    const [anchorEl, setAnchorEl] = useState<null | HTMLElement>(null);
    const open = Boolean(anchorEl);

    const handleMenuClick = (event: React.MouseEvent<HTMLElement>) => {
        setAnchorEl(event.currentTarget);
    };

    const handleMenuClose = () => {
        setAnchorEl(null);
    };

    const handleProfileClick = () => {
        handleMenuClose();
        if (currentUser) {
            router.push(`/users/${currentUser.id}`);
        }
    };

    const handleEditClick = () => {
        handleMenuClose();
        if (currentUser) {
            router.push(`/edit/${currentUser.id}`);
        }
    };

    const handleLogout = () => {
        handleMenuClose();
        logout();
    };

    return (
        <AppBar position="static" color="primary" className="header">
            <Toolbar className="toolbar">
                <Box className="nav-buttons">
                    <Button
                        component={Link}
                        href="/"
                        color="inherit"
                        startIcon={<HomeIcon />}
                        className={pathname === '/' ? 'active' : ''}
                    >
                        Home
                    </Button>

                    {currentUser && (
                        <Button
                            component={Link}
                            href="/users"
                            color="inherit"
                            startIcon={<PeopleIcon />}
                            className={pathname === '/users' ? 'active' : ''}
                        >
                            Пользователи
                        </Button>
                    )}
                </Box>

                <Box className="user-section">
                    {token && (
                        <Tooltip title="JWT токен активен">
                            <Chip
                                icon={<VpnKeyIcon />}
                                label="JWT"
                                size="small"
                                color="success"
                                variant="outlined"
                                className="jwt-chip"
                            />
                        </Tooltip>
                    )}

                    {currentUser ? (
                        <>
                            <Typography variant="body2" className="user-login" sx={{ mr: 1 }}>
                                {currentUser.login}
                            </Typography>
                            
                            <IconButton
                                onClick={handleMenuClick}
                                size="small"
                                className="avatar-button"
                                aria-controls={open ? 'account-menu' : undefined}
                                aria-haspopup="true"
                                aria-expanded={open ? 'true' : undefined}
                            >
                                <Avatar className="avatar">
                                    {currentUser.login?.charAt(0).toUpperCase() || 'U'}
                                </Avatar>
                            </IconButton>
                            
                            <Menu
                                id="account-menu"
                                anchorEl={anchorEl}
                                open={open}
                                onClose={handleMenuClose}
                                onClick={handleMenuClose}
                                transformOrigin={{ horizontal: 'right', vertical: 'top' }}
                                anchorOrigin={{ horizontal: 'right', vertical: 'bottom' }}
                            >
                                <MenuItem disabled>
                                    <Typography variant="body2" color="textSecondary">
                                        {currentUser.login}
                                    </Typography>
                                </MenuItem>
                                <Divider />
                                <MenuItem onClick={handleProfileClick}>
                                    <AccountCircleIcon fontSize="small" sx={{ mr: 1 }} />
                                    Профиль
                                </MenuItem>
                                <MenuItem onClick={handleEditClick}>
                                    <EditIcon fontSize="small" sx={{ mr: 1 }} />
                                    Обновление
                                </MenuItem>
                                <MenuItem onClick={handleLogout}>
                                    <LogoutIcon fontSize="small" sx={{ mr: 1 }} />
                                    Выход
                                </MenuItem>
                            </Menu>
                        </>
                    ) : (
                        <Button
                            component={Link}
                            href="/auth"
                            color="inherit"
                            startIcon={<LoginIcon />}
                            className={pathname === '/auth' ? 'active' : ''}
                        >
                            Вход
                        </Button>
                    )}
                </Box>
            </Toolbar>
        </AppBar>
    );
};

export default Header;
```

## 10. Обновление страницы Home с информацией о JWT

**src/app/home/page.tsx:**
```tsx
'use client';

import React from 'react';
import { Container, Typography, Box, Paper, Chip, Button, Divider } from '@mui/material';
import Link from 'next/link';
import { useAuth } from '@/contexts/AuthContext';
import { VpnKey as VpnKeyIcon } from '@mui/icons-material';
import './home.css';

const HomePage: React.FC = () => {
    const { currentUser, token } = useAuth();

    return (
        <Container maxWidth="lg" className="home-container">
            <Paper elevation={3} className="home-paper">
                {currentUser ? (
                    <>
                        <Typography variant="h2" component="h1" gutterBottom align="center">
                            Добро пожаловать, {currentUser.login}!
                        </Typography>
                        
                        <Box mt={3} display="flex" gap={2} justifyContent="center" flexWrap="wrap">
                            <Chip 
                                label={`ID: ${currentUser.id}`} 
                                color="primary" 
                                variant="outlined" 
                            />
                            <Chip 
                                label="JWT токен активен" 
                                color="success" 
                                variant="outlined"
                                icon={<VpnKeyIcon />}
                            />
                        </Box>

                        {token && (
                            <Box mt={3} className="token-display">
                                <Typography variant="subtitle2" color="textSecondary" gutterBottom>
                                    Ваш JWT токен:
                                </Typography>
                                <Paper variant="outlined" className="token-paper">
                                    <Typography variant="caption" className="token-text">
                                        {token}
                                    </Typography>
                                </Paper>
                            </Box>
                        )}

                        <Divider sx={{ my: 3 }} />

                        <Box mt={2}>
                            <Typography variant="body1" paragraph>
                                Теперь все запросы к API автоматически содержат JWT токен в заголовке Authorization.
                            </Typography>
                            <Typography variant="body2" color="textSecondary">
                                При обновлении страницы данные пользователя восстанавливаются из localStorage.
                            </Typography>
                        </Box>
                    </>
                ) : (
                    <>
                        <Typography variant="h2" component="h1" gutterBottom align="center">
                            Добро пожаловать
                        </Typography>
                        <Typography variant="h5" component="p" align="center" color="textSecondary" paragraph>
                            Войдите или зарегистрируйтесь чтобы продолжить
                        </Typography>
                        <Box mt={4} display="flex" gap={2} justifyContent="center">
                            <Button
                                component={Link}
                                href="/auth"
                                variant="contained"
                                color="primary"
                                size="large"
                            >
                                Войти
                            </Button>
                            <Button
                                component={Link}
                                href="/sign"
                                variant="outlined"
                                color="primary"
                                size="large"
                            >
                                Регистрация
                            </Button>
                        </Box>
                    </>
                )}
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

.token-display {
    max-width: 100%;
    overflow: hidden;
}

.token-paper {
    padding: 1rem;
    background-color: #f5f5f5;
    border-radius: 8px;
    overflow-x: auto;
}

.token-text {
    font-family: monospace;
    word-break: break-all;
    font-size: 0.8rem;
}

@media (prefers-color-scheme: dark) {
    .token-paper {
        background-color: #2d2d2d;
    }
}

@media (max-width: 600px) {
    .home-paper {
        padding: 1.5rem;
    }
    
    .home-paper h1 {
        font-size: 2rem;
    }
}
```

## 11. Обновление страницы авторизации

**src/app/auth/page.tsx:**
```tsx
'use client';

import React, { useState, useEffect } from 'react';
import { useRouter, useSearchParams } from 'next/navigation';
import Link from 'next/link';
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
    Box,
    Chip
} from '@mui/material';
import { Visibility, VisibilityOff, Login as LoginIcon, VpnKey as VpnKeyIcon } from '@mui/icons-material';
import { useAuth } from '@/contexts/AuthContext';
import './auth.css';

interface AuthFormData {
    login: string;
    password: string;
}

const AuthPage: React.FC = () => {
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState<string | null>(null);
    const [successMessage, setSuccessMessage] = useState<string | null>(null);
    const { login, currentUser } = useAuth();
    const router = useRouter();
    const searchParams = useSearchParams();

    useEffect(() => {
        if (searchParams.get('registered') === 'true') {
            setSuccessMessage('Регистрация успешна! Теперь вы можете войти.');
        }
        
        // Если пользователь уже авторизован, перенаправляем на главную
        if (currentUser) {
            router.push('/');
        }
    }, [searchParams, currentUser, router]);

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
        if (!value) return 'Логин обязателен';
        return undefined;
    };

    const validatePassword = (value: string) => {
        if (!value) return 'Пароль обязателен';
        if (value.length < 3) return 'Пароль должен содержать минимум 3 символа';
        return undefined;
    };

    const onSubmit = async (data: AuthFormData) => {
        try {
            setLoading(true);
            setError(null);
            const user = await login(data.login, data.password);
            if (user) {
                router.push('/');
            }
        } catch (err: any) {
            setError(err.response?.data?.message || 'Неверный логин или пароль');
        } finally {
            setLoading(false);
        }
    };

    return (
        <Container maxWidth="sm" className="auth-container">
            <Paper elevation={3} className="auth-paper">
                <Box display="flex" alignItems="center" justifyContent="center" gap={1} mb={2}>
                    <VpnKeyIcon color="primary" fontSize="large" />
                    <Typography variant="h4" component="h1" align="center">
                        Авторизация
                    </Typography>
                </Box>
                
                <form onSubmit={handleSubmit(onSubmit)} className="auth-form">
                    {successMessage && (
                        <Alert severity="success" onClose={() => setSuccessMessage(null)}>
                            {successMessage}
                        </Alert>
                    )}
                    
                    {error && (
                        <Alert severity="error" onClose={() => setError(null)}>
                            {error}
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
                                label="Логин"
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
                                label="Пароль"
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

                    <Box className="jwt-info">
                        <Chip
                            icon={<VpnKeyIcon />}
                            label="После входа JWT токен будет сохранен"
                            size="small"
                            variant="outlined"
                            color="info"
                        />
                    </Box>
                    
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

                    <Box className="auth-links">
                        <Link href="/sign" className="auth-link">
                            Нет аккаунта? Зарегистрироваться
                        </Link>
                    </Box>
                </form>
            </Paper>
        </Container>
    );
};

export default AuthPage;
```

## 12. Обновление страницы регистрации

**src/app/sign/page.tsx:**
```tsx
'use client';

import React, { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';
import Link from 'next/link';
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
import { Visibility, VisibilityOff, PersonAdd, VpnKey as VpnKeyIcon } from '@mui/icons-material';
import { useAuth } from '@/contexts/AuthContext';
import { createLoginForbiddenValidator } from '@/validators/customValidators';
import './sign.css';

interface SignFormData {
    login: string;
    password: string;
    name: string;
}

const SignPage: React.FC = () => {
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const [serverError, setServerError] = useState<string | null>(null);
    const { register: registerUser, currentUser } = useAuth();
    const router = useRouter();

    useEffect(() => {
        if (currentUser) {
            router.push('/');
        }
    }, [currentUser, router]);

    const {
        control,
        handleSubmit,
        watch,
        formState: { errors, isValid, isDirty, touchedFields },
        setError
    } = useForm<SignFormData>({
        mode: 'onChange',
        defaultValues: {
            login: '',
            password: '',
            name: ''
        }
    });

    const loginValue = watch('login');
    const loginForbiddenValidator = createLoginForbiddenValidator();

    const validateLogin = (value: string) => {
        if (!value) return 'Логин обязателен';
        if (value.length < 3) return 'Логин должен содержать минимум 3 символа';
        const forbiddenError = loginForbiddenValidator(value);
        if (forbiddenError) return forbiddenError;
        return undefined;
    };

    const validatePassword = (value: string) => {
        if (!value) return 'Пароль обязателен';
        if (value.length > 8) return 'Максимум 8 символов';
        if (value.length < 3) return 'Минимум 3 символа';
        return undefined;
    };

    const onSubmit = async (data: SignFormData) => {
        try {
            setLoading(true);
            setServerError(null);
            await registerUser(data);
            router.push('/auth?registered=true');
        } catch (err: any) {
            const errors = err.response?.data?.errors;
            if (errors) {
                if (errors.Login) {
                    setError('login', { type: 'manual', message: errors.Login[0] });
                }
                setServerError('Проверьте правильность заполнения полей');
            } else {
                setServerError(err.response?.data?.message || 'Ошибка регистрации');
            }
        } finally {
            setLoading(false);
        }
    };

    return (
        <Container maxWidth="sm" className="sign-container">
            <Paper elevation={3} className="sign-paper">
                <Box display="flex" alignItems="center" justifyContent="center" gap={1} mb={2}>
                    <VpnKeyIcon color="primary" fontSize="large" />
                    <Typography variant="h4" component="h1" align="center">
                        Регистрация
                    </Typography>
                </Box>
                
                <form onSubmit={handleSubmit(onSubmit)} className="sign-form">
                    {serverError && (
                        <Alert severity="error" onClose={() => setServerError(null)}>
                            {serverError}
                        </Alert>
                    )}
                    
                    <Controller
                        name="name"
                        control={control}
                        render={({ field }) => (
                            <TextField
                                {...field}
                                fullWidth
                                label="Имя"
                                variant="outlined"
                                disabled={loading}
                                autoComplete="off"
                                error={!!errors.name}
                                helperText={errors.name?.message}
                            />
                        )}
                    />
                    
                    <Controller
                        name="login"
                        control={control}
                        rules={{ validate: validateLogin }}
                        render={({ field }) => (
                            <TextField
                                {...field}
                                fullWidth
                                label="Логин"
                                variant="outlined"
                                disabled={loading}
                                autoComplete="off"
                                error={!!errors.login}
                                helperText={errors.login?.message}
                                required
                            />
                        )}
                    />

                    {loginValue === 'admin' && touchedFields.login && (
                        <Alert severity="error" className="validation-alert">
                            Недопустимый логин пользователя!
                        </Alert>
                    )}
                    
                    <Controller
                        name="password"
                        control={control}
                        rules={{ validate: validatePassword }}
                        render={({ field }) => (
                            <TextField
                                {...field}
                                fullWidth
                                label="Пароль"
                                type={showPassword ? 'text' : 'password'}
                                variant="outlined"
                                disabled={loading}
                                autoComplete="off"
                                error={!!errors.password}
                                helperText={errors.password?.message}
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
                        startIcon={<PersonAdd />}
                        className="submit-button"
                    >
                        {loading ? 'Регистрация...' : 'Создать аккаунт'}
                    </Button>

                    <Box className="sign-links">
                        <Link href="/auth" className="sign-link">
                            Уже есть аккаунт? Войти
                        </Link>
                    </Box>
                </form>
            </Paper>
        </Container>
    );
};

export default SignPage;
```

## 13. Тестирование функциональности

1. **Сохранение пользователя**:
   - Авторизуйтесь в системе
   - Обновите страницу - пользователь должен остаться авторизованным

2. **JWT в запросах**:
   - Откройте вкладку Network в DevTools
   - Перейдите на страницу пользователей
   - Проверьте заголовки запроса - должен быть `Authorization: Bearer <token>`

3. **Защита маршрутов**:
   - Выйдите из системы
   - Попробуйте перейти на `/users` - должно перенаправить на `/auth`

4. **Отображение токена**:
   - На главной странице отображается ваш JWT токен
   - В профиле видна информация о статусе авторизации

## Сравнение Angular vs Next.js подходов для JWT

| Angular | Next.js |
|---------|---------|
| `HttpInterceptorFn` для JWT | Axios request interceptor |
| `inject(AuthService)` | Прямой импорт `authService` |
| `authService.currentUser()` сигнал | `authService.subscribe()` + контекст |
| `localStorage.getItem('user')` | `localStorage.getItem('user')` (с проверкой `window`) |
| `Bearer ${authService.currentUser()?.token}` | `Bearer ${token}` |
| `canActivate: [authGuard]` | `ProtectedRoute` компонент-обертка |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint5
git checkout -b sprint5

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint5: JWT авторизация"

# Переключение на master
git checkout master

# Ребейз sprint5 в master
git rebase sprint5
```

Эта реализация полностью воспроизводит функциональность Angular JWT подхода на Next.js с:
- Персистентностью пользователя при обновлении страницы
- Автоматическим добавлением JWT токена к запросам
- Обработкой 401 ошибок
- Защитой маршрутов через компонент-обертку
- Отображением информации о токене в интерфейсе