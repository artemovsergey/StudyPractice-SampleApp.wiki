В React для создания профиля пользователя мы будем использовать:
- **Material UI Menu** для выпадающего меню
- **React Router** для получения параметров из URL
- **useParams** хук для доступа к id пользователя
- **AuthGuard** для защиты маршрута профиля

## 1. Обновление компонента Header с меню профиля

**src/components/Header.tsx:**
```tsx
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import {
    AppBar,
    Toolbar,
    Button,
    Box,
    Menu,
    MenuItem,
    Avatar,
    IconButton,
    Tooltip,
    Typography,
    Divider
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
    
    // Состояние для меню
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
            navigate(`/users/${currentUser.id}`);
        }
    };

    const handleLogout = () => {
        handleMenuClose();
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
                    {currentUser ? (
                        <>
                            <Tooltip title="Профиль">
                                <IconButton
                                    onClick={handleMenuClick}
                                    size="small"
                                    sx={{ ml: 2 }}
                                    aria-controls={open ? 'account-menu' : undefined}
                                    aria-haspopup="true"
                                    aria-expanded={open ? 'true' : undefined}
                                >
                                    <Avatar sx={{ width: 32, height: 32, bgcolor: 'secondary.main' }}>
                                        {currentUser.login?.charAt(0).toUpperCase() || 'U'}
                                    </Avatar>
                                </IconButton>
                            </Tooltip>
                            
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
                                <MenuItem onClick={handleLogout}>
                                    <LogoutIcon fontSize="small" sx={{ mr: 1 }} />
                                    Выход
                                </MenuItem>
                            </Menu>
                        </>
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

## 2. Создание компонента Profile

**src/pages/Profile.tsx:**
```tsx
import React, { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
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
    Grid,
    Card,
    CardContent,
    Divider
} from '@mui/material';
import {
    Person as PersonIcon,
    Email as EmailIcon,
    Badge as BadgeIcon,
    ArrowBack as ArrowBackIcon
} from '@mui/icons-material';
import { usersService } from '../services/users.service';
import User from '../models/user.entity';
import { useAuth } from '../contexts/AuthContext';
import './Profile.css';

const Profile: React.FC = () => {
    const { id } = useParams<{ id: string }>();
    const navigate = useNavigate();
    const { currentUser } = useAuth();
    
    const [profileUser, setProfileUser] = useState<User | null>(null);
    const [loading, setLoading] = useState<boolean>(true);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        if (id) {
            loadUserProfile(parseInt(id));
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
        navigate(-1);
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
                <Alert 
                    severity="error" 
                    className="profile-error"
                    action={
                        <Button color="inherit" size="small" onClick={handleBack}>
                            Назад
                        </Button>
                    }
                >
                    {error || 'Нет пользователя по идентификатору'}
                </Alert>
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

                <Grid container spacing={3} className="profile-info">
                    <Grid item xs={12} md={6}>
                        <Card variant="outlined">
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
                            </CardContent>
                        </Card>
                    </Grid>

                    <Grid item xs={12} md={6}>
                        <Card variant="outlined">
                            <CardContent>
                                <Box display="flex" alignItems="center" gap={1} mb={2}>
                                    <EmailIcon color="primary" />
                                    <Typography variant="h6">
                                        Дополнительно
                                    </Typography>
                                </Box>
                                
                                {profileUser.token && (
                                    <Box className="info-row token-info">
                                        <Typography variant="body2" color="textSecondary">
                                            Токен:
                                        </Typography>
                                        <Typography variant="caption" className="token-value">
                                            {profileUser.token.substring(0, 20)}...
                                        </Typography>
                                    </Box>
                                )}
                                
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
                            </CardContent>
                        </Card>
                    </Grid>
                </Grid>
            </Paper>
        </Container>
    );
};

export default Profile;
```

## 3. Стили для компонента Profile

**src/pages/Profile.css:**
```css
.profile-container {
    flex: 1;
    padding: 2rem 1rem;
    max-width: 900px;
    margin: 0 auto;
}

.back-button {
    margin-bottom: 1rem !important;
}

.profile-paper {
    padding: 2rem;
    border-radius: 16px !important;
}

.profile-header {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    margin-bottom: 1.5rem;
}

.profile-avatar {
    margin-bottom: 1rem;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.profile-name {
    margin-bottom: 0.5rem !important;
    font-weight: 500 !important;
}

.profile-chip {
    margin-top: 0.5rem;
}

.profile-divider {
    margin: 1.5rem 0 !important;
}

.profile-info {
    margin-top: 1rem;
}

.info-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.5rem 0;
    border-bottom: 1px solid rgba(0, 0, 0, 0.08);
}

.info-row:last-child {
    border-bottom: none;
}

.token-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
}

.token-value {
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    word-break: break-all;
    background-color: #f5f5f5;
    padding: 0.25rem 0.5rem;
    border-radius: 4px;
    font-family: monospace;
}

.profile-error {
    margin-top: 2rem;
}

