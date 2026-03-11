# Sprint 11 на React (Обработка ошибок)

Создаем комплексную систему обработки ошибок с перехватчиками, глобальным обработчиком и страницами ошибок.

## 1. Создаем сервис для обработки ошибок (src/services/error.service.ts)

```typescript
import { AxiosError } from 'axios';

export type ErrorResponse = {
  status: number;
  message: string;
  errors?: Record<string, string[]>;
  timestamp?: string;
  path?: string;
  stack?: string;
};

class ErrorService {
  private listeners: Array<(error: ErrorResponse) => void> = [];
  private lastError: ErrorResponse | null = null;
  private errorCount = 0;

  handleError(error: any): ErrorResponse {
    console.error('Error caught:', error);

    let errorResponse: ErrorResponse = {
      status: error?.response?.status || 500,
      message: 'Произошла непредвиденная ошибка',
      timestamp: new Date().toISOString(),
    };

    if (error.response) {
      // Ошибка от сервера с ответом
      const { status, data } = error.response;
      errorResponse.status = status;
      errorResponse.path = error.config?.url;

      switch (status) {
        case 400:
          if (data.errors) {
            errorResponse.errors = data.errors;
            errorResponse.message = 'Ошибка валидации';
          } else {
            errorResponse.message = data.message || 'Неверный запрос';
          }
          break;

        case 401:
          errorResponse.message = 'Не авторизован';
          break;

        case 403:
          errorResponse.message = 'Доступ запрещен';
          break;

        case 404:
          errorResponse.message = 'Ресурс не найден';
          break;

        case 500:
          errorResponse.message = 'Внутренняя ошибка сервера';
          if (data.message) {
            errorResponse.message = data.message;
          }
          break;

        default:
          errorResponse.message = data.message || `Ошибка ${status}`;
          break;
      }
    } else if (error.request) {
      // Запрос был сделан, но нет ответа
      errorResponse.message = 'Сервер не отвечает. Проверьте подключение к сети.';
    } else {
      // Ошибка при настройке запроса
      errorResponse.message = error.message || 'Ошибка при выполнении запроса';
      if (error.stack) {
        errorResponse.stack = error.stack;
      }
    }

    this.lastError = errorResponse;
    this.errorCount++;
    this.notifyListeners(errorResponse);

    return errorResponse;
  }

  subscribe(listener: (error: ErrorResponse) => void) {
    this.listeners.push(listener);
    return () => {
      this.listeners = this.listeners.filter(l => l !== listener);
    };
  }

  private notifyListeners(error: ErrorResponse) {
    this.listeners.forEach(listener => listener(error));
  }

  getLastError(): ErrorResponse | null {
    return this.lastError;
  }

  getErrorCount(): number {
    return this.errorCount;
  }

  clearErrors() {
    this.errorCount = 0;
    this.lastError = null;
    this.listeners = [];
  }
}

export const errorService = new ErrorService();
```

## 2. Обновляем API клиент с перехватчиком ошибок (src/api/client.ts)

```typescript
import axios from 'axios';
import { errorService } from '../services/error.service';
import { authService } from '../services/auth.service';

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
  timeout: 10000, // 10 секунд таймаут
});

// Request interceptor
apiClient.interceptors.request.use((config) => {
  const token = getToken();
  const isAuthRequest = config.url?.includes('/Users/Login') || 
                       config.url?.includes('/Users/Register');
  
  if (token && !isAuthRequest) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  activeRequests++;
  updateLoadingState();
  return config;
});

// Response interceptor
apiClient.interceptors.response.use(
  (response) => {
    activeRequests--;
    updateLoadingState();
    return response;
  },
  (error) => {
    activeRequests--;
    updateLoadingState();

    // Обрабатываем ошибку через сервис
    errorService.handleError(error);

    // Специальная обработка для 401
    if (error.response?.status === 401) {
      const isAuthRequest = error.config?.url?.includes('/Users/Login');
      if (!isAuthRequest) {
        // Токен истек - выходим
        localStorage.removeItem('user');
        window.dispatchEvent(new Event('storage'));
        // Редирект на страницу входа (будет обработан в компонентах)
        window.location.href = '/login?session=expired';
      }
    }

    return Promise.reject(error);
  }
);
```

