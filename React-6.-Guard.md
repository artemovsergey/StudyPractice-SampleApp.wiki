# Переписываем Sprint 6 (Guards/Защитники маршрутов) на React

В React для защиты маршрутов мы будем использовать:
- **Protected Route компоненты** (аналог CanActivate)
- **Хуки React Router** для навигации
- **Компонент-обертку** для проверки несохраненных изменений (аналог CanDeactivate)

## 1. Создание Auth Guard (защита авторизованных пользователей)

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
        // Показываем уведомление
        toast.error('Пользователь не авторизован', { duration: 3000 });
        
        // Перенаправляем на страницу авторизации с сохранением returnUrl
        return <Navigate to="/auth" state={{ from: location }} replace />;
    }

    return <>{children}</>;
};
```

## 2. Создание Guard для предотвращения несохраненных изменений

**src/guards/PreventUnsavedChanges.tsx:**
```tsx
import React from 'react';
import { useNavigate, useLocation } from 'react-router-dom';

interface PreventUnsavedChangesProps {
    when: boolean;
    message?: string;
    children: React.ReactNode;
}

export const PreventUnsavedChanges: React.FC<PreventUnsavedChangesProps> = ({ 
    when, 
    message = 'Вы хотите продолжить? Несохраненные изменения будут потеряны.',
    children 
}) => {
    const navigate = useNavigate();
    const location = useLocation();

    React.useEffect(() => {
        const handleBeforeUnload = (e: BeforeUnloadEvent) => {
            if (when) {
                e.preventDefault();
                e.returnValue = message;
                return message;
            }
        };

        const handleNavigation = (e: PopStateEvent) => {
            if (when) {
                e.preventDefault();
                const confirmLeave = window.confirm(message);
                if (!confirmLeave) {
                    // Если пользователь отменил уход, возвращаем его обратно
                    window.history.pushState(null, '', location.pathname);
                }
            }
        };

        window.addEventListener('beforeunload', handleBeforeUnload);
        window.addEventListener('popstate', handleNavigation);

        return () => {
            window.removeEventListener('beforeunload', handleBeforeUnload);
            window.removeEventListener('popstate', handleNavigation);
        };
    }, [when, message, location.pathname]);

    // Перехватываем клики по ссылкам внутри приложения
    const handleLinkClick = (e: React.MouseEvent<HTMLAnchorElement>, to: string) => {
        if (when) {
            e.preventDefault();
            const confirmLeave = window.confirm(message);
            if (confirmLeave) {
                navigate(to);
            }
        }
    };

    // Клонируем children и добавляем обработчик для ссылок
    const childrenWithProps = React.Children.map(children, child => {
        if (React.isValidElement(child) && child.type === 'a') {
            return React.cloneElement(child, {
                onClick: (e: React.MouseEvent<HTMLAnchorElement>) => 
                    handleLinkClick(e, (child.props as any).href)
            });
        }
        return child;
    });

    return <>{childrenWithProps}</>;
};
```

## 3. Создание компонента для проверки несохраненных изменений в форме

**src/hooks/usePreventUnsavedChanges.ts:**
```tsx
import { useEffect } from 'react';
import { useNavigate, useLocation } from 'react-router-dom';

export const usePreventUnsavedChanges = (isDirty: boolean, message?: string) => {
    const navigate = useNavigate();
    const location = useLocation();

    useEffect(() => {
        const handleBeforeUnload = (e: BeforeUnloadEvent) => {
            if (isDirty) {
                e.preventDefault();
                e.returnValue = message || 'Вы хотите продолжить? Несохраненные изменения будут потеряны.';
                return e.returnValue;
            }
        };

        const handleNavigation = (e: PopStateEvent) => {
            if (isDirty) {
                e.preventDefault();
                const confirmLeave = window.confirm(message || 'Вы хотите продолжить? Несохраненные изменения будут потеряны.');
                if (!confirmLeave) {
                    // Возвращаем пользователя обратно
                    window.history.pushState(null, '', location.pathname);
                }
            }
        };

        window.addEventListener('beforeunload', handleBeforeUnload);
        window.addEventListener('popstate', handleNavigation);

        return () => {
            window.removeEventListener('beforeunload', handleBeforeUnload);
            window.removeEventListener('popstate', handleNavigation);
        };
    }, [isDirty, message, location.pathname]);
};
```

## 4. Обновление компонента Sign с защитой от несохраненных изменений

**src/pages/Sign.tsx:**
```tsx
import React, { useState, useEffect } from 'react';
import { useForm, Controller } from 'react-hook-form';
import { useNavigate, useLocation } from 'react-router-dom';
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
    Dialog,
    DialogTitle,
    DialogContent,
    DialogContentText,
    DialogActions
} from '@mui/material';
import { Visibility, VisibilityOff, PersonAdd } from '@mui/icons-material';
import { useAuth } from '../contexts/AuthContext';
import { usePreventUnsavedChanges } from '../hooks/usePreventUnsavedChanges';
import toast from 'react-hot-toast';
import './Sign.css';