/* Адаптивность */
@media (max-width: 600px) {
    .profile-container {
        padding: 1rem 0.5rem;
    }
    
    .profile-paper {
        padding: 1.5rem;
    }
    
    .profile-avatar {
        width: 80px !important;
        height: 80px !important;
        font-size: 2rem !important;
    }
    
    .profile-name {
        font-size: 1.5rem !important;
    }
}
```

## 4. Обновление сервиса UsersService для получения одного пользователя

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
        console.log(`Запрос пользователя с ID: ${id}`);
        const response = await api.get<User>(`/Users/${id}`);
        console.log('Ответ от API:', response.data);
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

## 5. Обновление маршрутизации в App.tsx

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
import Profile from './pages/Profile';
import Auth from './pages/Auth';
import Sign from './pages/Sign';
import NotFound from './pages/NotFound';
import ErrorServer from './pages/ErrorServer';
import { AuthGuard } from './guards/AuthGuard';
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
                                    {/* Публичные маршруты */}
                                    <Route path="/" element={<Home />} />
                                    <Route path="/home" element={<Navigate to="/" replace />} />
                                    <Route path="/auth" element={<Auth />} />
                                    <Route path="/sign" element={<Sign />} />
                                    
                                    {/* Защищенные маршруты */}
                                    <Route path="/users" element={
                                        <AuthGuard>
                                            <Users />
                                        </AuthGuard>
                                    } />
                                    
                                    {/* Маршрут профиля пользователя с параметром id */}
                                    <Route path="/users/:id" element={
                                        <AuthGuard>
                                            <Profile />
                                        </AuthGuard>
                                    } />
                                    
                                    {/* Маршруты ошибок */}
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

## 6. Обновление AuthGuard для редиректа с сохранением returnUrl

**src/guards/AuthGuard.tsx:**
```tsx
import React from 'react';
import { Navigate, useLocation } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import toast from 'react-hot-toast';

interface AuthGuardProps {
    children: React.ReactNode;
}

export const AuthGuard: React.FC<AuthGuardProps> = ({ children }) => {
    const { currentUser } = useAuth();
    const location = useLocation();

    if (!currentUser) {
        toast.error('Пользователь не авторизован', { duration: 3000 });
        
        // Сохраняем текущий URL для редиректа после авторизации
        return <Navigate to="/auth" state={{ from: location.pathname }} replace />;
    }

    return <>{children}</>;
};
```

## 7. Обновление компонента Auth для обработки returnUrl

**src/pages/Auth.tsx:**
```tsx
import React, { useState, useEffect } from 'react';
import { useForm, Controller } from 'react-hook-form';
import {
    Container,
    Paper,
    Typography,
    TextField,
    Button,
    IconButton,
    InputAdornment,
    Alert
} from '@mui/material';
import { Visibility, VisibilityOff, Login as LoginIcon } from '@mui/icons-material';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate, useLocation } from 'react-router-dom';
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
    const location = useLocation();

    // Получаем URL для редиректа после авторизации
    const from = (location.state as any)?.from || '/';

    useEffect(() => {
        if (currentUser) {
            navigate(from, { replace: true });
        }
    }, [currentUser, navigate, from]);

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
            setLoginError(null);
            await login(data.login, data.password);
            // Редирект произойдет в useEffect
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

## Тестирование функциональности

1. **Меню профиля**:
   - Авторизуйтесь в системе
   - Нажмите на аватар в правом верхнем углу
   - Должно открыться меню с пунктами "Профиль" и "Выход"

2. **Просмотр профиля**:
   - Нажмите "Профиль" в меню
   - Должна открыться страница с информацией о пользователе
   - В URL должен быть id пользователя (например, `/users/1`)

3. **Защита маршрута**:
   - Выйдите из системы
   - Попробуйте перейти напрямую по URL `/users/1`
   - Должен сработать AuthGuard и перенаправить на страницу авторизации
   - После успешной авторизации должен произойти редирект обратно на профиль

## Сравнение Angular vs React подходов для профиля

| Angular | React |
|---------|-------|
| `ActivatedRoute` для получения параметров | `useParams()` хук |
| `router.navigate()` | `useNavigate()` хук |
| `authService.currentUser()` сигнал | `useAuth()` контекст |
| `mat-menu` с `matMenuTriggerFor` | Material UI `Menu` компонент |
| `{{ authService.currentUser()?.login }}` | `{currentUser?.login}` |
| `canActivate: [authGuard]` | `AuthGuard` компонент-обертка |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint11
git switch -c sprint11

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint11: Профиль пользователя"

# Переключение на master
git switch master

# Ребейз sprint11 в master
git rebase sprint11
```

Эта реализация полностью повторяет функциональность Angular профиля пользователя с:
- Выпадающим меню профиля в хедере
- Защищенным маршрутом профиля с параметром id
- Загрузкой данных пользователя по ID из API
- Редиректом после авторизации на запрошенную страницу