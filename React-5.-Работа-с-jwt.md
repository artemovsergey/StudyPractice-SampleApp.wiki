# Sprint 5 на React (JWT авторизация)

Добавляем JWT токены, автоматическое добавление в заголовки и защиту маршрутов.

## 1. Обновляем типы (src/types.ts)

```typescript
export type User = {
  id: number;
  name: string;
  login: string;
  token: string; // JWT токен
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

export type AuthResponse = {
  token: string;
  user: User;
};
```

## 2. Обновляем API клиент с JWT интерцептором (src/api/client.ts)

```typescript
import axios from 'axios';

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:5071/api/v1';

let activeRequests = 0;
let loadingCallback: ((loading: boolean) => void) | null = null;

export const setLoadingCallback = (callback: (loading: boolean) => void) => {
  loadingCallback = callback;
};

const updateLoadingState = () => {
  if (loadingCallback) {
    loadingCallback(activeRequests > 0);
  }
};

// Функция для получения токена из localStorage
const getToken = () => {
  const userStr = localStorage.getItem('user');
  if (userStr) {
    try {
      const user = JSON.parse(userStr);
      return user.token;
    } catch {
      return null;
    }
  }
  return null;
};

export const apiClient = axios.create({
  baseURL: API_URL,
  headers: { 'Content-Type': 'application/json' },
});

// JWT интерцептор - добавляет токен к каждому запросу
apiClient.interceptors.request.use((config) => {
  const token = getToken();
  
  // Не добавляем токен для запросов авторизации
  const isAuthRequest = config.url?.includes('/Users/Login') || config.url?.includes('/Users/Register');
  
  if (token && !isAuthRequest) {
    config.headers.Authorization = `Bearer ${token}`;
    console.log('JWT токен добавлен к запросу');
  }

  activeRequests++;
  updateLoadingState();
  return config;
});

apiClient.interceptors.response.use(
  (response) => {
    activeRequests--;
    updateLoadingState();
    return response;
  },
  (error) => {
    activeRequests--;
    updateLoadingState();

    // Если получили 401 - токен истек или недействителен
    if (error.response?.status === 401) {
      console.log('Получена ошибка 401 Unauthorized');
      // Можно автоматически выйти
      localStorage.removeItem('user');
      window.dispatchEvent(new Event('storage')); // Уведомляем другие вкладки
    }

    return Promise.reject(error);
  }
);
```

## 3. Обновляем API для авторизации (src/api/auth.ts)

```typescript
import { apiClient } from './client';
import { User } from '../types';

export const login = async (login: string, password: string): Promise<User> => {
  const response = await apiClient.post('/Users/Login', { login, password });
  return response.data;
};

export const register = async (data: { login: string; password: string; name?: string }) => {
  const response = await apiClient.post('/Users', data);
  return response.data;
};
```

