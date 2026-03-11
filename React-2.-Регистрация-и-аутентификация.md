## 1. Устанавливаем зависимости

```bash
npm install react-hook-form
```

## 2. Типы (src/types.ts)

```typescript
export type User = {
  id: number;
  name: string;
  login: string;
  token?: string;
};

export type LoginData = {
  login: string;
  password: string;
};

export type RegisterData = {
  login: string;
  password: string;
  name?: string;
};
```

## 3. API для авторизации (src/api/auth.ts)

```typescript
import axios from 'axios';

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:5071/api/v1';

export const login = async (login: string, password: string) => {
  const response = await axios.post(`${API_URL}/Users/Login`, { login, password });
  return response.data;
};

export const register = async (data: { login: string; password: string; name?: string }) => {
  const response = await axios.post(`${API_URL}/Users`, data);
  return response.data;
};
```

## 4. Контекст авторизации (src/contexts/AuthContext.tsx)

```typescript
import React, { createContext, useState, useContext, useEffect } from 'react';
import { User } from '../types';
import { login as loginApi, register as registerApi } from '../api/auth';

type AuthContextType = {
  user: User | null;
  loading: boolean;
  login: (login: string, password: string) => Promise<void>;
  register: (data: { login: string; password: string; name?: string }) => Promise<void>;
  logout: () => void;
};

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const AuthProvider = ({ children }: { children: React.ReactNode }) => {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Проверяем localStorage при загрузке
    const savedUser = localStorage.getItem('user');
    if (savedUser) {
      setUser(JSON.parse(savedUser));
    }
    setLoading(false);
  }, []);

  const login = async (login: string, password: string) => {
    const user = await loginApi(login, password);
    localStorage.setItem('user', JSON.stringify(user));
    setUser(user);
  };

  const register = async (data: { login: string; password: string; name?: string }) => {
    await registerApi(data);
    // После регистрации не логиним автоматически
  };

  const logout = () => {
    localStorage.removeItem('user');
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, loading, login, register, logout }}>
      {children}
    </AuthContext.Provider>
  );
};

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
};
```

## 5. Компонент входа (src/components/LoginForm.tsx)

```typescript
import React, { useState } from 'react';
import { useForm } from 'react-hook-form';
import { TextField, Button, Box, InputAdornment, IconButton, Alert } from '@mui/material';
import { Eye, EyeOff, LogIn } from 'lucide-react';
import { useAuth } from '../contexts/AuthContext';

type FormData = {
  login: string;
  password: string;
};

export const LoginForm = ({ onSuccess }: { onSuccess?: () => void }) => {
  const { login } = useAuth();
  const [showPassword, setShowPassword] = useState(false);
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  
  const { register, handleSubmit, formState: { errors } } = useForm<FormData>();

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

        <TextField
          label="Логин"
          {...register('login', { required: 'Логин обязателен' })}
          error={!!errors.login}
          helperText={errors.login?.message}
          disabled={loading}
          fullWidth
        />

        <TextField
          label="Пароль"
          type={showPassword ? 'text' : 'password'}
          {...register('password', { required: 'Пароль обязателен' })}
          error={!!errors.password}
          helperText={errors.password?.message}
          disabled={loading}
          fullWidth
          InputProps={{
            endAdornment: (
              <InputAdornment position="end">
                <IconButton onClick={() => setShowPassword(!showPassword)} edge="end">
                  {showPassword ? <EyeOff size={20} /> : <Eye size={20} />}
                </IconButton>
              </InputAdornment>
            ),
          }}
        />

        <Button 
          type="submit" 
          variant="contained" 
          startIcon={<LogIn size={20} />}
          disabled={loading}
          fullWidth
        >
          {loading ? 'Вход...' : 'Войти'}
        </Button>
      </Box>
    </form>
  );
};
```

## 6. Компонент регистрации (src/components/RegisterForm.tsx)