## 3. Создаем компонент ErrorBoundary (src/components/ErrorBoundary.tsx)

```typescript
import React, { Component, ErrorInfo, ReactNode } from 'react';
import {
  Box,
  Container,
  Paper,
  Typography,
  Button,
  Alert,
  AlertTitle,
  Collapse,
  IconButton,
} from '@mui/material';
import { AlertTriangle, Home, RefreshCw, Bug, ChevronDown, ChevronUp } from 'lucide-react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
  errorInfo: ErrorInfo | null;
  expanded: boolean;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = {
      hasError: false,
      error: null,
      errorInfo: null,
      expanded: false,
    };
  }

  static getDerivedStateFromError(error: Error): State {
    return {
      hasError: true,
      error,
      errorInfo: null,
      expanded: false,
    };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('Uncaught error:', error, errorInfo);
    this.setState({
      error,
      errorInfo,
    });
  }

  handleReload = () => {
    window.location.reload();
  };

  handleGoHome = () => {
    window.location.href = '/';
  };

  toggleExpand = () => {
    this.setState(prev => ({ expanded: !prev.expanded }));
  };

  render() {
    if (this.state.hasError) {
      if (this.props.fallback) {
        return this.props.fallback;
      }

      return (
        <Container maxWidth="md" sx={{ py: 8 }}>
          <Paper sx={{ p: 4, textAlign: 'center' }}>
            <Box display="flex" justifyContent="center" mb={3}>
              <AlertTriangle size={64} color="#f44336" />
            </Box>

            <Typography variant="h3" gutterBottom color="error">
              Ошибка!
            </Typography>

            <Typography variant="h5" gutterBottom>
              Что-то пошло не так
            </Typography>

            <Typography variant="body1" color="text.secondary" paragraph sx={{ mb: 4 }}>
              Произошла критическая ошибка в приложении. Наша команда уже уведомлена.
            </Typography>

            <Alert severity="error" sx={{ mb: 3, textAlign: 'left' }}>
              <AlertTitle>Ошибка:</AlertTitle>
              {this.state.error?.message || 'Неизвестная ошибка'}
            </Alert>

            <Box display="flex" gap={2} justifyContent="center" sx={{ mb: 3 }}>
              <Button
                variant="contained"
                startIcon={<RefreshCw size={18} />}
                onClick={this.handleReload}
              >
                Перезагрузить страницу
              </Button>
              <Button
                variant="outlined"
                startIcon={<Home size={18} />}
                onClick={this.handleGoHome}
              >
                На главную
              </Button>
            </Box>

            {this.state.errorInfo && (
              <Box>
                <Button
                  onClick={this.toggleExpand}
                  endIcon={this.state.expanded ? <ChevronUp size={18} /> : <ChevronDown size={18} />}
                >
                  {this.state.expanded ? 'Скрыть детали' : 'Показать детали'}
                </Button>
                <Collapse in={this.state.expanded}>
                  <Paper
                    variant="outlined"
                    sx={{
                      mt: 2,
                      p: 2,
                      bgcolor: '#f5f5f5',
                      textAlign: 'left',
                      overflow: 'auto',
                      maxHeight: 300,
                    }}
                  >
                    <Typography variant="caption" component="pre" sx={{ fontFamily: 'monospace' }}>
                      {this.state.error?.stack}
                      {'\n\n'}
                      {this.state.errorInfo.componentStack}
                    </Typography>
                  </Paper>
                </Collapse>
              </Box>
            )}
          </Paper>
        </Container>
      );
    }

    return this.props.children;
  }
}
```

## 4. Создаем компонент ErrorAlert (src/components/ErrorAlert.tsx)