## 4. Обновляем контекст авторизации (src/contexts/AuthContext.tsx)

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
  token: string | null;
};

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const AuthProvider = ({ children }: { children: React.ReactNode }) => {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  // Загружаем пользователя из localStorage при старте
  useEffect(() => {
    const savedUser = localStorage.getItem('user');
    if (savedUser) {
      try {
        const parsedUser = JSON.parse(savedUser);
        setUser(parsedUser);
        console.log('Пользователь загружен из localStorage');
      } catch (error) {
        console.error('Ошибка парсинга пользователя', error);
        localStorage.removeItem('user');
      }
    }
    setLoading(false);
  }, []);

  // Следим за изменениями в localStorage (для нескольких вкладок)
  useEffect(() => {
    const handleStorageChange = (e: StorageEvent) => {
      if (e.key === 'user') {
        if (e.newValue) {
          setUser(JSON.parse(e.newValue));
        } else {
          setUser(null);
        }
      }
    };

    window.addEventListener('storage', handleStorageChange);
    return () => window.removeEventListener('storage', handleStorageChange);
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
    <AuthContext.Provider value={{ 
      user, 
      loading, 
      login, 
      register, 
      logout,
      token: user?.token || null 
    }}>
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

## 5. Создаем компонент ProtectedRoute (src/components/ProtectedRoute.tsx)

```typescript
import React from 'react';
import { Navigate, useLocation } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import { CircularProgress, Box } from '@mui/material';

type ProtectedRouteProps = {
  children: React.ReactNode;
};

export const ProtectedRoute = ({ children }: ProtectedRouteProps) => {
  const { user, loading } = useAuth();
  const location = useLocation();

  if (loading) {
    return (
      <Box display="flex" justifyContent="center" alignItems="center" minHeight="60vh">
        <CircularProgress />
      </Box>
    );
  }

  if (!user) {
    // Сохраняем текущий URL для редиректа после входа
    return <Navigate to="/login" state={{ from: location.pathname }} replace />;
  }

  return <>{children}</>;
};
```

## 6. Обновляем страницу пользователей с защитой (src/pages/UsersPage.tsx)

```typescript
import React from 'react';
import { Container, Typography, Box, Button, Paper, Chip } from '@mui/material';
import { RefreshCw, Users as UsersIcon, Shield } from 'lucide-react';
import { useUsers } from '../hooks/useUsers';
import { useLoading } from '../contexts/LoadingContext';
import { useAuth } from '../contexts/AuthContext';
import { UsersTable } from '../components/UsersTable';
import { ErrorMessage } from '../components/ErrorMessage';
import { ButtonLoader } from '../components/ButtonLoader';

export const UsersPage = () => {
  const { users, error, refetch, totalCount } = useUsers();
  const { isLoading } = useLoading();
  const { user, token } = useAuth();

  return (
    <Container maxWidth="lg" sx={{ py: 4 }}>
      <Paper sx={{ p: 3 }}>
        <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
          <Box display="flex" alignItems="center" gap={1}>
            <UsersIcon size={28} color="#3f51b5" />
            <Typography variant="h4">
              Пользователи {totalCount > 0 && `(${totalCount})`}
            </Typography>
            {token && (
              <Chip 
                icon={<Shield size={14} />}
                label="JWT активен" 
                size="small" 
                color="success"
                sx={{ ml: 2 }}
              />
            )}
            {isLoading && (
              <Chip 
                label="Загрузка..." 
                size="small" 
                color="primary"
                sx={{ ml: 2 }}
              />
            )}
          </Box>
          
          <Button
            variant="contained"
            onClick={() => refetch()}
            disabled={isLoading}
            startIcon={isLoading ? <ButtonLoader /> : <RefreshCw size={18} />}
          >
            {isLoading ? 'Загрузка...' : 'Обновить'}
          </Button>
        </Box>

        {error && <ErrorMessage message={error} onRetry={refetch} />}

        <UsersTable users={users} />

        {token && (
          <Box mt={2} p={2} bgcolor="#f5f5f5" borderRadius={1}>
            <Typography variant="caption" color="text.secondary">
              JWT токен: {token.substring(0, 30)}...
            </Typography>
          </Box>
        )}
      </Paper>
    </Container>
  );
};
```

## 7. Обновляем страницу профиля (src/pages/ProfilePage.tsx)

```typescript
import React, { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import { 
  Container, Typography, Box, Paper, Avatar, 
  Chip, CircularProgress, Alert, Button, Divider 
} from '@mui/material';
import { User as UserIcon, Shield, Mail, Calendar, ArrowLeft } from 'lucide-react';
import { useAuth } from '../contexts/AuthContext';
import { getUserById } from '../api/users';
import { User } from '../types';

export const ProfilePage = () => {
  const { id } = useParams();
  const navigate = useNavigate();
  const { user: currentUser } = useAuth();
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    const loadUser = async () => {
      if (!id) return;
      try {
        setLoading(true);
        const data = await getUserById(parseInt(id));
        setUser(data);
      } catch (err) {
        setError('Не удалось загрузить профиль');
      } finally {
        setLoading(false);
      }
    };

    loadUser();
  }, [id]);

  const isOwnProfile = currentUser?.id === user?.id;

  if (loading) {
    return (
      <Container maxWidth="md" sx={{ py: 4, textAlign: 'center' }}>
        <CircularProgress />
      </Container>
    );
  }

  if (error || !user) {
    return (
      <Container maxWidth="md" sx={{ py: 4 }}>
        <Alert severity="error">{error || 'Пользователь не найден'}</Alert>
        <Button startIcon={<ArrowLeft size={18} />} onClick={() => navigate(-1)} sx={{ mt: 2 }}>
          Назад
        </Button>
      </Container>
    );
  }

  return (
    <Container maxWidth="md" sx={{ py: 4 }}>
      <Button startIcon={<ArrowLeft size={18} />} onClick={() => navigate(-1)} sx={{ mb: 2 }}>
        Назад
      </Button>

      <Paper sx={{ p: 4 }}>
        <Box display="flex" flexDirection="column" alignItems="center" mb={3}>
          <Avatar sx={{ width: 100, height: 100, bgcolor: isOwnProfile ? 'primary.main' : 'secondary.main', mb: 2 }}>
            <UserIcon size={50} />
          </Avatar>
          
          <Typography variant="h4" gutterBottom>
            {user.name || user.login}
          </Typography>
          
          <Typography variant="subtitle1" color="text.secondary" gutterBottom>
            @{user.login}
          </Typography>

          {isOwnProfile && (
            <Chip 
              icon={<Shield size={14} />}
              label="Это вы" 
              color="primary" 
              sx={{ mt: 1 }}
            />
          )}
        </Box>

        <Divider sx={{ my: 3 }} />

        <Box display="flex" flexDirection="column" gap={2}>
          <Box display="flex" alignItems="center" gap={2}>
            <UserIcon size={20} color="#666" />
            <Typography variant="body1">
              <strong>ID:</strong> {user.id}
            </Typography>
          </Box>

          <Box display="flex" alignItems="center" gap={2}>
            <Mail size={20} color="#666" />
            <Typography variant="body1">
              <strong>Логин:</strong> {user.login}
            </Typography>
          </Box>

          {user.token && (
            <Box display="flex" alignItems="center" gap={2}>
              <Shield size={20} color="#4caf50" />
              <Typography variant="body1">
                <strong>JWT токен:</strong> активен
              </Typography>
            </Box>
          )}
        </Box>

        {isOwnProfile && currentUser?.token && (
          <Box mt={3} p={2} bgcolor="#f5f5f5" borderRadius={1}>
            <Typography variant="caption" display="block" color="text.secondary" gutterBottom>
              Ваш JWT токен:
            </Typography>
            <Typography variant="caption" sx={{ wordBreak: 'break-all' }}>
              {currentUser.token}
            </Typography>
          </Box>
        )}
      </Paper>
    </Container>
  );
};
```

## 8. Обновляем Header с отображением токена (src/components/Header.tsx)

```typescript
import React, { useState } from 'react';
import { AppBar, Toolbar, Typography, Button, Menu, MenuItem, Avatar, Chip, Box } from '@mui/material';
import { Home, Users, LogIn, LogOut, User as UserIcon, Shield } from 'lucide-react';
import { useNavigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';

export const Header = () => {
  const navigate = useNavigate();
  const { user, logout, token } = useAuth();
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

  const handleProfile = () => {
    handleClose();
    if (user) {
      navigate(`/profile/${user.id}`);
    }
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
            {token && (
              <Chip 
                icon={<Shield size={14} />}
                label="JWT"
                size="small"
                sx={{ 
                  mr: 2, 
                  bgcolor: 'success.main',
                  color: 'white',
                  '& .MuiChip-icon': { color: 'white' }
                }}
              />
            )}
            
            <Button color="inherit" onClick={handleMenu} startIcon={<UserIcon size={20} />}>
              {user.login}
            </Button>
            <Menu anchorEl={anchorEl} open={Boolean(anchorEl)} onClose={handleClose}>
              <MenuItem onClick={handleProfile}>
                <UserIcon size={16} style={{ marginRight: 8 }} />
                Профиль
              </MenuItem>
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

## 9. Обновляем App.tsx с защищенными маршрутами

```typescript
import React, { useEffect } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { createTheme, ThemeProvider } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { AuthProvider } from './contexts/AuthContext';
import { LoadingProvider } from './contexts/LoadingContext';
import { GlobalLoader } from './components/GlobalLoader';
import { ProtectedRoute } from './components/ProtectedRoute';
import { Header } from './components/Header';
import { HomePage } from './pages/HomePage';
import { UsersPage } from './pages/UsersPage';
import { ProfilePage } from './pages/ProfilePage';
import { LoginPage } from './pages/LoginPage';
import { RegisterPage } from './pages/RegisterPage';
import { LoadingDemoPage } from './pages/LoadingDemoPage';
import { setLoadingCallback } from './api/client';
import { useLoading } from './contexts/LoadingContext';

const theme = createTheme({
  palette: {
    primary: { main: '#3f51b5' },
  },
});

const LoadingBridge = () => {
  const { setLoading } = useLoading();
  useEffect(() => {
    setLoadingCallback(setLoading);
  }, [setLoading]);
  return null;
};

function App() {
  return (
    <ThemeProvider theme={theme}>
      <CssBaseline />
      <LoadingProvider>
        <AuthProvider>
          <BrowserRouter>
            <LoadingBridge />
            <GlobalLoader message="Загрузка..." />
            <Header />
            <Routes>
              <Route path="/" element={<HomePage />} />
              <Route path="/login" element={<LoginPage />} />
              <Route path="/register" element={<RegisterPage />} />
              <Route path="/loading-demo" element={<LoadingDemoPage />} />
              
              {/* Защищенные маршруты */}
              <Route path="/users" element={
                <ProtectedRoute>
                  <UsersPage />
                </ProtectedRoute>
              } />
              <Route path="/profile/:id" element={
                <ProtectedRoute>
                  <ProfilePage />
                </ProtectedRoute>
              } />
            </Routes>
          </BrowserRouter>
        </AuthProvider>
      </LoadingProvider>
    </ThemeProvider>
  );
}

export default App;
```

## 10. Обновляем HomePage с информацией о токене

```typescript
// В HomePage.tsx добавить отображение токена для авторизованных пользователей
{user && token && (
  <Box mt={3} p={2} bgcolor="#f5f5f5" borderRadius={1}>
    <Typography variant="caption" display="block" color="text.secondary">
      JWT токен активен
    </Typography>
  </Box>
)}
```

## Тестирование функциональности

1. **Сохранение сессии** - после входа обновите страницу, пользователь должен остаться
2. **JWT в запросах** - откройте DevTools → Network, проверьте заголовок `Authorization`
3. **Защита маршрутов** - попробуйте зайти на `/users` без авторизации
4. **Редирект после входа** - после входа должно вернуть на запрошенную страницу
5. **Профиль** - проверьте отображение своего и чужого профиля

## Что получилось:

✅ **JWT токены** - автоматически добавляются к запросам
✅ **Сохранение в localStorage** - пользователь не сбрасывается при обновлении
✅ **Защита маршрутов** - недоступны без авторизации
✅ **Редирект с returnUrl** - после входа возвращает на запрошенную страницу
✅ **Отображение токена** - показываем в интерфейсе
✅ **Обработка 401 ошибок** - автоматический выход при недействительном токене