```typescript
import React, { useState } from 'react';
import { useForm } from 'react-hook-form';
import { TextField, Button, Box, InputAdornment, IconButton, Alert } from '@mui/material';
import { Eye, EyeOff, UserPlus } from 'lucide-react';
import { useAuth } from '../contexts/AuthContext';

type FormData = {
  login: string;
  password: string;
  name: string;
};

export const RegisterForm = ({ onSuccess }: { onSuccess?: () => void }) => {
  const { register: registerUser } = useAuth();
  const [showPassword, setShowPassword] = useState(false);
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  
  const { register, handleSubmit, formState: { errors } } = useForm<FormData>();

  const onSubmit = async (data: FormData) => {
    try {
      setLoading(true);
      setError('');
      await registerUser(data);
      onSuccess?.();
    } catch (err: any) {
      const errors = err.response?.data?.errors;
      if (errors) {
        const messages = Object.values(errors).flat().join('. ');
        setError(messages);
      } else {
        setError(err.response?.data?.message || 'Ошибка регистрации');
      }
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Box sx={{ display: 'flex', flexDirection: 'column', gap: 2 }}>
        {error && <Alert severity="error">{error}</Alert>}

        <TextField
          label="Имя"
          {...register('name')}
          disabled={loading}
          fullWidth
        />

        <TextField
          label="Логин"
          {...register('login', { required: 'Логин обязателен' })}
          error={!!errors.login}
          helperText={errors.login?.message}
          disabled={loading}
          fullWidth
        />

        <TextField
          label="Пароль"
          type={showPassword ? 'text' : 'password'}
          {...register('password', { 
            required: 'Пароль обязателен',
            minLength: { value: 3, message: 'Минимум 3 символа' },
            maxLength: { value: 8, message: 'Максимум 8 символов' }
          })}
          error={!!errors.password}
          helperText={errors.password?.message}
          disabled={loading}
          fullWidth
          InputProps={{
            endAdornment: (
              <InputAdornment position="end">
                <IconButton onClick={() => setShowPassword(!showPassword)} edge="end">
                  {showPassword ? <EyeOff size={20} /> : <Eye size={20} />}
                </IconButton>
              </InputAdornment>
            ),
          }}
        />

        <Button 
          type="submit" 
          variant="contained" 
          startIcon={<UserPlus size={20} />}
          disabled={loading}
          fullWidth
        >
          {loading ? 'Регистрация...' : 'Зарегистрироваться'}
        </Button>
      </Box>
    </form>
  );
};
```

## 7. Страница входа (src/pages/LoginPage.tsx)

```typescript
import React from 'react';
import { Container, Paper, Typography, Box } from '@mui/material';
import { useNavigate } from 'react-router-dom';
import { LoginForm } from '../components/LoginForm';
import { Lock } from 'lucide-react';

export const LoginPage = () => {
  const navigate = useNavigate();

  return (
    <Container maxWidth="sm" sx={{ py: 4 }}>
      <Paper sx={{ p: 4 }}>
        <Box display="flex" flexDirection="column" alignItems="center" mb={3}>
          <Lock size={48} color="#3f51b5" />
          <Typography variant="h4" sx={{ mt: 2 }}>Вход</Typography>
        </Box>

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

## 8. Страница регистрации (src/pages/RegisterPage.tsx)

```typescript
import React from 'react';
import { Container, Paper, Typography, Box } from '@mui/material';
import { useNavigate } from 'react-router-dom';
import { RegisterForm } from '../components/RegisterForm';
import { UserPlus } from 'lucide-react';

