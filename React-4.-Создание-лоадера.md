# Sprint 4 на React (Глобальный лоадер)

Создаем глобальный индикатор загрузки для отслеживания HTTP запросов.

## 1. Контекст загрузки (src/contexts/LoadingContext.tsx)

```typescript
import React, { createContext, useState, useContext, ReactNode } from 'react';

type LoadingContextType = {
  isLoading: boolean;
  setLoading: (loading: boolean) => void;
  withLoading: <T>(promise: Promise<T>) => Promise<T>;
};

const LoadingContext = createContext<LoadingContextType | undefined>(undefined);

export const LoadingProvider = ({ children }: { children: ReactNode }) => {
  const [isLoading, setIsLoading] = useState(false);

  const setLoading = (loading: boolean) => {
    setIsLoading(loading);
  };

  const withLoading = async <T,>(promise: Promise<T>): Promise<T> => {
    try {
      setIsLoading(true);
      return await promise;
    } finally {
      // Добавляем небольшую задержку для плавности
      setTimeout(() => {
        setIsLoading(false);
      }, 300);
    }
  };

  return (
    <LoadingContext.Provider value={{ isLoading, setLoading, withLoading }}>
      {children}
    </LoadingContext.Provider>
  );
};

export const useLoading = () => {
  const context = useContext(LoadingContext);
  if (!context) {
    throw new Error('useLoading must be used within LoadingProvider');
  }
  return context;
};
```

## 2. Компонент глобального лоадера (src/components/GlobalLoader.tsx)

```typescript
import React from 'react';
import { Backdrop, CircularProgress, Box, Typography } from '@mui/material';
import { useLoading } from '../contexts/LoadingContext';

type GlobalLoaderProps = {
  message?: string;
};

export const GlobalLoader = ({ message = 'Загрузка...' }: GlobalLoaderProps) => {
  const { isLoading } = useLoading();

  return (
    <Backdrop
      sx={{
        color: '#fff',
        zIndex: (theme) => theme.zIndex.drawer + 1,
        flexDirection: 'column',
        gap: 2,
      }}
      open={isLoading}
    >
      <CircularProgress color="inherit" size={50} />
      {message && <Typography variant="h6">{message}</Typography>}
    </Backdrop>
  );
};
```

## 3. Компонент лоадера для кнопок (src/components/ButtonLoader.tsx)

```typescript
import React from 'react';
import { Box, CircularProgress } from '@mui/material';

type ButtonLoaderProps = {
  size?: number;
  color?: string;
};

export const ButtonLoader = ({ size = 20, color = '#fff' }: ButtonLoaderProps) => (
  <Box sx={{ display: 'flex', alignItems: 'center', justifyContent: 'center' }}>
    <CircularProgress size={size} sx={{ color }} />
  </Box>
);
```

## 4. Обновляем API клиент с автоматическим лоадером (src/api/client.ts)

```typescript
import axios from 'axios';

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:5071/api/v1';

// Создаем отдельный инстанс для отслеживания запросов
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

export const apiClient = axios.create({
  baseURL: API_URL,
  headers: { 'Content-Type': 'application/json' },
});

// Интерцептор для отслеживания запросов
apiClient.interceptors.request.use((config) => {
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
    return Promise.reject(error);
  }
);
```

## 5. Обновляем API для пользователей (src/api/users.ts)

```typescript
import { apiClient } from './client';
import { User } from '../types';

// Добавляем задержку для демонстрации лоадера (как в Angular примере)
const delay = (ms: number) => new Promise(resolve => setTimeout(resolve, ms));

export const getUsers = async (): Promise<User[]> => {
  await delay(1000); // Имитация задержки
  const response = await apiClient.get<User[]>('/Users');
  return response.data;
};

export const getUserById = async (id: number): Promise<User> => {
  await delay(800);
  const response = await apiClient.get<User>(`/Users/${id}`);
  return response.data;
};

export const createUser = async (user: Partial<User>) => {
  await delay(1200);
  const response = await apiClient.post('/Users', user);
  return response.data;
};

export const updateUser = async (id: number, user: Partial<User>) => {
  await delay(1200);
  const response = await apiClient.put(`/Users/${id}`, user);
  return response.data;
};

export const deleteUser = async (id: number) => {
  await delay(1000);
  const response = await apiClient.delete(`/Users/${id}`);
  return response.data;
};
```

