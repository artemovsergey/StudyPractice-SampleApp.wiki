# Sprint 3 (Валидация форм)

Добавляем валидацию форм с кастомными валидаторами и обратной связью.

## 1. Утилиты для валидации (src/utils/validators.ts)

```typescript
// Запрет на логин admin
export const validateLoginNotAdmin = (value: string) => {
  if (value === 'admin') {
    return 'Недопустимый логин пользователя';
  }
  return undefined;
};

// Проверка длины пароля
export const validatePassword = (value: string) => {
  if (!value) return 'Пароль обязателен';
  if (value.length < 3) return 'Минимум 3 символа';
  if (value.length > 8) return 'Максимум 8 символов';
  if (value === '123') return 'Слишком простой пароль';
  return undefined;
};

// Проверка логина
export const validateLogin = (value: string) => {
  if (!value) return 'Логин обязателен';
  if (value.length < 3) return 'Минимум 3 символа';
  if (value === 'admin') return 'Недопустимый логин пользователя';
  return undefined;
};

// Проверка имени
export const validateName = (value: string) => {
  if (value && value.length < 2) return 'Минимум 2 символа';
  return undefined;
};
```

## 2. Компонент FormInput (src/components/FormInput.tsx)

```typescript
import React, { useState } from 'react';
import { TextField, InputAdornment, IconButton } from '@mui/material';
import { Eye, EyeOff } from 'lucide-react';

type FormInputProps = {
  label: string;
  name: string;
  type?: string;
  value: string;
  onChange: (e: React.ChangeEvent<HTMLInputElement>) => void;
  onBlur?: () => void;
  error?: string;
  touched?: boolean;
  required?: boolean;
  disabled?: boolean;
};

export const FormInput = ({
  label,
  name,
  type = 'text',
  value,
  onChange,
  onBlur,
  error,
  touched,
  required,
  disabled,
}: FormInputProps) => {
  const [showPassword, setShowPassword] = useState(false);
  const isPassword = type === 'password';

  const fieldType = isPassword ? (showPassword ? 'text' : 'password') : type;

  const endAdornment = isPassword ? (
    <InputAdornment position="end">
      <IconButton onClick={() => setShowPassword(!showPassword)} edge="end">
        {showPassword ? <EyeOff size={20} /> : <Eye size={20} />}
      </IconButton>
    </InputAdornment>
  ) : null;

  return (
    <TextField
      fullWidth
      label={label}
      name={name}
      type={fieldType}
      value={value}
      onChange={onChange}
      onBlur={onBlur}
      error={touched && !!error}
      helperText={touched && error}
      required={required}
      disabled={disabled}
      InputProps={endAdornment ? { endAdornment } : undefined}
    />
  );
};
```

## 3. Компонент PasswordStrength (src/components/PasswordStrength.tsx)

```typescript
import React from 'react';
import { Box, LinearProgress, Typography } from '@mui/material';

type PasswordStrengthProps = {
  password: string;
};

export const PasswordStrength = ({ password }: PasswordStrengthProps) => {
  const getStrength = () => {
    if (!password) return 0;
    if (password.length < 4) return 25;
    if (password.length < 6) return 50;
    if (password.length < 8) return 75;
    return 100;
  };

  const getColor = () => {
    if (!password) return 'primary';
    if (password.length < 4) return 'error';
    if (password.length < 6) return 'warning';
    return 'success';
  };

  const getLabel = () => {
    if (!password) return '';
    if (password.length < 4) return 'Слабый';
    if (password.length < 6) return 'Средний';
    if (password.length < 8) return 'Хороший';
    return 'Отличный';
  };

  const strength = getStrength();
  const color = getColor();
  const label = getLabel();

  if (!password) return null;

  return (
    <Box sx={{ mt: 1 }}>
      <Box display="flex" justifyContent="space-between" alignItems="center">
        <Typography variant="caption" color="text.secondary">
          Сложность пароля:
        </Typography>
        <Typography variant="caption" color={`${color}.main`}>
          {label}
        </Typography>
      </Box>
      <LinearProgress
        variant="determinate"
        value={strength}
        color={color}
        sx={{ mt: 0.5, height: 4, borderRadius: 2 }}
      />
    </Box>
  );
};
```

## 4. Компонент FormDebug (src/components/FormDebug.tsx)