```typescript
import React, { useEffect, useState } from 'react';
import {
  Snackbar,
  Alert,
  AlertTitle,
  Box,
  Button,
  IconButton,
} from '@mui/material';
import { X, ChevronDown, ChevronUp } from 'lucide-react';
import { ErrorResponse, errorService } from '../services/error.service';

export const ErrorAlert = () => {
  const [open, setOpen] = useState(false);
  const [error, setError] = useState<ErrorResponse | null>(null);
  const [expanded, setExpanded] = useState(false);

  useEffect(() => {
    const unsubscribe = errorService.subscribe((err) => {
      setError(err);
      setOpen(true);
    });

    return unsubscribe;
  }, []);

  const handleClose = () => {
    setOpen(false);
    setExpanded(false);
  };

  if (!error) return null;

  const getSeverity = () => {
    if (error.status < 500) return 'warning';
    return 'error';
  };

  const getTitle = () => {
    switch (error.status) {
      case 400: return 'Ошибка запроса';
      case 401: return 'Не авторизован';
      case 403: return 'Доступ запрещен';
      case 404: return 'Не найдено';
      case 500: return 'Ошибка сервера';
      default: return `Ошибка ${error.status}`;
    }
  };

  return (
    <Snackbar
      open={open}
      autoHideDuration={error.status === 401 ? 3000 : 6000}
      onClose={handleClose}
      anchorOrigin={{ vertical: 'top', horizontal: 'center' }}
    >
      <Alert
        severity={getSeverity()}
        sx={{
          width: '100%',
          maxWidth: 600,
          '& .MuiAlert-message': { width: '100%' },
        }}
        action={
          <Box display="flex" alignItems="center">
            {error.errors && (
              <IconButton
                size="small"
                onClick={() => setExpanded(!expanded)}
                color="inherit"
              >
                {expanded ? <ChevronUp size={18} /> : <ChevronDown size={18} />}
              </IconButton>
            )}
            <IconButton size="small" onClick={handleClose} color="inherit">
              <X size={18} />
            </IconButton>
          </Box>
        }
      >
        <AlertTitle>{getTitle()}</AlertTitle>
        <Box>
          <Typography variant="body2">{error.message}</Typography>
          
          {expanded && error.errors && (
            <Box sx={{ mt: 1, pl: 2 }}>
              {Object.entries(error.errors).map(([field, messages]) => (
                <Box key={field}>
                  <Typography variant="caption" color="inherit" sx={{ fontWeight: 'bold' }}>
                    {field}:
                  </Typography>
                  <ul style={{ margin: '4px 0 8px 0', paddingLeft: 20 }}>
                    {messages.map((msg, i) => (
                      <li key={i}>
                        <Typography variant="caption">{msg}</Typography>
                      </li>
                    ))}
                  </ul>
                </Box>
              ))}
            </Box>
          )}
        </Box>
      </Alert>
    </Snackbar>
  );
};
```

## 5. Создаем страницу 404 (src/pages/NotFoundPage.tsx)

```typescript
import React from 'react';
import { Container, Paper, Typography, Box, Button } from '@mui/material';
import { Home, ArrowLeft, FileQuestion } from 'lucide-react';
import { useNavigate } from 'react-router-dom';

export const NotFoundPage = () => {
  const navigate = useNavigate();

  return (
    <Container maxWidth="md" sx={{ py: 8 }}>
      <Paper sx={{ p: 6, textAlign: 'center' }}>
        <Box display="flex" justifyContent="center" mb={3}>
          <FileQuestion size={80} color="#f44336" />
        </Box>

        <Typography variant="h1" sx={{ fontSize: '6rem', fontWeight: 'bold', color: '#f44336' }}>
          404
        </Typography>

        <Typography variant="h4" gutterBottom>
          Страница не найдена
        </Typography>

        <Typography variant="body1" color="text.secondary" paragraph sx={{ mb: 4, maxWidth: 400, mx: 'auto' }}>
          Запрашиваемая страница не существует или была перемещена.
          Проверьте правильность введенного адреса.
        </Typography>

        <Box display="flex" gap={2} justifyContent="center">
          <Button
            variant="contained"
            size="large"
            startIcon={<Home size={20} />}
            onClick={() => navigate('/')}
          >
            На главную
          </Button>
          <Button
            variant="outlined"
            size="large"
            startIcon={<ArrowLeft size={20} />}
            onClick={() => navigate(-1)}
          >
            Назад
          </Button>
        </Box>
      </Paper>
    </Container>
  );
};
```