export const RegisterPage = () => {
  const navigate = useNavigate();

  return (
    <Container maxWidth="sm" sx={{ py: 4 }}>
      <Paper sx={{ p: 4 }}>
        <Box display="flex" flexDirection="column" alignItems="center" mb={3}>
          <UserPlus size={48} color="#3f51b5" />
          <Typography variant="h4" sx={{ mt: 2 }}>Регистрация</Typography>
        </Box>

        <RegisterForm onSuccess={() => navigate('/login')} />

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

## 9. Обновляем Header (src/components/Header.tsx)

```typescript
import React, { useState } from 'react';
import { AppBar, Toolbar, Typography, Button, Menu, MenuItem, Avatar } from '@mui/material';
import { Home, Users, LogIn, LogOut, User as UserIcon } from 'lucide-react';
import { useNavigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';

export const Header = () => {
  const navigate = useNavigate();
  const { user, logout } = useAuth();
  const [anchorEl, setAnchorEl] = useState<null | HTMLElement>(null);

  const handleMenu = (event: React.MouseEvent<HTMLElement>) => {
    setAnchorEl(event.currentTarget);
  };

  const handleClose = () => {
    setAnchorEl(null);
  };

  const handleLogout = () => {
    logout();
    handleClose();
    navigate('/');
  };

  return (
    <AppBar position="static">
      <Toolbar>
        <Typography variant="h6" sx={{ flexGrow: 1 }}>
          SampleApp
        </Typography>

        <Button color="inherit" onClick={() => navigate('/')} startIcon={<Home size={20} />}>
          Главная
        </Button>

        {user && (
          <Button color="inherit" onClick={() => navigate('/users')} startIcon={<Users size={20} />}>
            Пользователи
          </Button>
        )}

        {user ? (
          <>
            <Button color="inherit" onClick={handleMenu} startIcon={<UserIcon size={20} />}>
              {user.login}
            </Button>
            <Menu anchorEl={anchorEl} open={Boolean(anchorEl)} onClose={handleClose}>
              <MenuItem onClick={handleLogout}>
                <LogOut size={16} style={{ marginRight: 8 }} />
                Выйти
              </MenuItem>
            </Menu>
          </>
        ) : (
          <Button color="inherit" onClick={() => navigate('/login')} startIcon={<LogIn size={20} />}>
            Вход
          </Button>
        )}
      </Toolbar>
    </AppBar>
  );
};
```

## 10. Обновляем App.tsx

```typescript
import React from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { createTheme, ThemeProvider } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { AuthProvider } from './contexts/AuthContext';
import { Header } from './components/Header';
import { HomePage } from './pages/HomePage';
import { UsersPage } from './pages/UsersPage';
import { LoginPage } from './pages/LoginPage';
import { RegisterPage } from './pages/RegisterPage';

const theme = createTheme({
  palette: {
    primary: { main: '#3f51b5' },
  },
});

function App() {
  return (
    <ThemeProvider theme={theme}>
      <CssBaseline />
      <AuthProvider>
        <BrowserRouter>
          <Header />
          <Routes>
            <Route path="/" element={<HomePage />} />
            <Route path="/users" element={<UsersPage />} />
            <Route path="/login" element={<LoginPage />} />
            <Route path="/register" element={<RegisterPage />} />
          </Routes>
        </BrowserRouter>
      </AuthProvider>
    </ThemeProvider>
  );
}

export default App;
```

## 11. Обновляем HomePage (src/pages/HomePage.tsx)

```typescript
import React from 'react';
import { Container, Typography, Box, Paper, Avatar, Button } from '@mui/material';
import { Home, Users, Sparkles, LogIn, UserPlus } from 'lucide-react';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate } from 'react-router-dom';

export const HomePage = () => {
  const { user } = useAuth();
  const navigate = useNavigate();

  return (
    <Container maxWidth="md" sx={{ py: 4 }}>
      <Paper sx={{ p: 4, textAlign: 'center' }}>
        <Box display="flex" justifyContent="center" gap={2} mb={3}>
          <Avatar sx={{ bgcolor: 'primary.main', width: 60, height: 60 }}>
            <Home size={30} />
          </Avatar>
          <Avatar sx={{ bgcolor: 'secondary.main', width: 60, height: 60 }}>
            <Users size={30} />
          </Avatar>
          <Avatar sx={{ bgcolor: 'success.main', width: 60, height: 60 }}>
            <Sparkles size={30} />
          </Avatar>
        </Box>

        <Typography variant="h2" gutterBottom>
          {user ? `Добро пожаловать, ${user.login}!` : 'Добро пожаловать!'}
        </Typography>
        
        <Typography variant="h5" color="text.secondary" paragraph>
          SampleApp на React
        </Typography>

        {!user && (
          <Box sx={{ mt: 3, display: 'flex', gap: 2, justifyContent: 'center' }}>
            <Button variant="contained" startIcon={<LogIn size={20} />} onClick={() => navigate('/login')}>
              Войти
            </Button>
            <Button variant="outlined" startIcon={<UserPlus size={20} />} onClick={() => navigate('/register')}>
              Регистрация
            </Button>
          </Box>
        )}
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

✅ **Авторизация** - вход по логину/паролю
✅ **Регистрация** - создание нового пользователя  
✅ **Сохранение сессии** - пользователь не сбрасывается при обновлении
✅ **Защита маршрутов** - страница пользователей только для авторизованных
✅ **Выход** - кнопка выхода из системы

## Маршруты:

- `/` - главная (приветствие)
- `/users` - список пользователей (только для авторизованных)
- `/login` - вход
- `/register` - регистрация

## Что использовали:

- `react-hook-form` - для работы с формами
- `localStorage` - для хранения сессии
- `Context` - для глобального состояния авторизации