interface SignFormData {
    login: string;
    password: string;
    name: string;
}

const Sign: React.FC = () => {
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const [showLeaveDialog, setShowLeaveDialog] = useState(false);
    const [pendingNavigation, setPendingNavigation] = useState<string | null>(null);
    const { register: registerUser, currentUser } = useAuth();
    const navigate = useNavigate();
    const location = useLocation();

    const {
        control,
        handleSubmit,
        formState: { errors, isValid, isDirty, touchedFields },
        watch
    } = useForm<SignFormData>({
        mode: 'onChange',
        defaultValues: {
            login: '',
            password: '',
            name: ''
        }
    });

    const loginValue = watch('login');

    // Используем хук для предотвращения несохраненных изменений
    usePreventUnsavedChanges(isDirty, 'У вас есть несохраненные изменения. Вы действительно хотите покинуть страницу?');

    // Перехватываем попытки навигации
    useEffect(() => {
        const handleNavigation = (e: MouseEvent) => {
            const target = e.target as HTMLElement;
            const link = target.closest('a');
            
            if (link && isDirty) {
                e.preventDefault();
                const href = link.getAttribute('href');
                if (href && !href.startsWith('#')) {
                    setPendingNavigation(href);
                    setShowLeaveDialog(true);
                }
            }
        };

        document.addEventListener('click', handleNavigation);
        return () => document.removeEventListener('click', handleNavigation);
    }, [isDirty]);

    const validateLogin = (value: string) => {
        if (!value) {
            return 'Логин обязателен';
        }
        if (value === 'admin') {
            return 'Недопустимый логин пользователя!';
        }
        return undefined;
    };

    const validatePassword = (value: string) => {
        if (!value) {
            return 'Пароль обязателен';
        }
        if (value.length > 8) {
            return 'Максимум 8 символов';
        }
        return undefined;
    };

    const onSubmit = async (data: SignFormData) => {
        try {
            setLoading(true);
            await registerUser(data);
            toast.success('Регистрация успешна! Теперь войдите в систему');
            navigate('/auth');
        } catch (error: any) {
            const errors = error.response?.data?.errors;
            if (errors) {
                Object.values(errors).forEach((err: any) => {
                    toast.error(err[0]);
                });
            } else {
                toast.error(error.response?.data?.message || 'Ошибка регистрации');
            }
        } finally {
            setLoading(false);
        }
    };

    const handleLeaveConfirm = () => {
        setShowLeaveDialog(false);
        if (pendingNavigation) {
            navigate(pendingNavigation);
        }
        setPendingNavigation(null);
    };

    const handleLeaveCancel = () => {
        setShowLeaveDialog(false);
        setPendingNavigation(null);
    };

    // Если пользователь уже авторизован, перенаправляем на главную
    useEffect(() => {
        if (currentUser) {
            navigate('/');
        }
    }, [currentUser, navigate]);

    return (
        <>
            <Container maxWidth="sm" className="sign-container">
                <Paper elevation={3} className="sign-paper">
                    <Typography 
                        variant="h4" 
                        component="h1" 
                        gutterBottom 
                        align="center"
                        style={{ color: '#3F51B5', fontWeight: 500 }}
                    >
                        Регистрация
                    </Typography>
                    
                    <form onSubmit={handleSubmit(onSubmit)} className="sign-form">
                        {/* Поле Name */}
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
                        
                        {/* Поле Login */}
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
                        
                        {/* Поле Password */}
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

                        {/* Индикатор несохраненных изменений */}
                        {isDirty && (
                            <Alert severity="info" className="dirty-indicator">
                                ✏️ У вас есть несохраненные изменения
                            </Alert>
                        )}

                        {/* Отладочная информация */}
                        {process.env.NODE_ENV === 'development' && (
                            <Box className="debug-info">
                                <Typography variant="caption" color="textSecondary">
                                    Форма изменена: {isDirty ? 'Да' : 'Нет'}
                                </Typography>
                                <Typography variant="caption" color="textSecondary">
                                    Статус формы: {isValid ? 'VALID' : 'INVALID'}
                                </Typography>
                            </Box>
                        )}
                        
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

                        <Button
                            fullWidth
                            variant="text"
                            onClick={() => {
                                if (isDirty) {
                                    setPendingNavigation('/auth');
                                    setShowLeaveDialog(true);
                                } else {
                                    navigate('/auth');
                                }
                            }}
                            disabled={loading}
                        >
                            Уже есть аккаунт? Войти
                        </Button>
                    </form>
                </Paper>
            </Container>

            {/* Диалог подтверждения ухода со страницы */}
            <Dialog
                open={showLeaveDialog}
                onClose={handleLeaveCancel}
                aria-labelledby="leave-dialog-title"
                aria-describedby="leave-dialog-description"
            >
                <DialogTitle id="leave-dialog-title">
                    Подтверждение
                </DialogTitle>
                <DialogContent>
                    <DialogContentText id="leave-dialog-description">
                        У вас есть несохраненные изменения. Вы действительно хотите покинуть страницу?
                    </DialogContentText>
                </DialogContent>
                <DialogActions>
                    <Button onClick={handleLeaveCancel} color="primary">
                        Отмена
                    </Button>
                    <Button onClick={handleLeaveConfirm} color="error" autoFocus>
                        Покинуть страницу
                    </Button>
                </DialogActions>
            </Dialog>
        </>
    );
};