## 6. Создаем страницу 500 (src/pages/ServerErrorPage.tsx)

```typescript
import React from 'react';
import { Container, Paper, Typography, Box, Button, Alert } from '@mui/material';
import { Home, RefreshCw, AlertTriangle } from 'lucide-react';
import { useNavigate, useLocation } from 'react-router-dom';

export const ServerErrorPage = () => {
  const navigate = useNavigate();
  const location = useLocation();
  const error = location.state?.error;

  return (
    <Container maxWidth="md" sx={{ py: 8 }}>
      <Paper sx={{ p: 6, textAlign: 'center' }}>
        <Box display="flex" justifyContent="center" mb={3}>
          <AlertTriangle size={80} color="#f44336" />
        </Box>

        <Typography variant="h1" sx={{ fontSize: '6rem', fontWeight: 'bold', color: '#f44336' }}>
          500
        </Typography>

        <Typography variant="h4" gutterBottom>
          Ошибка сервера
        </Typography>

        <Typography variant="body1" color="text.secondary" paragraph sx={{ mb: 4, maxWidth: 400, mx: 'auto' }}>
          Произошла внутренняя ошибка сервера. Пожалуйста, попробуйте позже.
          Наша команда уже уведомлена об этой проблеме.
        </Typography>

        {error && (
          <Alert severity="error" sx={{ mb: 4, textAlign: 'left' }}>
            <Typography variant="body2" component="pre" sx={{ fontFamily: 'monospace', whiteSpace: 'pre-wrap' }}>
              {JSON.stringify(error, null, 2)}
            </Typography>
          </Alert>
        )}

        <Box display="flex" gap={2} justifyContent="center">
          <Button
            variant="contained"
            startIcon={<Home size={20} />}
            onClick={() => navigate('/')}
          >
            На главную
          </Button>
          <Button
            variant="outlined"
            startIcon={<RefreshCw size={20} />}
            onClick={() => window.location.reload()}
          >
            Обновить
          </Button>
        </Box>
      </Paper>
    </Container>
  );
};
```

## 7. Создаем страницу демонстрации ошибок (src/pages/ErrorDemoPage.tsx)

