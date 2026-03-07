В этом спринте мы добавим компоненты Header, Users, Auth, Sign и настроим маршрутизацию в Next.js приложении.

## 1. Обновление структуры проекта

```
src/
  ├── app/
  │   ├── api/
  │   ├── auth/
  │   │   └── page.tsx
  │   ├── home/
  │   │   └── page.tsx
  │   ├── sign/
  │   │   └── page.tsx
  │   ├── users/
  │   │   └── page.tsx
  │   ├── layout.tsx
  │   ├── page.tsx
  │   └── globals.css
  ├── components/
  │   ├── Header.tsx
  │   └── Header.css
  ├── contexts/
  │   └── AuthContext.tsx
  ├── models/
  │   └── user.entity.ts
  ├── services/
  │   ├── axios.config.ts
  │   ├── auth.service.ts
  │   └── users.service.ts
  └── styles/
      ├── Home.css
      ├── Auth.css
      ├── Sign.css
      └── Users.css
```

## 2. Обновление модели User

**src/models/user.entity.ts:**
```typescript
export default interface User {
    id: number;
    name: string;
    login: string;
    password?: string;
    token?: string;
}
```

## 3. Создание Auth Context для управления состоянием пользователя

**src/contexts/AuthContext.tsx:**
```tsx
'use client';

import React, { createContext, useState, useContext, useEffect, ReactNode } from 'react';
import User from '@/models/user.entity';
import { authService } from '@/services/auth.service';
import { useRouter } from 'next/navigation';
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

interface AuthProviderProps {
    children: ReactNode;
}

export const AuthProvider: React.FC<AuthProviderProps> = ({ children }) => {
    const [currentUser, setCurrentUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);
    const router = useRouter();

    useEffect(() => {
        // Проверяем localStorage при загрузке
        const initializeUser = () => {
            const userJson = localStorage.getItem('user');
            if (userJson) {
                try {
                    const user: User = JSON.parse(userJson);
                    setCurrentUser(user);
                    console.log('Отправили данные пользователя из localStorage');
                } catch (error) {
                    console.error('Ошибка парсинга пользователя из localStorage', error);
                    localStorage.removeItem('user');
                }
            } else {
                console.log('localStorage не содержит данных о пользователе');
            }
            setLoading(false);
        };

        initializeUser();
    }, []);

    const login = async (login: string, password: string): Promise<User | null> => {
        try {
            const user = await authService.login({ login, password });
            if (user) {
                localStorage.setItem('user', JSON.stringify(user));
                setCurrentUser(user);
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
        localStorage.removeItem('user');
        setCurrentUser(null);
        toast.success('Вы вышли из системы');
        router.push('/auth');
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

## 4. Обновление сервиса Auth

**src/services/auth.service.ts:**
```typescript
import api from './axios.config';
import User from '../models/user.entity';

class AuthService {
    async login(credentials: { login: string; password: string }): Promise<User | null> {
        const response = await api.post<User>('/Users/Login', credentials);
        const user = response.data;
        if (user) {
            localStorage.setItem('user', JSON.stringify(user));
        }
        return user;
    }

    async register(userData: any): Promise<any> {
        const response = await api.post('/Users', userData);
        return response.data;
    }

    logout(): void {
        localStorage.removeItem('user');
    }

    getCurrentUser(): User | null {
        if (typeof window === 'undefined') return null; // Для SSR
        const userStr = localStorage.getItem('user');
        if (userStr) {
            return JSON.parse(userStr);
        }
        return null;
    }
}

export const authService = new AuthService();
```

## 5. Создание компонента Header

**src/components/Header.tsx:**
```tsx
'use client';

import React from 'react';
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
    Divider
} from '@mui/material';
import {
    Home as HomeIcon,
    People as PeopleIcon,
    Login as LoginIcon,
    Logout as LogoutIcon,
    AccountCircle as AccountCircleIcon
} from '@mui/icons-material';
import { useAuth } from '@/contexts/AuthContext';
import './Header.css';

