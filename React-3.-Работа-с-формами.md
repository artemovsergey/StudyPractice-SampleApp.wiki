В React для валидации форм мы будем использовать **React Hook Form** с интеграцией Material UI. Это наиболее популярный и мощный подход.

## Установка необходимых пакетов

```bash
npm install react-hook-form @hookform/resolvers yup
# или для использования с Material UI
npm install @mui/lab
```

## 1. Создание пользовательского валидатора

**src/validators/customValidators.ts:**
```typescript
// Синхронный валидатор для проверки логина (аналог loginForbiddenValidator из Angular)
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
```

## 2. Создание формы регистрации с валидацией

**src/pages/Sign.tsx:**
```tsx
import React, { useState } from 'react';
import { useForm, Controller } from 'react-hook-form';
import { useNavigate } from 'react-router-dom';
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
import { useAuth } from '../contexts/AuthContext';
import toast from 'react-hot-toast';
import { createLoginForbiddenValidator } from '../validators/customValidators';
import './Sign.css';

interface SignFormData {
    login: string;
    password: string;
    name: string;
}

const Sign: React.FC = () => {
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const { register: registerUser } = useAuth();
    const navigate = useNavigate();

    // Инициализация react-hook-form
    const {
        control,
        handleSubmit,
        watch,
        formState: { errors, isValid, isDirty, touchedFields },
        setError
    } = useForm<SignFormData>({
        mode: 'onChange', // Валидация при изменениях
        defaultValues: {
            login: '',
            password: '',
            name: ''
        }
    });

    // Наблюдаем за значениями полей
    const loginValue = watch('login');

    // Создаем валидатор для логина
    const loginForbiddenValidator = createLoginForbiddenValidator();

    // Валидация логина (синхронная)
    const validateLogin = (value: string) => {
        if (!value) {
            return 'Логин обязателен';
        }
        const forbiddenError = loginForbiddenValidator(value);
        if (forbiddenError) {
            return forbiddenError;
        }
        return undefined;
    };

    // Валидация пароля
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

    // Отладочная информация (аналог из Angular)
    const debugInfo = () => {
        console.log('Form values:', watch());
        console.log('Form errors:', errors);
        console.log('Form isValid:', isValid);
        console.log('Form isDirty:', isDirty);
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
                    {/* Поле Name (необязательное) */}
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
                    
                    {/* Поле Login с валидацией */}
                    <Controller
                        name="login"
                        control={control}
                        rules={{ 
                            validate: validateLogin
                        }}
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

                    {/* Сообщение о недопустимом логине (аналог checkConfirmLogin) */}
                    {loginValue === 'admin' && touchedFields.login && (
                        <Alert severity="error" className="validation-alert">
                            Недопустимый логин пользователя!
                        </Alert>
                    )}
                    
                    {/* Поле Password с валидацией */}
                    <Controller
                        name="password"
                        control={control}
                        rules={{ 
                            validate: validatePassword
                        }}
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

                    {/* Отладочная информация (только для разработки) */}
                    {process.env.NODE_ENV === 'development' && !isValid && (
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

                    <Button
                        fullWidth
                        variant="text"
                        onClick={() => navigate('/auth')}
                        disabled={loading}
                    >
                        Уже есть аккаунт? Войти
                    </Button>
                </form>
            </Paper>
        </Container>
    );
};

export default Sign;
```

## 3. Обновленные стили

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

/* Стили для сообщений об ошибках */
.MuiFormHelperText-root.Mui-error {
    color: #f44336;
    font-size: 0.75rem;
    margin-top: 3px;
}
```

## 4. Улучшенная версия Auth компонента с валидацией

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
    Alert
} from '@mui/material';
import { Visibility, VisibilityOff, Login as LoginIcon } from '@mui/icons-material';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate } from 'react-router-dom';
import toast from 'react-hot-toast';
import './Auth.css';

interface AuthFormData {
    login: string;
    password: string;
}

const Auth: React.FC = () => {
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const [loginError, setLoginError] = useState<string | null>(null);
    const { login } = useAuth();
    const navigate = useNavigate();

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
                toast.success('Успешная авторизация!');
                navigate('/');
            }
        } catch (error: any) {
            const message = error.response?.data?.message || 'Неверный логин или пароль';
            setLoginError(message);
            toast.error(message);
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

## 5. Асинхронный валидатор (Задание со звездочкой)

Для асинхронной валидации создадим сервис и используем асинхронную валидацию React Hook Form.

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

**src/pages/SignWithAsyncValidation.tsx:**
```tsx
import React, { useState } from 'react';
import { useForm, Controller } from 'react-hook-form';
import { useNavigate } from 'react-router-dom';
import {
    Container,
    Paper,
    Typography,
    TextField,
    Button,
    IconButton,
    InputAdornment,
    Alert,
    CircularProgress
} from '@mui/material';
import { Visibility, VisibilityOff, PersonAdd } from '@mui/icons-material';
import { useAuth } from '../contexts/AuthContext';
import { validationService } from '../services/validation.service';
import toast from 'react-hot-toast';
import debounce from 'lodash/debounce';
import './Sign.css';

interface SignFormData {
    login: string;
    password: string;
    name: string;
}

const SignWithAsyncValidation: React.FC = () => {
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const [checkingLogin, setCheckingLogin] = useState(false);
    const { register: registerUser } = useAuth();
    const navigate = useNavigate();

    const {
        control,
        handleSubmit,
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
                                label="Login"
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

                    {value === 'admin' && (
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

                    <Button
                        fullWidth
                        variant="text"
                        onClick={() => navigate('/auth')}
                        disabled={loading}
                    >
                        Уже есть аккаунт? Войти
                    </Button>
                </form>
            </Paper>
        </Container>
    );
};

export default SignWithAsyncValidation;
```

## Установка дополнительных зависимостей

```bash
npm install lodash
npm install --save-dev @types/lodash
```

## Сравнение Angular vs React подходов для валидации

| Angular | React |
|---------|-------|
| `FormGroup`, `FormControl` | `react-hook-form` с `useForm` |
| Встроенные валидаторы (`Validators.required`) | Кастомные функции валидации |
| Пользовательские валидаторы (`ValidatorFn`) | Функции валидации в `rules.validate` |
| Асинхронные валидаторы | Асинхронные функции с `setError` |
| `[(ngModel)]` для привязки | `Controller` из react-hook-form |
| `signForm.hasError()` | `!!errors.fieldName` |
| `signForm.touched` | `touchedFields` |
| `signForm.value \| json` | `JSON.stringify(watch())` |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint6
git switch -c sprint6

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint6: Валидация на фронтенде"

# Переключение на master
git switch master

# Ребейз sprint6 в master
git rebase sprint6
```

Эта реализация полностью повторяет функциональность Angular с валидацией форм, включая пользовательские валидаторы, отображение ошибок и отладочную информацию.