```typescript
import React, { useState } from 'react';
import {
  Container,
  Paper,
  Typography,
  Box,
  Button,
  TextField,
  Grid,
  Card,
  CardContent,
  Alert,
  Divider,
  Chip,
} from '@mui/material';
import {
  Bug,
  AlertCircle,
  WifiOff,
  Shield,
  Server,
  FileWarning,
  Loader2,
} from 'lucide-react';
import apiClient from '../api/client';
import { errorService } from '../services/error.service';

export const ErrorDemoPage = () => {
  const [userId, setUserId] = useState('999999');
  const [loading, setLoading] = useState<string | null>(null);

  const trigger404 = async () => {
    setLoading('404');
    try {
      await apiClient.get(`/Users/${userId}`);
    } catch (error) {
      // Ошибка уже обработана
    } finally {
      setLoading(null);
    }
  };

  const trigger401 = async () => {
    setLoading('401');
    try {
      await apiClient.get('/Users/admin');
    } catch (error) {
      // Ошибка уже обработана
    } finally {
      setLoading(null);
    }
  };

  const triggerValidation = async () => {
    setLoading('validation');
    try {
      await apiClient.post('/Users', {
        login: '',
        password: '123',
      });
    } catch (error) {
      // Ошибка уже обработана
    } finally {
      setLoading(null);
    }
  };

  const triggerNetwork = () => {
    errorService.handleError({
      request: {},
      message: 'Network Error',
    });
  };

  const triggerProgram = () => {
    try {
      throw new Error('Это тестовая программная ошибка');
    } catch (error) {
      errorService.handleError(error);
    }
  };

  const errorTypes = [
    {
      title: '404 Not Found',
      description: 'Запрос несуществующего пользователя',
      icon: <FileWarning size={24} />,
      color: '#ff9800',
      action: trigger404,
      loading: loading === '404',
      params: (
        <TextField
          size="small"
          label="ID пользователя"
          value={userId}
          onChange={(e) => setUserId(e.target.value)}
          fullWidth
        />
      ),
    },
    {
      title: '401 Unauthorized',
      description: 'Доступ без авторизации',
      icon: <Shield size={24} />,
      color: '#f44336',
      action: trigger401,
      loading: loading === '401',
    },
    {
      title: 'Ошибка валидации',
      description: 'Неверные данные при создании',
      icon: <AlertCircle size={24} />,
      color: '#9c27b0',
      action: triggerValidation,
      loading: loading === 'validation',
    },
    {
      title: 'Ошибка сети',
      description: 'Сервер не отвечает',
      icon: <WifiOff size={24} />,
      color: '#607d8b',
      action: triggerNetwork,
    },
    {
      title: 'Программная ошибка',
      description: 'Исключение в коде',
      icon: <Bug size={24} />,
      color: '#e91e63',
      action: triggerProgram,
    },
    {
      title: '500 Server Error',
      description: 'Внутренняя ошибка сервера',
      icon: <Server size={24} />,
      color: '#d32f2f',
      action: () => window.location.href = '/500',
    },
  ];

  return (
    <Container maxWidth="lg" sx={{ py: 4 }}>
      <Paper sx={{ p: 4 }}>
        <Box display="flex" alignItems="center" gap={2} mb={3}>
          <Bug size={32} color="#f44336" />
          <Typography variant="h4">Демонстрация ошибок</Typography>
        </Box>

        <Alert severity="info" sx={{ mb: 4 }}>
          <Typography variant="body2">
            Нажмите на кнопки, чтобы увидеть различные типы ошибок. 
            Все ошибки перехватываются глобальным обработчиком и отображаются в уведомлениях.
          </Typography>
        </Alert>

        <Grid container spacing={3}>
          {errorTypes.map((type, index) => (
            <Grid item xs={12} md={6} key={index}>
              <Card variant="outlined">
                <CardContent>
                  <Box display="flex" alignItems="center" gap={2} mb={2}>
                    <Box
                      sx={{
                        width: 48,
                        height: 48,
                        borderRadius: '50%',
                        bgcolor: `${type.color}20`,
                        display: 'flex',
                        alignItems: 'center',
                        justifyContent: 'center',
                        color: type.color,
                      }}
                    >
                      {type.icon}
                    </Box>
                    <Box>
                      <Typography variant="h6">{type.title}</Typography>
                      <Typography variant="body2" color="text.secondary">
                        {type.description}
                      </Typography>
                    </Box>
                  </Box>

                  {type.params && (
                    <Box sx={{ mb: 2 }}>
                      {type.params}
                    </Box>
                  )}

                  <Button
                    fullWidth
                    variant="contained"
                    onClick={type.action}
                    disabled={type.loading}
                    sx={{
                      bgcolor: type.color,
                      '&:hover': {
                        bgcolor: type.color,
                        filter: 'brightness(0.9)',
                      },
                    }}
                    startIcon={type.loading ? <Loader2 className="spin" size={18} /> : null}
                  >
                    {type.loading ? 'Загрузка...' : 'Запустить'}
                  </Button>
                </CardContent>
              </Card>
            </Grid>
          ))}
        </Grid>

        <Divider sx={{ my: 4 }} />

        <Box>
          <Typography variant="h6" gutterBottom>
            Статистика ошибок
          </Typography>
          <Box display="flex" gap={2}>
            <Chip
              label={`Всего ошибок: ${errorService.getErrorCount()}`}
              color="primary"
            />
            {errorService.getLastError() && (
              <Chip
                label={`Последняя: ${errorService.getLastError()?.status} - ${errorService.getLastError()?.message.substring(0, 30)}...`}
                variant="outlined"
              />
            )}
          </Box>
        </Box>
      </Paper>

      {/* Стили для анимации */}
      <style>
        {`
          @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
          }
          .spin {
            animation: spin 1s linear infinite;
          }
        `}
      </style>
    </Container>
  );
};
```

## 8. Обновляем App.tsx с ErrorBoundary и ErrorAlert