const Header: React.FC = () => {
    const pathname = usePathname();
    const router = useRouter();
    const { currentUser, logout } = useAuth();
    const [anchorEl, setAnchorEl] = React.useState<null | HTMLElement>(null);
    const open = Boolean(anchorEl);

    const handleMenuClick = (event: React.MouseEvent<HTMLElement>) => {
        setAnchorEl(event.currentTarget);
    };

    const handleMenuClose = () => {
        setAnchorEl(null);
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
                    {currentUser ? (
                        <>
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
                                <MenuItem onClick={() => {
                                    handleMenuClose();
                                    router.push(`/users/${currentUser.id}`);
                                }}>
                                    <AccountCircleIcon fontSize="small" sx={{ mr: 1 }} />
                                    Профиль
                                </MenuItem>
                                <MenuItem onClick={handleLogout}>
                                    <LogoutIcon fontSize="small" sx={{ mr: 1 }} />
                                    Выход
                                </MenuItem>
                            </Menu>
                        </>
                    ) : (
                        <>
                            <Button
                                component={Link}
                                href="/auth"
                                color="inherit"
                                startIcon={<LoginIcon />}
                                className={pathname === '/auth' ? 'active' : ''}
                                sx={{ mr: 1 }}
                            >
                                Вход
                            </Button>
                            <Button
                                component={Link}
                                href="/sign"
                                color="inherit"
                                variant="outlined"
                                sx={{ 
                                    borderColor: 'white',
                                    color: 'white',
                                    '&:hover': {
                                        borderColor: 'white',
                                        backgroundColor: 'rgba(255,255,255,0.1)'
                                    }
                                }}
                            >
                                Регистрация
                            </Button>
                        </>
                    )}
                </Box>
            </Toolbar>
        </AppBar>
    );
};

export default Header;
```

**src/components/Header.css:**
```css
.header {
    flex-shrink: 0;
}

.toolbar {
    display: flex;
    justify-content: space-between;
}

.nav-buttons {
    display: flex;
    gap: 0.5rem;
}

.nav-buttons .active {
    background-color: rgba(255, 255, 255, 0.15);
    border-radius: 4px;
}

