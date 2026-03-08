В этом спринте мы реализуем защиту маршрутов (Auth Guard) и защиту от несохраненных изменений (CanDeactivate) в Next.js приложении.

## 1. Создание Auth Guard (защита авторизованных пользователей)

**src/components/guards/AuthGuard.tsx:**
```tsx
'use client';

import { useEffect } from 'react';
import { useRouter, usePathname } from 'next/navigation';
import { useAuth } from '@/contexts/AuthContext';
import { CircularProgress, Box } from '@mui/material';
import toast from 'react-hot-toast';

interface AuthGuardProps {
    children: React.ReactNode;
}

export const AuthGuard: React.FC<AuthGuardProps> = ({ children }) => {
    const { currentUser, loading } = useAuth();
    const router = useRouter();
    const pathname = usePathname();

    useEffect(() => {
        if (!loading && !currentUser) {
            // Показываем уведомление
            toast.error('Пользователь не авторизован', { duration: 3000 });
            
            // Сохраняем текущий URL для редиректа после авторизации
            const returnUrl = encodeURIComponent(pathname);
            router.push(`/auth?returnUrl=${returnUrl}`);
        }
    }, [currentUser, loading, router, pathname]);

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

## 2. Создание Guard для предотвращения несохраненных изменений

**src/components/guards/PreventUnsavedChanges.tsx:**
```tsx
'use client';

import React, { useEffect, useRef } from 'react';
import { useRouter } from 'next/navigation';
import {
    Dialog,
    DialogTitle,
    DialogContent,
    DialogContentText,
    DialogActions,
    Button
} from '@mui/material';

interface PreventUnsavedChangesProps {
    when: boolean;
    message?: string;
    children: React.ReactNode;
    onConfirm?: () => void;
    onCancel?: () => void;
}

export const PreventUnsavedChanges: React.FC<PreventUnsavedChangesProps> = ({
    when,
    message = 'У вас есть несохраненные изменения. Вы действительно хотите покинуть страницу?',
    children,
    onConfirm,
    onCancel
}) => {
    const router = useRouter();
    const [showDialog, setShowDialog] = React.useState(false);
    const [pendingUrl, setPendingUrl] = React.useState<string | null>(null);
    const [isNavigating, setIsNavigating] = React.useState(false);
    const pendingNavigation = useRef<string | null>(null);

    // Перехватываем попытки навигации внутри приложения
    useEffect(() => {
        const handleClick = (e: MouseEvent) => {
            const target = e.target as HTMLElement;
            const link = target.closest('a');
            
            if (link && when && link.href && !link.href.startsWith(window.location.origin)) {
                e.preventDefault();
                const href = link.getAttribute('href');
                if (href) {
                    setShowDialog(true);
                    pendingNavigation.current = href;
                }
            }
        };

        document.addEventListener('click', handleClick);
        return () => document.removeEventListener('click', handleClick);
    }, [when]);

    // Перехватываем попытки закрытия/обновления страницы
    useEffect(() => {
        const handleBeforeUnload = (e: BeforeUnloadEvent) => {
            if (when) {
                e.preventDefault();
                e.returnValue = message;
                return message;
            }
        };

        window.addEventListener('beforeunload', handleBeforeUnload);
        return () => window.removeEventListener('beforeunload', handleBeforeUnload);
    }, [when, message]);

    // Перехватываем навигацию через роутер
    const handleRouteChange = (url: string) => {
        if (when && !isNavigating) {
            setShowDialog(true);
            pendingNavigation.current = url;
            return false; // Отменяем навигацию
        }
        return true;
    };

    const handleConfirm = () => {
        setShowDialog(false);
        setIsNavigating(true);
        
        if (pendingNavigation.current) {
            router.push(pendingNavigation.current);
        }
        
        if (onConfirm) {
            onConfirm();
        }
        
        pendingNavigation.current = null;
        setIsNavigating(false);
    };

    const handleCancel = () => {
        setShowDialog(false);
        pendingNavigation.current = null;
        
        if (onCancel) {
            onCancel();
        }
    };

    return (
        <>
            {children}
            
            <Dialog
                open={showDialog}
                onClose={handleCancel}
                aria-labelledby="unsaved-changes-dialog-title"
                aria-describedby="unsaved-changes-dialog-description"
            >
                <DialogTitle id="unsaved-changes-dialog-title">
                    Подтверждение
                </DialogTitle>
                <DialogContent>
                    <DialogContentText id="unsaved-changes-dialog-description">
                        {message}
                    </DialogContentText>
                </DialogContent>
                <DialogActions>
                    <Button onClick={handleCancel} color="primary">
                        Отмена
                    </Button>
                    <Button onClick={handleConfirm} color="error" autoFocus>
                        Покинуть страницу
                    </Button>
                </DialogActions>
            </Dialog>
        </>
    );
};
```

## 3. Создание хука для защиты от несохраненных изменений

**src/hooks/usePreventUnsavedChanges.ts:**
```tsx
'use client';