```typescript
import React, { useEffect } from 'react';
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { createTheme, ThemeProvider } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { AuthProvider } from './contexts/AuthContext';
import { LoadingProvider } from './contexts/LoadingContext';
import { GlobalLoader } from './components/GlobalLoader';
import { ErrorBoundary } from './components/ErrorBoundary';
import { ErrorAlert } from './components/ErrorAlert';
import { AuthGuard } from './components/guards/AuthGuard';
import { Header } from './components/Header';
import { HomePage } from './pages/HomePage';
import { UsersPage } from './pages/UsersPage';
import { UsersServerPage } from './pages/UsersServerPage';
import { ProfilePage } from './pages/ProfilePage';
import { EditProfilePage } from './pages/EditProfilePage';
import { LoginPage } from './pages/LoginPage';
import { RegisterPage } from './pages/RegisterPage';
import { LoadingDemoPage } from './pages/LoadingDemoPage';
import { TableDemoPage } from './pages/TableDemoPage';
import { ErrorDemoPage } from './pages/ErrorDemoPage';
import { NotFoundPage } from './pages/NotFoundPage';
import { ServerErrorPage } from './pages/ServerErrorPage';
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
          <ErrorBoundary>
            <BrowserRouter>
              <LoadingBridge />
              <GlobalLoader message="Загрузка..." />
              <ErrorAlert />
              <Header />
              <Routes>
                {/* Публичные маршруты */}
                <Route path="/" element={<HomePage />} />
                <Route path="/login" element={<LoginPage />} />
                <Route path="/register" element={<RegisterPage />} />
                <Route path="/loading-demo" element={<LoadingDemoPage />} />
                <Route path="/table-demo" element={<TableDemoPage />} />
                <Route path="/error-demo" element={<ErrorDemoPage />} />
                
                {/* Защищенные маршруты */}
                <Route path="/users" element={
                  <AuthGuard>
                    <UsersPage />
                  </AuthGuard>
                } />
                <Route path="/users-server" element={
                  <AuthGuard>
                    <UsersServerPage />
                  </AuthGuard>
                } />
                <Route path="/profile/:id" element={
                  <AuthGuard>
                    <ProfilePage />
                  </AuthGuard>
                } />
                <Route path="/profile/:id/edit" element={
                  <AuthGuard>
                    <EditProfilePage />
                  </AuthGuard>
                } />
                
                {/* Маршруты ошибок */}
                <Route path="/404" element={<NotFoundPage />} />
                <Route path="/500" element={<ServerErrorPage />} />
                <Route path="*" element={<Navigate to="/404" replace />} />
              </Routes>
            </BrowserRouter>
          </ErrorBoundary>
        </AuthProvider>
      </LoadingProvider>
    </ThemeProvider>
  );
}

export default App;
```

## 9. Добавляем ссылку на демо ошибок в HomePage

```typescript
// Добавить кнопку
<Button
  variant="outlined"
  color="error"
  startIcon={<Bug size={20} />}
  onClick={() => navigate('/error-demo')}
>
  Демо ошибок
</Button>
```

## Тестирование функциональности

1. **HTTP ошибки**:
   - 404 - запрос несуществующего пользователя
   - 401 - попытка доступа без авторизации
   - 400 - ошибка валидации

2. **Сетевые ошибки**:
   - Отключите сервер и выполните запрос
   - Должно появиться сообщение о недоступности сервера

3. **Программные ошибки**:
   - Нажмите кнопку программной ошибки
   - ErrorBoundary должен показать страницу с ошибкой

4. **404 страница**:
   - Перейдите на несуществующий маршрут
   - Должна открыться красивая страница 404

5. **500 страница**:
   - Перейдите на `/500` или вызовите через демо
   - Показывается с деталями ошибки

## Что получилось:

✅ **Глобальный перехватчик ошибок** - все ошибки проходят через ErrorService
✅ **ErrorBoundary** - ловит критические ошибки в компонентах
✅ **ErrorAlert** - красивые уведомления об ошибках
✅ **Страницы ошибок** - 404 и 500 с дизайном
✅ **Демо-страница** - для тестирования всех типов ошибок
✅ **Статистика** - счетчик и последняя ошибка