## 6. Обновляем хук useUsers (src/hooks/useUsers.ts)

```typescript
import { useState, useEffect } from 'react';
import { getUsers } from '../api/users';
import { User } from '../types';
import { useLoading } from '../contexts/LoadingContext';

export const useUsers = () => {
  const [users, setUsers] = useState<User[]>([]);
  const [error, setError] = useState<string | null>(null);
  const { withLoading } = useLoading();

  const loadUsers = async () => {
    try {
      setError(null);
      const data = await withLoading(getUsers());
      setUsers(data);
    } catch (err) {
      setError('Не удалось загрузить пользователей');
      console.error(err);
    }
  };

  useEffect(() => {
    loadUsers();
  }, []);

  return {
    users,
    loading: false, // Используем глобальный лоадер
    error,
    refetch: loadUsers,
    totalCount: users.length,
  };
};
```

## 7. Обновляем страницу пользователей (src/pages/UsersPage.tsx)

```typescript
import React from 'react';
import { Container, Typography, Box, Button, Paper, Chip } from '@mui/material';
import { RefreshCw, Users as UsersIcon } from 'lucide-react';
import { useUsers } from '../hooks/useUsers';
import { useLoading } from '../contexts/LoadingContext';
import { UsersTable } from '../components/UsersTable';
import { ErrorMessage } from '../components/ErrorMessage';
import { ButtonLoader } from '../components/ButtonLoader';

export const UsersPage = () => {
  const { users, error, refetch, totalCount } = useUsers();
  const { isLoading } = useLoading();

  return (
    <Container maxWidth="lg" sx={{ py: 4 }}>
      <Paper sx={{ p: 3 }}>
        <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
          <Box display="flex" alignItems="center" gap={1}>
            <UsersIcon size={28} color="#3f51b5" />
            <Typography variant="h4">
              Пользователи {totalCount > 0 && `(${totalCount})`}
            </Typography>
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
      </Paper>
    </Container>
  );
};
```

## 8. Создаем демо-страницу для тестирования лоадера (src/pages/LoadingDemoPage.tsx)

```typescript
import React, { useState } from 'react';
import { Container, Typography, Box, Paper, Button, Stack, Alert, LinearProgress } from '@mui/material';
import { Loader2, Zap, Layers, Info } from 'lucide-react';
import { useLoading } from '../contexts/LoadingContext';
import { getUsers, getUserById, createUser } from '../api/users';
import { ButtonLoader } from '../components/ButtonLoader';

export const LoadingDemoPage = () => {
  const { withLoading, isLoading } = useLoading();
  const [result, setResult] = useState<string>('');
  const [localLoading, setLocalLoading] = useState(false);

  const simulateRequest = async () => {
    setLocalLoading(true);
    setResult('');
    try {
      await withLoading(getUsers());
      setResult('✅ Данные успешно загружены');
    } catch (error) {
      setResult('❌ Ошибка загрузки');
    } finally {
      setLocalLoading(false);
    }
  };

  const simulateMultipleRequests = async () => {
    setLocalLoading(true);
    setResult('');
    try {
      await withLoading(Promise.all([
        getUsers(),
        getUserById(1),
        createUser({ login: 'test', password: '123' })
      ]));
      setResult('✅ Все запросы выполнены');
    } catch (error) {
      setResult('❌ Ошибка при выполнении запросов');
    } finally {
      setLocalLoading(false);
    }
  };

  return (
    <Container maxWidth="md" sx={{ py: 4 }}>
      <Paper sx={{ p: 4 }}>
        <Box display="flex" alignItems="center" gap={2} mb={3}>
          <Loader2 size={32} color="#3f51b5" />
          <Typography variant="h4">Демонстрация лоадера</Typography>
        </Box>

        <Alert severity="info" sx={{ mb: 4 }}>
          <Typography variant="body2">
            Глобальный лоадер появляется при любом HTTP запросе и блокирует интерфейс.
            Счетчик запросов отслеживает множественные запросы.
          </Typography>
        </Alert>

        <Stack spacing={3}>
          <Paper variant="outlined" sx={{ p: 3 }}>
            <Typography variant="h6" gutterBottom>
              Состояние загрузки
            </Typography>
            <Box display="flex" alignItems="center" gap={2}>
              <Box sx={{ flex: 1 }}>
                <LinearProgress 
                  variant={isLoading ? 'indeterminate' : 'determinate'} 
                  value={isLoading ? 0 : 100}
                  sx={{ height: 8, borderRadius: 4 }}
                />
              </Box>
              <Typography>
                {isLoading ? 'Активен' : 'Не активен'}
              </Typography>
            </Box>
          </Paper>

          <Paper variant="outlined" sx={{ p: 3 }}>
            <Typography variant="h6" gutterBottom>
              Тестовые запросы
            </Typography>
            <Stack direction="row" spacing={2} flexWrap="wrap" useFlexGap>
              <Button
                variant="contained"
                onClick={simulateRequest}
                disabled={localLoading}
                startIcon={localLoading ? <ButtonLoader /> : <Zap size={18} />}
              >
                Одиночный запрос
              </Button>
              
              <Button
                variant="contained"
                color="secondary"
                onClick={simulateMultipleRequests}
                disabled={localLoading}
                startIcon={localLoading ? <ButtonLoader /> : <Layers size={18} />}
              >
                Множественные запросы
              </Button>
            </Stack>

            {result && (
              <Alert severity={result.includes('✅') ? 'success' : 'error'} sx={{ mt: 2 }}>
                {result}
              </Alert>
            )}
          </Paper>

          <Paper variant="outlined" sx={{ p: 3, bgcolor: '#f5f5f5' }}>
            <Box display="flex" gap={2}>
              <Info size={20} color="#666" />
              <Typography variant="body2" color="text.secondary">
                Глобальный лоадер автоматически отслеживает все HTTP запросы через axios интерцепторы.
                При множественных запросах лоадер остается активным до завершения последнего.
              </Typography>
            </Box>
          </Paper>
        </Stack>
      </Paper>
    </Container>
  );
};
```

