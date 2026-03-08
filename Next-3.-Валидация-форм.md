В этом спринте мы добавим валидацию форм с использованием React Hook Form и кастомные валидаторы.

## 1. Установка необходимых пакетов

```bash
npm install react-hook-form @hookform/resolvers yup
# или для использования с Zod
npm install zod @hookform/resolvers
```

## 2. Создание кастомных валидаторов

**src/validators/customValidators.ts:**
```typescript
// Валидатор для проверки логина (запрет на admin)
export const validateLoginNotAdmin = (login: string): boolean => {
    return login === 'admin';
};

// Функция для создания валидатора с сообщением
export const createLoginForbiddenValidator = () => {
    return (value: string) => {
        if (value === 'admin') {
            return 'Недопустимый логин пользователя!';
        }
        return undefined;
    };
};

// Кастомный валидатор для имени
export const nameValidator = (nameRe: RegExp) => {
    return (value: string) => {
        const forbidden = nameRe.test(value);
        return forbidden ? { forbiddenName: { value } } : null;
    };
};

// Валидатор для проверки длины пароля
export const passwordLengthValidator = () => {
    return (value: string) => {
        if (value === "123") {
            return { simplePassword: true };
        }
        return null;
    };
};
```

## 3. Обновление страницы регистрации с валидацией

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
    Box,
    FormHelperText
} from '@mui/material';
import { Visibility, VisibilityOff, PersonAdd } from '@mui/icons-material';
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
    const { register: registerUser } = useAuth();
    const router = useRouter();

    // Инициализация react-hook-form
    const {
        control,
        handleSubmit,
        watch,
        formState: { errors, isValid, isDirty, touchedFields },
        setError,
        clearErrors
    } = useForm<SignFormData>({
        mode: 'onChange', // Валидация при изменениях
        defaultValues: {
            login: '',
            password: '',
            name: ''
        }
    });

    const loginValue = watch('login');
    const loginForbiddenValidator = createLoginForbiddenValidator();

    // Синхронные валидаторы
    const validateLogin = (value: string) => {
        if (!value) {
            return 'Логин обязателен';
        }
        if (value.length < 3) {
            return 'Логин должен содержать минимум 3 символа';
        }
        const forbiddenError = loginForbiddenValidator(value);
        if (forbiddenError) {
            return forbiddenError;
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
        if (value.length < 3) {
            return 'Минимум 3 символа';
        }
        if (value === "123") {
            return 'Слишком простой пароль';
        }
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
                // Устанавливаем ошибки для соответствующих полей
                if (errors.Login) {
                    setError('login', { 
                        type: 'manual', 
                        message: errors.Login[0] 
                    });
                }
                if (errors.Password) {
                    setError('password', { 
                        type: 'manual', 
                        message: errors.Password[0] 
                    });
                }
                if (errors.Name) {
                    setError('name', { 
                        type: 'manual', 
                        message: errors.Name[0] 
                    });
                }
                setServerError('Проверьте правильность заполнения полей');
            } else {
                setServerError(err.response?.data?.message || 'Ошибка регистрации');
            }
        } finally {
            setLoading(false);
        }
    };

    // Отладочная информация (аналог из Angular)
    const debugInfo = () => {
        console.log('Form values:', watch());
        console.log('Form errors:', errors);
        console.log('Form isValid:', isValid);
        console.log('Form isDirty:', isDirty);
        console.log('Login check:', loginValue === 'admin');
    };

    return (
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

                    {/* Сообщение о недопустимом логине (аналог checkConfirmLogin) */}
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

                    {/* Подписи ошибок под полями */}
                    <Box className="error-summary">
                        {isDirty && !isValid && (
                            <FormHelperText error>
                                Форма содержит ошибки. Пожалуйста, исправьте их.
                            </FormHelperText>
                        )}
                    </Box>

                    {/* Отладочная информация (только для разработки) */}
                    {process.env.NODE_ENV === 'development' && (
                        <Box className="debug-info">
                            <Typography variant="caption" color="textSecondary">
                                Значение формы: {JSON.stringify(watch())}
                            </Typography>
                            <Typography variant="caption" color="textSecondary">
                                Статус формы: {isValid ? 'VALID' : 'INVALID'}
                            </Typography>
                            <Typography variant="caption" color="textSecondary">
                                Проверка логина: {loginValue === 'admin' ? 'true' : 'false'}
                            </Typography>
                            {Object.keys(errors).length > 0 && (
                                <Typography variant="caption" color="error">
                                    Ошибки: {JSON.stringify(errors)}
                                </Typography>
                            )}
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

## 4. Обновление страницы авторизации с валидацией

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
    const { login } = useAuth();
    const router = useRouter();
    const searchParams = useSearchParams();

    useEffect(() => {
        // Проверяем, пришли ли с регистрации
        if (searchParams.get('registered') === 'true') {
            setSuccessMessage('Регистрация успешна! Теперь вы можете войти.');
        }
    }, [searchParams]);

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

## 5. Создание асинхронного валидатора (задание со звездочкой)

**src/services/validation.service.ts:**
```typescript
import api from './axios.config';

class ValidationService {
    async checkLoginUnique(login: string): Promise<boolean> {
        try {
            const response = await api.get(`/Users/check-login?login=${login}`);
            return response.data.isUnique;
        } catch (error) {
            console.error('Error checking login uniqueness:', error);
            return false;
        }
    }
}

export const validationService = new ValidationService();
```

**src/app/sign/async/page.tsx (расширенная версия с асинхронной валидацией):**
```tsx
'use client';

import React, { useState } from 'react';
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
    Box,
    CircularProgress
} from '@mui/material';
import { Visibility, VisibilityOff, PersonAdd } from '@mui/icons-material';
import { useAuth } from '@/contexts/AuthContext';
import { validationService } from '@/services/validation.service';
import { createLoginForbiddenValidator } from '@/validators/customValidators';
import debounce from 'lodash/debounce';
import './sign.css';

interface SignFormData {
    login: string;
    password: string;
    name: string;
}

const SignWithAsyncValidationPage: React.FC = () => {
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const [checkingLogin, setCheckingLogin] = useState(false);
    const [serverError, setServerError] = useState<string | null>(null);
    const { register: registerUser } = useAuth();
    const router = useRouter();

    const {
        control,
        handleSubmit,
        watch,
        formState: { errors, isValid },
        setError,
        clearErrors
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

    // Асинхронная проверка логина с debounce
    const checkLoginUniqueness = debounce(async (login: string) => {
        if (!login || login.length < 3) return;
        
        setCheckingLogin(true);
        try {
            const isUnique = await validationService.checkLoginUnique(login);
            if (!isUnique) {
                setError('login', {
                    type: 'manual',
                    message: 'Этот логин уже занят'
                });
            } else {
                clearErrors('login');
            }
        } catch (error) {
            console.error('Validation error:', error);
        } finally {
            setCheckingLogin(false);
        }
    }, 500);

    const validateLogin = (value: string) => {
        if (!value) {
            return 'Логин обязателен';
        }
        if (value === 'admin') {
            return 'Недопустимый логин пользователя!';
        }
        if (value.length < 3) {
            return 'Логин должен содержать минимум 3 символа';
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
        if (value.length < 3) {
            return 'Минимум 3 символа';
        }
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
                    setError('login', { 
                        type: 'manual', 
                        message: errors.Login[0] 
                    });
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
                        render={({ field: { onChange, value, ...field } }) => (
                            <TextField
                                {...field}
                                fullWidth
                                label="Логин"
                                variant="outlined"
                                value={value}
                                onChange={(e) => {
                                    onChange(e);
                                    checkLoginUniqueness(e.target.value);
                                }}
                                disabled={loading}
                                autoComplete="off"
                                error={!!errors.login}
                                helperText={errors.login?.message}
                                required
                                InputProps={{
                                    endAdornment: checkingLogin && (
                                        <InputAdornment position="end">
                                            <CircularProgress size={20} />
                                        </InputAdornment>
                                    )
                                }}
                            />
                        )}
                    />

                    {loginValue === 'admin' && (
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
                        disabled={!isValid || loading || checkingLogin}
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

export default SignWithAsyncValidationPage;
```

## 6. Обновление стилей для форм с валидацией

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

.error-summary {
    margin: 0.5rem 0;
    text-align: center;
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

/* Стили для сообщений об ошибках */
.MuiFormHelperText-root.Mui-error {
    color: #f44336;
    font-size: 0.75rem;
    margin-top: 3px;
}

/* Стиль для disabled кнопки */
button[disabled] {
    background-color: #b7b7b7 !important;
    color: rgba(0, 0, 0, 0.26) !important;
    cursor: not-allowed !important;
}

/* Адаптивность */
@media (max-width: 600px) {
    .sign-paper {
        padding: 1.5rem;
    }
    
    .debug-info {
        font-size: 0.7rem;
    }
}
```

## 7. Установка дополнительных зависимостей для асинхронной валидации

```bash
npm install lodash
npm install --save-dev @types/lodash
```

## 8. Добавление маршрута для асинхронной валидации (опционально)

**src/app/sign/async/page.tsx** - уже создан выше

## 9. Обновление корневого макета для поддержки query параметров

**src/app/layout.tsx** (уже должен работать с searchParams через useSearchParams)

## Тестирование функциональности

1. **Синхронная валидация**:
   - Оставьте поля пустыми - увидите сообщения об ошибках
   - Введите "admin" в поле логина - появится предупреждение
   - Введите пароль длиннее 8 символов - появится ошибка

2. **Асинхронная валидация** (для расширенной версии):
   - Введите логин - появится индикатор загрузки
   - Если логин уже занят, появится сообщение об ошибке

3. **Отладочная информация**:
   - В режиме разработки отображается блок с отладочной информацией
   - Показывает статус формы, значения и ошибки

## Сравнение Angular vs Next.js подходов для валидации

| Angular | Next.js |
|---------|---------|
| `FormGroup`, `FormControl` | `react-hook-form` с `useForm` |
| Встроенные валидаторы | Кастомные функции валидации |
| `Validators.required` | `rules.validate` + проверка на пустоту |
| Пользовательские валидаторы | Функции валидации |
| Асинхронные валидаторы | Асинхронные функции с debounce |
| `signForm.hasError()` | `!!errors.fieldName` |
| `signForm.touched` | `touchedFields` |
| `signForm.value \| json` | `JSON.stringify(watch())` |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint3
git checkout -b sprint3

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint3: Валидация форм на фронтенде"

# Переключение на master
git checkout master

# Ребейз sprint3 в master
git rebase sprint3
```

Эта реализация полностью воспроизводит функциональность Angular с валидацией форм на Next.js, включая:
- Синхронную валидацию полей
- Кастомные валидаторы (запрет на логин "admin")
- Валидацию длины пароля
- Отображение ошибок под полями
- Отладочную информацию
- Асинхронную валидацию (задание со звездочкой)