.user-section {
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.avatar-button {
    padding: 0;
}

.avatar {
    width: 35px;
    height: 35px;
    background-color: #f50057;
    transition: transform 0.2s;
}

.avatar-button:hover .avatar {
    transform: scale(1.1);
}

/* Адаптивность */
@media (max-width: 600px) {
    .nav-buttons {
        gap: 0.25rem;
    }
    
    .nav-buttons button span {
        display: none;
    }
    
    .user-section button:not(.avatar-button) span {
        display: none;
    }
}
```

## 6. Создание страницы Auth (авторизация)

**src/app/auth/page.tsx:**
```tsx
'use client';

import React, { useState } from 'react';
import { useRouter } from 'next/navigation';
import Link from 'next/link';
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
import { useAuth } from '@/contexts/AuthContext';
import './auth.css';

const AuthPage: React.FC = () => {
    const [formData, setFormData] = useState({ login: '', password: '' });
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState<string | null>(null);
    const { login } = useAuth();
    const router = useRouter();

    const handleSubmit = async (e: React.FormEvent) => {
        e.preventDefault();
        
        if (!formData.login || !formData.password) {
            setError('Заполните все поля');
            return;
        }

        try {
            setLoading(true);
            setError(null);
            const user = await login(formData.login, formData.password);
            if (user) {
                router.push('/');
            }
        } catch (err: any) {
            setError(err.response?.data?.message || 'Ошибка авторизации');
        } finally {
            setLoading(false);
        }
    };

    const isFormValid = formData.login && formData.password;

    return (
        <Container maxWidth="sm" className="auth-container">
            <Paper elevation={3} className="auth-paper">
                <Typography variant="h4" component="h1" gutterBottom align="center">
                    Авторизация
                </Typography>
                
                <form onSubmit={handleSubmit} className="auth-form">
                    {error && (
                        <Alert severity="error" onClose={() => setError(null)}>
                            {error}
                        </Alert>
                    )}
                    
                    <TextField
                        fullWidth
                        label="Логин"
                        variant="outlined"
                        value={formData.login}
                        onChange={(e) => setFormData({ ...formData, login: e.target.value })}
                        disabled={loading}
                        autoComplete="off"
                        required
                    />
                    
                    <TextField
                        fullWidth
                        label="Пароль"
                        type={showPassword ? 'text' : 'password'}
                        variant="outlined"
                        value={formData.password}
                        onChange={(e) => setFormData({ ...formData, password: e.target.value })}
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
                    
                    <Button
                        fullWidth
                        type="submit"
                        variant="contained"
                        color="primary"
                        size="large"
                        disabled={!isFormValid || loading}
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

**src/app/auth/auth.css:**
```css
.auth-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: calc(100vh - 64px);
    padding: 2rem 1rem;
}

.auth-paper {
    padding: 2.5rem;
    width: 100%;
    max-width: 450px;
}

.auth-form {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
    margin-top: 1.5rem;
}

.submit-button {
    height: 48px;
    font-size: 1.1rem;
}

.auth-links {
    text-align: center;
    margin-top: 1rem;
}

.auth-link {
    color: #3f51b5;
    text-decoration: none;
    font-size: 0.9rem;
}

.auth-link:hover {
    text-decoration: underline;
}

/* Стиль для disabled кнопки */
button[disabled] {
    background-color: #b7b7b7 !important;
    color: rgba(0, 0, 0, 0.26) !important;
}

/* Адаптивность */
@media (max-width: 600px) {
    .auth-paper {
        padding: 1.5rem;
    }
}
```

## 7. Создание страницы Sign (регистрация)

**src/app/sign/page.tsx:**
```tsx
'use client';

import React, { useState } from 'react';
import { useRouter } from 'next/navigation';
import Link from 'next/link';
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
import { Visibility, VisibilityOff, PersonAdd } from '@mui/icons-material';
import { useAuth } from '@/contexts/AuthContext';
import './sign.css';

const SignPage: React.FC = () => {
    const [formData, setFormData] = useState({ login: '', password: '', name: '' });
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState<string | null>(null);
    const { register } = useAuth();
    const router = useRouter();

    const handleSubmit = async (e: React.FormEvent) => {
        e.preventDefault();
        
        if (!formData.login || !formData.password) {
            setError('Заполните все обязательные поля');
            return;
        }

        try {
            setLoading(true);
            setError(null);
            await register(formData);
            router.push('/auth');
        } catch (err: any) {
            const errors = err.response?.data?.errors;
            if (errors) {
                setError(Object.values(errors).flat().join(', '));
            } else {
                setError(err.response?.data?.message || 'Ошибка регистрации');
            }
        } finally {
            setLoading(false);
        }
    };

    const isFormValid = formData.login && formData.password;

    return (
        <Container maxWidth="sm" className="sign-container">
            <Paper elevation={3} className="sign-paper">
                <Typography variant="h4" component="h1" gutterBottom align="center">
                    Регистрация
                </Typography>
                
                <form onSubmit={handleSubmit} className="sign-form">
                    {error && (
                        <Alert severity="error" onClose={() => setError(null)}>
                            {error}
                        </Alert>
                    )}
                    
                    <TextField
                        fullWidth
                        label="Имя"
                        variant="outlined"
                        value={formData.name}
                        onChange={(e) => setFormData({ ...formData, name: e.target.value })}
                        disabled={loading}
                        autoComplete="off"
                    />
                    
                    <TextField
                        fullWidth
                        label="Логин"
                        variant="outlined"
                        value={formData.login}
                        onChange={(e) => setFormData({ ...formData, login: e.target.value })}
                        disabled={loading}
                        autoComplete="off"
                        required
                    />
                    
                    <TextField
                        fullWidth
                        label="Пароль"
                        type={showPassword ? 'text' : 'password'}
                        variant="outlined"
                        value={formData.password}
                        onChange={(e) => setFormData({ ...formData, password: e.target.value })}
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
                    
                    <Button
                        fullWidth
                        type="submit"
                        variant="contained"
                        color="primary"
                        size="large"
                        disabled={!isFormValid || loading}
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

**src/app/sign/sign.css:**
```css
.sign-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: calc(100vh - 64px);
    padding: 2rem 1rem;
}

.sign-paper {
    padding: 2.5rem;
    width: 100%;
    max-width: 450px;
}

.sign-form {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
    margin-top: 1.5rem;
}

.submit-button {
    height: 48px;
    font-size: 1.1rem;
}

.sign-links {
    text-align: center;
    margin-top: 1rem;
}

.sign-link {
    color: #3f51b5;
    text-decoration: none;
    font-size: 0.9rem;
}

.sign-link:hover {
    text-decoration: underline;
}

/* Адаптивность */
@media (max-width: 600px) {
    .sign-paper {
        padding: 1.5rem;
    }
}
```

## 8. Обновление страницы Home

**src/app/home/page.tsx:**
```tsx
'use client';

import React from 'react';
import { Container, Typography, Box, Paper } from '@mui/material';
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
```

## 9. Обновление страницы Users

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
    Button
} from '@mui/material';
import { Refresh as RefreshIcon } from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { useAuth } from '@/contexts/AuthContext';
import User from '@/models/user.entity';
import './users.css';

const UsersPage: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(true);
    const [error, setError] = useState<string | null>(null);
    const { currentUser } = useAuth();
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

    if (!currentUser) {
        return null;
    }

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
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
                <Typography variant="h4" component="h1">
                    Пользователи: {users.length}
                </Typography>
                <Button
                    variant="contained"
                    color="primary"
                    startIcon={<RefreshIcon />}
                    onClick={loadUsers}
                >
                    Обновить
                </Button>
            </Box>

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

**src/app/users/users.css:**
```css
.users-container {
    flex: 1;
    padding: 2rem 1rem;
    min-height: calc(100vh - 64px);
}
```

## 10. Обновление корневого макета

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
import { AuthProvider } from '@/contexts/AuthContext';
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
                        <AuthProvider>
                            <div className="app">
                                <Header />
                                <main className="main-content">
                                    {children}
                                </main>
                            </div>
                        </AuthProvider>
                    </ThemeProvider>
                </AppRouterCacheProvider>
            </body>
        </html>
    );
}
```

## 11. Обновление глобальных стилей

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

/* Анимации */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.fade-in {
    animation: fadeIn 0.3s ease-in-out;
}
```

## 12. Обновление корневой страницы для редиректа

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

## 13. Запуск приложения

```bash
# Режим разработки
npm run dev

# Сборка для продакшн
npm run build

# Запуск продакшн сборки
npm run start
```

Приложение будет доступно по адресу: http://localhost:3000

## 14. Git команды

```bash
# Проверка статуса
git status

# Создание ветки sprint2
git checkout -b sprint2

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint2: Добавление компонентов Header, Users, Auth, Sign"

# Переключение на master
git checkout master

# Ребейз sprint2 в master
git rebase sprint2
```

## Сравнение Angular vs Next.js подходов для Sprint 2

| Angular | Next.js |
|---------|---------|
| `ng g c header` | Создание компонента в `components/Header.tsx` |
| `RouterModule` для навигации | `next/link` + `useRouter()` |
| `@Injectable()` сервисы | Контекст + обычные сервисы |
| `(click)` события | `onClick` обработчики |
| `[(ngModel)]` двустороннее связывание | Контролируемые компоненты с `useState` |
| `@if` в шаблоне | Тернарные операторы в JSX |
| `inject(Router)` | `useRouter()` хук |

Эта реализация полностью воспроизводит функциональность Angular приложения на Next.js с:
- Навигацией между страницами
- Авторизацией и регистрацией
- Сохранением состояния пользователя
- Защитой маршрутов
- Адаптивным дизайном