## 9. Обновляем App.tsx с провайдерами

```typescript
import React, { useEffect } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { createTheme, ThemeProvider } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { AuthProvider } from './contexts/AuthContext';
import { LoadingProvider } from './contexts/LoadingContext';
import { GlobalLoader } from './components/GlobalLoader';
import { Header } from './components/Header';
import { HomePage } from './pages/HomePage';
import { UsersPage } from './pages/UsersPage';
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

// Компонент для подключения лоадера к API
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
            <GlobalLoader message="Загрузка данных..." />
            <Header />
            <Routes>
              <Route path="/" element={<HomePage />} />
              <Route path="/users" element={<UsersPage />} />
              <Route path="/login" element={<LoginPage />} />
              <Route path="/register" element={<RegisterPage />} />
              <Route path="/loading-demo" element={<LoadingDemoPage />} />
            </Routes>
          </BrowserRouter>
        </AuthProvider>
      </LoadingProvider>
    </ThemeProvider>
  );
}

export default App;
```

## 10. Обновляем HomePage с ссылкой на демо

```typescript
// В HomePage.tsx добавить кнопку
<Button
  variant="outlined"
  startIcon={<Loader2 size={20} />}
  onClick={() => navigate('/loading-demo')}
  sx={{ mt: 2 }}
>
  Демо лоадера
</Button>
```

## 11. Добавляем защиту от множественных кликов в LoginForm

```typescript
// В LoginForm.tsx обновляем кнопку
<Button
  type="submit"
  variant="contained"
  startIcon={loading ? <ButtonLoader /> : <LogIn size={20} />}
  disabled={!isValid || loading}
  fullWidth
>
  {loading ? 'Вход...' : 'Войти'}
</Button>
```

## Запуск

```bash
npm run dev
```

## Что получилось:

✅ **Глобальный лоадер** - появляется при любом HTTP запросе
✅ **Счетчик запросов** - лоадер активен пока есть активные запросы
✅ **Блокировка интерфейса** - нельзя кликать пока грузится
✅ **Задержка 1 секунда** - как в Angular примере
✅ **Лоадер для кнопок** - отдельные индикаторы в кнопках
✅ **Демо-страница** - для тестирования разных сценариев

## Как это работает:

1. **axios.interceptors** отслеживают все запросы
2. **Счетчик activeRequests** увеличивается/уменьшается
3. **LoadingContext** управляет глобальным состоянием
4. **GlobalLoader** отображается поверх всего приложения
5. **withLoading** хелпер для ручного управления