```typescript
import React from 'react';
import { Paper, Typography, Box, Chip } from '@mui/material';

type FormDebugProps = {
  values: any;
  errors: any;
  touched: any;
  isValid: boolean;
  isDirty: boolean;
};

export const FormDebug = ({ values, errors, touched, isValid, isDirty }: FormDebugProps) => {
  if (import.meta.env.PROD) return null;

  return (
    <Paper variant="outlined" sx={{ p: 2, mt: 3, bgcolor: '#f5f5f5' }}>
      <Typography variant="subtitle2" gutterBottom>
        Отладка формы
      </Typography>

      <Box sx={{ display: 'flex', gap: 1, mb: 2 }}>
        <Chip 
          label={`Статус: ${isValid ? '✅ Валидна' : '❌ Невалидна'}`} 
          size="small"
          color={isValid ? 'success' : 'error'}
        />
        <Chip 
          label={`Изменена: ${isDirty ? '✅ Да' : '❌ Нет'}`} 
          size="small"
        />
      </Box>

      <Box sx={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: 2 }}>
        <Box>
          <Typography variant="caption" display="block" color="text.secondary" gutterBottom>
            Значения:
          </Typography>
          <pre style={{ fontSize: 12, margin: 0 }}>
            {JSON.stringify(values, null, 2)}
          </pre>
        </Box>

        <Box>
          <Typography variant="caption" display="block" color="text.secondary" gutterBottom>
            Ошибки:
          </Typography>
          <pre style={{ fontSize: 12, margin: 0, color: '#d32f2f' }}>
            {JSON.stringify(errors, null, 2)}
          </pre>
        </Box>

        <Box>
          <Typography variant="caption" display="block" color="text.secondary" gutterBottom>
            Touched:
          </Typography>
          <pre style={{ fontSize: 12, margin: 0 }}>
            {JSON.stringify(touched, null, 2)}
          </pre>
        </Box>
      </Box>
    </Paper>
  );
};
```

## 5. Обновляем компонент RegisterForm (src/components/RegisterForm.tsx)

```typescript
import React, { useState, useEffect } from 'react';
import { useForm } from 'react-hook-form';
import { Box, Button, Alert } from '@mui/material';
import { UserPlus } from 'lucide-react';
import { useAuth } from '../contexts/AuthContext';
import { FormInput } from './FormInput';
import { PasswordStrength } from './PasswordStrength';
import { FormDebug } from './FormDebug';
import { validateLogin, validatePassword, validateName } from '../utils/validators';

type FormData = {
  login: string;
  password: string;
  name: string;
};

export const RegisterForm = ({ onSuccess }: { onSuccess?: () => void }) => {
  const { register: registerUser } = useAuth();
  const [loading, setLoading] = useState(false);
  const [serverError, setServerError] = useState('');
  const [showDebug, setShowDebug] = useState(import.meta.env.DEV);
  
  const { register, handleSubmit, watch, formState, setError, clearErrors } = useForm<FormData>({
    mode: 'onChange',
    defaultValues: {
      login: '',
      password: '',
      name: '',
    },
  });

  const { errors, touchedFields, isValid, isDirty } = formState;
  const loginValue = watch('login');
  const passwordValue = watch('password');

  // Очищаем ошибку для логина при изменении
  useEffect(() => {
    if (loginValue !== 'admin') {
      clearErrors('login');
    }
  }, [loginValue, clearErrors]);

  const onSubmit = async (data: FormData) => {
    try {
      setLoading(true);
      setServerError('');
      await registerUser(data);
      onSuccess?.();
    } catch (err: any) {
      const errors = err.response?.data?.errors;
      if (errors) {
        if (errors.Login) {
          setError('login', { type: 'manual', message: errors.Login[0] });
        }
        if (errors.Password) {
          setError('password', { type: 'manual', message: errors.Password[0] });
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
    <form onSubmit={handleSubmit(onSubmit)}>
      <Box sx={{ display: 'flex', flexDirection: 'column', gap: 2 }}>
        {serverError && <Alert severity="error">{serverError}</Alert>}

        {/* Имя */}
        <FormInput
          label="Имя"
          name="name"
          value={watch('name')}
          onChange={register('name', { validate: validateName }).onChange}
          onBlur={register('name').onBlur}
          error={errors.name?.message}
          touched={touchedFields.name}
          disabled={loading}
        />

        {/* Логин */}
        <FormInput
          label="Логин"
          name="login"
          value={loginValue}
          onChange={register('login', { validate: validateLogin }).onChange}
          onBlur={register('login').onBlur}
          error={errors.login?.message}
          touched={touchedFields.login}
          required
          disabled={loading}
        />

        {/* Предупреждение для admin */}
        {loginValue === 'admin' && touchedFields.login && !errors.login && (
          <Alert severity="warning" sx={{ mt: -1 }}>
            Недопустимый логин пользователя!
          </Alert>
        )}

        {/* Пароль */}
        <FormInput
          label="Пароль"
          name="password"
          type="password"
          value={passwordValue}
          onChange={register('password', { validate: validatePassword }).onChange}
          onBlur={register('password').onBlur}
          error={errors.password?.message}
          touched={touchedFields.password}
          required
          disabled={loading}
        />

        {/* Индикатор сложности пароля */}
        <PasswordStrength password={passwordValue} />

        {/* Индикатор несохраненных изменений */}
        {isDirty && (
          <Alert severity="info" sx={{ mt: 1 }}>
            ✏️ У вас есть несохраненные изменения
          </Alert>
        )}

        <Button
          type="submit"
          variant="contained"
          startIcon={<UserPlus size={20} />}
          disabled={!isValid || loading}
          sx={{ mt: 1 }}
        >
          {loading ? 'Регистрация...' : 'Зарегистрироваться'}
        </Button>

        {/* Кнопка отладки (только для разработки) */}
        {import.meta.env.DEV && (
          <Button variant="text" size="small" onClick={() => setShowDebug(!showDebug)}>
            {showDebug ? 'Скрыть отладку' : 'Показать отладку'}
          </Button>
        )}

        {/* Отладочная информация */}
        {showDebug && (
          <FormDebug
            values={watch()}
            errors={errors}
            touched={touchedFields}
            isValid={isValid}
            isDirty={isDirty}
          />
        )}
      </Box>
    </form>
  );
};
```