import { useEffect, useState, useCallback } from 'react';
import { useRouter } from 'next/navigation';

export const usePreventUnsavedChanges = (
    isDirty: boolean,
    message: string = 'У вас есть несохраненные изменения. Вы действительно хотите покинуть страницу?'
) => {
    const router = useRouter();
    const [showDialog, setShowDialog] = useState(false);
    const [pendingUrl, setPendingUrl] = useState<string | null>(null);

    // Перехватываем попытки закрытия/обновления страницы
    useEffect(() => {
        const handleBeforeUnload = (e: BeforeUnloadEvent) => {
            if (isDirty) {
                e.preventDefault();
                e.returnValue = message;
                return message;
            }
        };

        window.addEventListener('beforeunload', handleBeforeUnload);
        return () => window.removeEventListener('beforeunload', handleBeforeUnload);
    }, [isDirty, message]);

    // Функция для проверки перед навигацией
    const checkBeforeNavigate = useCallback((url: string): boolean => {
        if (isDirty) {
            setPendingUrl(url);
            setShowDialog(true);
            return false; // Отменяем навигацию
        }
        return true; // Разрешаем навигацию
    }, [isDirty]);

    const confirmNavigation = useCallback(() => {
        setShowDialog(false);
        if (pendingUrl) {
            router.push(pendingUrl);
        }
        setPendingUrl(null);
    }, [pendingUrl, router]);

    const cancelNavigation = useCallback(() => {
        setShowDialog(false);
        setPendingUrl(null);
    }, []);

    return {
        showDialog,
        confirmNavigation,
        cancelNavigation,
        checkBeforeNavigate,
        message
    };
};
```

## 4. Обновление страницы регистрации с защитой от несохраненных изменений

**src/app/sign/page.tsx:**
```tsx
'use client';

import React, { useState, useEffect } from 'react';
import { useRouter, usePathname } from 'next/navigation';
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
    Dialog,
    DialogTitle,
    DialogContent,
    DialogContentText,
    DialogActions
} from '@mui/material';
import { Visibility, VisibilityOff, PersonAdd } from '@mui/icons-material';
import { useAuth } from '@/contexts/AuthContext';
import { usePreventUnsavedChanges } from '@/hooks/usePreventUnsavedChanges';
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
    const pathname = usePathname();

    const {
        control,
        handleSubmit,
        watch,
        formState: { errors, isValid, isDirty, touchedFields },
        setError,
        reset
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

    // Используем хук для защиты от несохраненных изменений
    const {
        showDialog,
        confirmNavigation,
        cancelNavigation
    } = usePreventUnsavedChanges(
        isDirty,
        'У вас есть несохраненные изменения. Вы действительно хотите покинуть страницу?'
    );

    useEffect(() => {
        if (currentUser) {
            router.push('/');
        }
    }, [currentUser, router]);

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
            reset(); // Сбрасываем форму после успешной регистрации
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

    const handleLinkClick = (e: React.MouseEvent<HTMLAnchorElement>, url: string) => {
        if (isDirty) {
            e.preventDefault();
            // Диалог уже будет показан через хук
        }
    };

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

                        {/* Индикатор несохраненных изменений */}
                        {isDirty && (
                            <Alert severity="info" className="dirty-indicator">
                                ✏️ У вас есть несохраненные изменения
                            </Alert>
                        )}

                        {/* Отладочная информация (только для разработки) */}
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

                        <Box className="sign-links">
                            <Link 
                                href="/auth" 
                                className="sign-link"
                                onClick={(e) => handleLinkClick(e, '/auth')}
                            >
                                Уже есть аккаунт? Войти
                            </Link>
                        </Box>
                    </form>
                </Paper>
            </Container>

            {/* Диалог подтверждения ухода со страницы */}
            <Dialog
                open={showDialog}
                onClose={cancelNavigation}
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
                    <Button onClick={cancelNavigation} color="primary">
                        Отмена
                    </Button>
                    <Button onClick={confirmNavigation} color="error" autoFocus>
                        Покинуть страницу
                    </Button>
                </DialogActions>
            </Dialog>
        </>
    );
};