export default Sign;
```

## 5. Обновление маршрутизации с использованием Guards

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

## 6. Обновление компонента Users для проверки авторизации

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
import { useNavigate, useLocation } from 'react-router-dom';
import { useLoading } from '../contexts/LoadingContext';
import './Users.css';

const Users: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [error, setError] = useState<string | null>(null);
    const [refreshKey, setRefreshKey] = useState(0);
    const { currentUser } = useAuth();
    const { loading } = useLoading();
    const navigate = useNavigate();
    const location = useLocation();

    useEffect(() => {
        // AuthGuard уже должен защитить этот маршрут,
        // но добавим дополнительную проверку для безопасности
        if (!currentUser) {
            console.log('Пользователь не авторизован, перенаправление...');
            navigate('/auth', { state: { from: location } });
            return;
        }
        loadUsers();
    }, [currentUser, navigate, location, refreshKey]);

    const loadUsers = async () => {
        try {
            setError(null);
            const data = await usersService.getAll();
            setUsers(data);
        } catch (err: any) {
            if (err.response?.status === 401) {
                setError('Сессия истекла. Пожалуйста, войдите в систему заново.');
                // Перенаправляем на страницу входа после небольшой задержки
                setTimeout(() => {
                    navigate('/auth', { state: { from: location } });
                }, 2000);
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
        return null; // Перенаправление происходит в useEffect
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

## 7. Обновление компонента Sign.css

**src/pages/Sign.css:**
```css
.sign-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 80vh;
    padding: 1rem;
}

.sign-paper {
    padding: 2rem;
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
    margin-top: 0.5rem;
    height: 48px;
}

.validation-alert {
    margin: 0.5rem 0;
    text-align: center;
}

.dirty-indicator {
    margin: 0.5rem 0;
    font-size: 0.875rem;
}

.debug-info {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    padding: 1rem;
    background-color: #f5f5f5;
    border-radius: 4px;
    font-size: 0.75rem;
}

/* Стиль для disabled кнопки */
button[disabled] {
    background-color: #b7b7b7 !important;
    color: rgba(0, 0, 0, 0.26) !important;
    cursor: not-allowed !important;
}
```

## Тестирование

1. **Тест AuthGuard**:
   - Выйдите из системы
   - Попробуйте перейти по прямой ссылке `/users`
   - Должно появиться уведомление "Пользователь не авторизован"
   - Должен произойти редирект на `/auth` с сохранением returnUrl

2. **Тест PreventUnsavedChanges**:
   - Перейдите на страницу регистрации `/sign`
   - Заполните любое поле
   - Попробуйте перейти по ссылке "Уже есть аккаунт? Войти"
   - Должно появиться диалоговое окно с подтверждением
   - Попробуйте обновить страницу - должно появиться стандартное предупреждение браузера

## Сравнение Angular vs React подходов для Guards

| Angular | React |
|---------|-------|
| `CanActivateFn` для защиты маршрутов | Компонент-обертка `AuthGuard` |
| `CanDeactivateFn` для защиты от ухода | Хук `usePreventUnsavedChanges` + диалог |
| `inject(Router)` для навигации | `useNavigate()` хук |
| `snackBar.open()` для уведомлений | `toast.error()` |
| `queryParams: { returnUrl: state.url }` | `state: { from: location }` |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint10
git switch -c sprint10

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint10: Защитники маршрутов"

# Переключение на master
git switch master

# Ребейз sprint10 в master
git rebase sprint10
```

Эта реализация полностью повторяет функциональность Angular guards с:
- Защитой маршрутов от неавторизованных пользователей
- Сохранением returnUrl для редиректа после авторизации
- Защитой от потери несохраненных данных в форме
- Уведомлениями о необходимости авторизации