## 6. Обновляем компонент LoginForm (src/components/LoginForm.tsx)

```typescript
import React, { useState } from 'react';
import { useForm } from 'react-hook-form';
import { Box, Button, Alert } from '@mui/material';
import { LogIn } from 'lucide-react';
import { useAuth } from '../contexts/AuthContext';
import { FormInput } from './FormInput';

type FormData = {
  login: string;
  password: string;
};

export const LoginForm = ({ onSuccess }: { onSuccess?: () => void }) => {
  const { login } = useAuth();
  const [showPassword, setShowPassword] = useState(false);
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  
  const { register, handleSubmit, formState: { errors, touchedFields, isValid } } = useForm<FormData>({
    mode: 'onChange',
  });

  const validateLogin = (value: string) => {
    if (!value) return 'Логин обязателен';
    return undefined;
  };

  const validatePassword = (value: string) => {
    if (!value) return 'Пароль обязателен';
    if (value.length < 3) return 'Минимум 3 символа';
    return undefined;
  };

  const onSubmit = async (data: FormData) => {
    try {
      setLoading(true);
      setError('');
      await login(data.login, data.password);
      onSuccess?.();
    } catch (err: any) {
      setError(err.response?.data?.message || 'Ошибка входа');
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Box sx={{ display: 'flex', flexDirection: 'column', gap: 2 }}>
        {error && <Alert severity="error">{error}</Alert>}

        <FormInput
          label="Логин"
          name="login"
          value={watch('login')}
          onChange={register('login', { validate: validateLogin }).onChange}
          onBlur={register('login').onBlur}
          error={errors.login?.message}
          touched={touchedFields.login}
          required
          disabled={loading}
        />

        <FormInput
          label="Пароль"
          name="password"
          type="password"
          value={watch('password')}
          onChange={register('password', { validate: validatePassword }).onChange}
          onBlur={register('password').onBlur}
          error={errors.password?.message}
          touched={touchedFields.password}
          required
          disabled={loading}
        />

        <Button
          type="submit"
          variant="contained"
          startIcon={<LogIn size={20} />}
          disabled={!isValid || loading}
        >
          {loading ? 'Вход...' : 'Войти'}
        </Button>
      </Box>
    </form>
  );
};

// Нужно добавить watch из react-hook-form
import { useWatch } from 'react-hook-form';

const watch = (name: string) => {
  return useWatch({ name });
};
```

## 7. Добавляем асинхронный валидатор (задание со звездочкой)

**src/api/validation.ts:**
```typescript
import axios from 'axios';

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:5071/api/v1';

export const checkLoginUnique = async (login: string) => {
  try {
    const response = await axios.get(`${API_URL}/Users/check-login?login=${login}`);
    return response.data.isUnique;
  } catch (error) {
    console.error('Error checking login uniqueness:', error);
    return false;
  }
};
```

**src/hooks/useDebounce.ts:**
```typescript
import { useState, useEffect } from 'react';

export const useDebounce = <T>(value: T, delay: number): T => {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
};
```