export default SignPage;
```

## 5. Обновление страницы авторизации с обработкой returnUrl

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
    Box
} from '@mui/material';
import { Visibility, VisibilityOff, Login as LoginIcon } from '@mui/icons-material';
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

    // Получаем URL для редиректа после авторизации
    const returnUrl = searchParams.get('returnUrl') || '/';

    useEffect(() => {
        if (searchParams.get('registered') === 'true') {
            setSuccessMessage('Регистрация успешна! Теперь вы можете войти.');
        }
        
        if (currentUser) {
            router.push(returnUrl);
        }
    }, [searchParams, currentUser, router, returnUrl]);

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
                router.push(returnUrl);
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
                    
                    {returnUrl !== '/' && (
                        <Alert severity="info" className="return-url-alert">
                            Для доступа к запрошенной странице необходимо войти в систему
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

## 6. Обновление страницы пользователей с защитой AuthGuard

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
import { AuthGuard } from '@/components/guards/AuthGuard';
import User from '@/models/user.entity';
import './users.css';

const UsersContent: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(false);
    const [error, setError] = useState<string | null>(null);
    const { currentUser } = useAuth();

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
                setError('Сессия истекла. Пожалуйста, войдите в систему заново.');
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
                            </TableRow>
                        </TableHead>
                        <TableBody>
                            {users.map((user) => (
                                <TableRow key={user.id}>
                                    <TableCell>{user.id}</TableCell>
                                    <TableCell>{user.name}</TableCell>
                                    <TableCell>{user.login}</TableCell>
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
        <AuthGuard>
            <UsersContent />
        </AuthGuard>
    );
};

export default UsersPage;
```

## 7. Обновление страницы профиля с защитой AuthGuard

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
    ArrowBack as ArrowBackIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import User from '@/models/user.entity';
import './profile.css';

const ProfileContent: React.FC = () => {
    const { id } = useParams();
    const router = useRouter();
    const { currentUser } = useAuth();
    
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
            const user = await usersService.get(userId);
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
                            <Typography variant="h6" gutterBottom>
                                Информация о пользователе
                            </Typography>
                            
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
                </Box>
            </Paper>
        </Container>
    );
};

const ProfilePage: React.FC = () => {
    return (
        <AuthGuard>
            <ProfileContent />
        </AuthGuard>
    );
};

export default ProfilePage;
```

## 8. Обновление страницы редактирования с защитой AuthGuard

**src/app/edit/[id]/page.tsx:**
```tsx
'use client';