**Обновляем RegisterForm с асинхронной валидацией:**
```typescript
// Добавить импорты
import { checkLoginUnique } from '../api/validation';
import { useDebounce } from '../hooks/useDebounce';
import { CircularProgress } from '@mui/material';

// Внутри компонента RegisterForm добавить:
const [checkingLogin, setCheckingLogin] = useState(false);
const debouncedLogin = useDebounce(loginValue, 500);

useEffect(() => {
  const checkLogin = async () => {
    if (!debouncedLogin || debouncedLogin.length < 3 || debouncedLogin === 'admin') return;
    
    setCheckingLogin(true);
    try {
      const isUnique = await checkLoginUnique(debouncedLogin);
      if (!isUnique) {
        setError('login', { type: 'manual', message: 'Этот логин уже занят' });
      } else {
        clearErrors('login');
      }
    } catch (error) {
      console.error('Error checking login:', error);
    } finally {
      setCheckingLogin(false);
    }
  };

  checkLogin();
}, [debouncedLogin, setError, clearErrors]);

// Добавить индикатор загрузки в поле логина:
<FormInput
  label="Логин"
  name="login"
  value={loginValue}
  onChange={register('login', { validate: validateLogin }).onChange}
  onBlur={register('login').onBlur}
  error={errors.login?.message}
  touched={touchedFields.login}
  required
  disabled={loading}
  endAdornment={checkingLogin && <CircularProgress size={20} />}
/>
```

## 8. Обновляем страницу регистрации (src/pages/RegisterPage.tsx)

```typescript
import React from 'react';
import { Container, Paper, Typography, Box, Alert } from '@mui/material';
import { useNavigate, useLocation } from 'react-router-dom';
import { RegisterForm } from '../components/RegisterForm';
import { UserPlus } from 'lucide-react';

export const RegisterPage = () => {
  const navigate = useNavigate();
  const location = useLocation();
  const success = location.state?.success;

  return (
    <Container maxWidth="sm" sx={{ py: 4 }}>
      <Paper sx={{ p: 4 }}>
        <Box display="flex" flexDirection="column" alignItems="center" mb={3}>
          <UserPlus size={48} color="#3f51b5" />
          <Typography variant="h4" sx={{ mt: 2 }}>Регистрация</Typography>
        </Box>

        {success && (
          <Alert severity="success" sx={{ mb: 2 }}>
            Регистрация успешна! Теперь вы можете войти.
          </Alert>
        )}

        <RegisterForm onSuccess={() => navigate('/login', { state: { registered: true } })} />

        <Box textAlign="center" mt={2}>
          <Typography variant="body2">
            Уже есть аккаунт?{' '}
            <Button color="primary" onClick={() => navigate('/login')}>
              Войти
            </Button>
          </Typography>
        </Box>
      </Paper>
    </Container>
  );
};
```

## 9. Обновляем страницу входа (src/pages/LoginPage.tsx)

```typescript
import React, { useEffect } from 'react';
import { Container, Paper, Typography, Box, Alert } from '@mui/material';
import { useNavigate, useLocation } from 'react-router-dom';
import { LoginForm } from '../components/LoginForm';
import { Lock } from 'lucide-react';

export const LoginPage = () => {
  const navigate = useNavigate();
  const location = useLocation();
  const registered = location.state?.registered;

  useEffect(() => {
    // Очищаем state после показа сообщения
    if (registered) {
      window.history.replaceState({}, document.title);
    }
  }, [registered]);

  return (
    <Container maxWidth="sm" sx={{ py: 4 }}>
      <Paper sx={{ p: 4 }}>
        <Box display="flex" flexDirection="column" alignItems="center" mb={3}>
          <Lock size={48} color="#3f51b5" />
          <Typography variant="h4" sx={{ mt: 2 }}>Вход</Typography>
        </Box>

        {registered && (
          <Alert severity="success" sx={{ mb: 2 }}>
            Регистрация успешна! Теперь вы можете войти.
          </Alert>
        )}

        <LoginForm onSuccess={() => navigate('/')} />

        <Box textAlign="center" mt={2}>
          <Typography variant="body2">
            Нет аккаунта?{' '}
            <Button color="primary" onClick={() => navigate('/register')}>
              Зарегистрироваться
            </Button>
          </Typography>
        </Box>
      </Paper>
    </Container>
  );
};
```

## Запуск

```bash
npm run dev
```

## Что получилось:

✅ **Валидация всех полей** - логин, пароль, имя
✅ **Кастомные валидаторы** - запрет на логин "admin"
✅ **Визуальная обратная связь** - подсветка ошибок
✅ **Индикатор сложности пароля** - показывает надежность
✅ **Предупреждение о несохраненных изменениях**
✅ **Отладочная информация** (только в dev режиме)
✅ **Асинхронная проверка логина** (задание со звездочкой)

## Правила валидации:

- **Логин**: обязателен, минимум 3 символа, нельзя "admin"
- **Пароль**: обязателен, 3-8 символов, нельзя "123"
- **Имя**: опционально, минимум 2 символа если указано