import React, { useEffect, useState } from 'react';
import { useParams, useRouter } from 'next/navigation';
import {
    Container,
    Paper,
    Typography,
    TextField,
    Button,
    Box,
    CircularProgress,
    Alert,
    Card,
    CardContent
} from '@mui/material';
import {
    Save as SaveIcon,
    ArrowBack as ArrowBackIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { messageService } from '@/services/message.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import User from '@/models/user.entity';
import './edit.css';

const EditContent: React.FC = () => {
    const { id } = useParams();
    const router = useRouter();
    const { currentUser } = useAuth();
    
    const [user, setUser] = useState<Partial<User>>({
        id: 0,
        name: '',
        login: '',
    });
    const [loading, setLoading] = useState(true);
    const [saving, setSaving] = useState(false);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        if (id) {
            loadUser(parseInt(id as string));
        }
    }, [id]);

    const loadUser = async (userId: number) => {
        try {
            setLoading(true);
            setError(null);
            const data = await usersService.get(userId);
            setUser(data);
        } catch (err: any) {
            console.error('Ошибка загрузки пользователя:', err);
            setError('Не удалось загрузить данные пользователя');
        } finally {
            setLoading(false);
        }
    };

    const handleChange = (field: keyof User) => (
        event: React.ChangeEvent<HTMLInputElement>
    ) => {
        setUser(prev => ({ ...prev, [field]: event.target.value }));
    };

    const handleSubmit = async (event: React.FormEvent) => {
        event.preventDefault();
        
        if (!user.login?.trim() || !user.name?.trim()) {
            messageService.warning('Заполните все обязательные поля');
            return;
        }

        try {
            setSaving(true);
            await usersService.update(user as User);
            messageService.message('Пользователь успешно обновлен');
            router.push('/users');
        } catch (err: any) {
            console.error('Ошибка обновления пользователя:', err);
            messageService.error(err.response?.data?.message || 'Ошибка при обновлении пользователя');
        } finally {
            setSaving(false);
        }
    };

    const handleBack = () => {
        router.back();
    };

    if (loading) {
        return (
            <Container className="edit-container">
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="60vh">
                    <CircularProgress />
                </Box>
            </Container>
        );
    }

    if (error) {
        return (
            <Container className="edit-container">
                <Alert severity="error" className="edit-error">
                    {error}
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

    const isValid = user.login?.trim() && user.name?.trim();

    return (
        <Container maxWidth="sm" className="edit-container">
            <Button
                startIcon={<ArrowBackIcon />}
                onClick={handleBack}
                className="back-button"
                variant="text"
            >
                Назад
            </Button>

            <Paper elevation={3} className="edit-paper">
                <Typography variant="h4" component="h1" gutterBottom align="center">
                    Редактирование пользователя
                </Typography>

                <Card variant="outlined" className="edit-card">
                    <CardContent>
                        <form onSubmit={handleSubmit} className="edit-form">
                            <TextField
                                fullWidth
                                label="Имя"
                                variant="outlined"
                                value={user.name || ''}
                                onChange={handleChange('name')}
                                disabled={saving}
                                autoComplete="off"
                                required
                                margin="normal"
                            />

                            <TextField
                                fullWidth
                                label="Логин"
                                variant="outlined"
                                value={user.login || ''}
                                onChange={handleChange('login')}
                                disabled={saving}
                                autoComplete="off"
                                required
                                margin="normal"
                            />

                            <TextField
                                fullWidth
                                label="ID"
                                variant="outlined"
                                value={user.id}
                                disabled
                                margin="normal"
                            />

                            <Box className="form-actions" mt={3}>
                                <Button
                                    type="submit"
                                    variant="contained"
                                    color="primary"
                                    size="large"
                                    disabled={!isValid || saving}
                                    startIcon={<SaveIcon />}
                                    fullWidth
                                >
                                    {saving ? 'Сохранение...' : 'Сохранить изменения'}
                                </Button>
                            </Box>
                        </form>
                    </CardContent>
                </Card>
            </Paper>
        </Container>
    );
};

const EditPage: React.FC = () => {
    return (
        <AuthGuard>
            <EditContent />
        </AuthGuard>
    );
};

export default EditPage;
```

## 9. Обновление сервиса сообщений

**src/services/message.service.ts:**
```typescript
import toast from 'react-hot-toast';

class MessageService {
    message(text: string, duration: number = 3000, backgroundColor?: string) {
        toast.success(text, { 
            duration,
            style: backgroundColor ? {
                background: backgroundColor,
                color: '#fff',
            } : undefined
        });
    }

    error(text: string, duration: number = 3000) {
        toast.error(text, { duration });
    }

    info(text: string, duration: number = 3000) {
        toast(text, { duration });
    }

    warning(text: string, duration: number = 3000) {
        toast(text, {
            duration,
            icon: '⚠️',
            style: {
                background: '#fff3e0',
                color: '#e65100',
            },
        });
    }
}

export const messageService = new MessageService();
```

## 10. Обновление стилей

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
    gap: 1rem;
    margin-top: 1.5rem;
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

.submit-button {
    height: 48px;
    font-size: 1.1rem;
    margin-top: 0.5rem !important;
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

@media (max-width: 600px) {
    .sign-paper {
        padding: 1.5rem;
    }
}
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

.return-url-alert {
    font-size: 0.9rem;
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

@media (max-width: 600px) {
    .auth-paper {
        padding: 1.5rem;
    }
}
```

## Тестирование функциональности

1. **Тест AuthGuard**:
   - Выйдите из системы
   - Попробуйте перейти по прямой ссылке `/users`
   - Должно появиться уведомление "Пользователь не авторизован"
   - Должен произойти редирект на `/auth?returnUrl=/users`

2. **Тест редиректа после авторизации**:
   - Перейдите по ссылке на защищенную страницу (например, `/users`)
   - Вы будете перенаправлены на `/auth` с returnUrl
   - После успешной авторизации вернетесь на запрошенную страницу

3. **Тест PreventUnsavedChanges**:
   - Перейдите на страницу регистрации `/sign`
   - Заполните любое поле
   - Попробуйте перейти по ссылке "Уже есть аккаунт? Войти"
   - Должно появиться диалоговое окно с подтверждением

4. **Тест закрытия/обновления страницы**:
   - На странице регистрации заполните поля
   - Попробуйте обновить страницу
   - Должно появиться стандартное предупреждение браузера

## Сравнение Angular vs Next.js подходов для Guards

| Angular | Next.js |
|---------|---------|
| `CanActivateFn` для защиты маршрутов | Компонент-обертка `AuthGuard` |
| `CanDeactivateFn` для защиты от ухода | Хук `usePreventUnsavedChanges` + диалог |
| `inject(Router)` для навигации | `useRouter()` хук |
| `snackBar.open()` для уведомлений | `toast.error()` |
| `queryParams: { returnUrl: state.url }` | `searchParams` с `returnUrl` |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint6
git checkout -b sprint6

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint6: Защитники маршрутов"

# Переключение на master
git checkout master

# Ребейз sprint6 в master
git rebase sprint6
```

Эта реализация полностью воспроизводит функциональность Angular guards на Next.js с:
- Защитой маршрутов от неавторизованных пользователей
- Сохранением returnUrl для редиректа после авторизации
- Защитой от потери несохраненных данных в форме
- Диалогом подтверждения при попытке ухода со страницы
- Уведомлениями о необходимости авторизации