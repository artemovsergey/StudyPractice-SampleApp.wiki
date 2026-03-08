В этом спринте мы создадим комплексную систему обработки ошибок с использованием interceptors, глобального обработчика и компонентов для отображения ошибок.

## 1. Создание сервиса для обработки ошибок

**src/services/error.service.ts:**
```typescript
import { messageService } from './message.service';

export interface ErrorResponse {
    status: number;
    message: string;
    errors?: Record<string, string[]>;
    timestamp?: string;
    path?: string;
}

class ErrorService {
    private listeners: Array<(error: ErrorResponse) => void> = [];

    handleError(error: any): ErrorResponse {
        console.error('Error caught:', error);

        let errorResponse: ErrorResponse = {
            status: error?.response?.status || 500,
            message: 'Произошла непредвиденная ошибка',
            timestamp: new Date().toISOString()
        };

        if (error.response) {
            // Ошибка от сервера с ответом
            const { status, data } = error.response;
            errorResponse.status = status;
            errorResponse.path = error.config?.url;

            // Обработка разных статусов
            switch (status) {
                case 400:
                    if (data.errors) {
                        errorResponse.errors = data.errors;
                        errorResponse.message = 'Ошибка валидации';
                        
                        // Собираем все ошибки валидации в одно сообщение
                        const validationErrors: string[] = [];
                        Object.keys(data.errors).forEach(key => {
                            if (data.errors[key]) {
                                validationErrors.push(...data.errors[key]);
                            }
                        });
                        messageService.error(validationErrors.join(', '));
                    } else {
                        errorResponse.message = data.message || 'Неверный запрос';
                        messageService.error(`${errorResponse.message}`);
                    }
                    break;

                case 401:
                    errorResponse.message = 'Не авторизован';
                    messageService.error('Пользователь не авторизован');
                    break;

                case 403:
                    errorResponse.message = 'Доступ запрещен';
                    messageService.error('У вас нет прав для выполнения этого действия');
                    break;

                case 404:
                    errorResponse.message = 'Ресурс не найден';
                    messageService.error('Запрашиваемый ресурс не найден');
                    break;

                case 500:
                    errorResponse.message = 'Внутренняя ошибка сервера';
                    messageService.error('Произошла ошибка на сервере');
                    break;

                default:
                    errorResponse.message = data.message || `Ошибка ${status}`;
                    messageService.error(errorResponse.message);
                    break;
            }
        } else if (error.request) {
            // Запрос был сделан, но нет ответа
            errorResponse.message = 'Сервер не отвечает';
            messageService.error('Сервер не отвечает. Проверьте подключение к сети.');
        } else {
            // Ошибка при настройке запроса
            errorResponse.message = error.message || 'Ошибка при выполнении запроса';
            messageService.error(errorResponse.message);
        }

        // Уведомляем всех подписчиков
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

    clearErrors() {
        this.listeners = [];
    }
}

export const errorService = new ErrorService();
```

## 2. Создание Error Interceptor для Axios

**src/interceptors/error.interceptor.ts:**
```typescript
import { AxiosError } from 'axios';
import { errorService } from '@/services/error.service';
import { authService } from '@/services/auth.service';

export const errorInterceptor = (error: AxiosError) => {
    // Обрабатываем ошибку через сервис
    errorService.handleError(error);

    // Специальная обработка для 401 ошибки
    if (error.response?.status === 401) {
        // Проверяем, не является ли запрос запросом на авторизацию
        const isAuthRequest = error.config?.url?.includes('/Users/Login');
        
        if (!isAuthRequest) {
            // Токен истек или недействителен
            authService.logout();
            
            // Перенаправление на страницу входа (будет выполнено в компоненте)
            if (typeof window !== 'undefined') {
                window.location.href = `/auth?returnUrl=${encodeURIComponent(window.location.pathname)}`;
            }
        }
    }

    return Promise.reject(error);
};
```

## 3. Обновление конфигурации Axios с Error Interceptor

**src/services/axios.config.ts:**
```typescript
import axios from 'axios';
import { environment } from '@/environments/environment';
import { requestInterceptor as loadingRequestInterceptor, 
         responseInterceptor as loadingResponseInterceptor,
         errorInterceptor as loadingErrorInterceptor } from '@/interceptors/loading.interceptor';
import { errorInterceptor as httpErrorInterceptor } from '@/interceptors/error.interceptor';
import { jwtRequestInterceptor, jwtResponseInterceptor } from '@/interceptors/jwt.interceptor';

const api = axios.create({
    baseURL: environment.api,
    headers: {
        'Content-Type': 'application/json'
    },
    timeout: 10000,
});

// Request interceptors
api.interceptors.request.use(jwtRequestInterceptor);
api.interceptors.request.use(loadingRequestInterceptor);

// Response interceptors
api.interceptors.response.use(
    (response) => {
        loadingResponseInterceptor(response);
        return response;
    },
    (error) => {
        loadingErrorInterceptor(error);
        jwtResponseInterceptor(error);
        return httpErrorInterceptor(error);
    }
);

export default api;
```

## 4. Создание компонента ErrorBoundary для глобальной обработки ошибок

**src/components/ErrorBoundary.tsx:**
```tsx
'use client';

import React, { Component, ErrorInfo, ReactNode } from 'react';
import {
    Container,
    Paper,
    Typography,
    Button,
    Box,
    Alert,
    AlertTitle,
    Collapse
} from '@mui/material';
import {
    Refresh as RefreshIcon,
    Home as HomeIcon,
    BugReport as BugIcon,
    ExpandMore as ExpandMoreIcon
} from '@mui/icons-material';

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
    public state: State = {
        hasError: false,
        error: null,
        errorInfo: null,
        expanded: false
    };

    static getDerivedStateFromError(error: Error): State {
        return {
            hasError: true,
            error,
            errorInfo: null,
            expanded: false
        };
    }

    componentDidCatch(error: Error, errorInfo: ErrorInfo) {
        console.error('Uncaught error:', error, errorInfo);
        this.setState({
            error,
            errorInfo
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
                <Container maxWidth="md" className="error-boundary-container">
                    <Paper elevation={3} className="error-boundary-paper">
                        <Box className="error-icon">
                            <BugIcon color="error" sx={{ fontSize: 80 }} />
                        </Box>

                        <Typography variant="h3" component="h1" gutterBottom color="error">
                            Что-то пошло не так
                        </Typography>

                        <Typography variant="body1" paragraph color="textSecondary">
                            Произошла критическая ошибка в приложении. Наша команда уже уведомлена.
                        </Typography>

                        <Alert severity="error" className="error-alert">
                            <AlertTitle>Ошибка:</AlertTitle>
                            {this.state.error?.message || 'Неизвестная ошибка'}
                        </Alert>

                        <Box className="error-actions">
                            <Button
                                variant="contained"
                                color="primary"
                                startIcon={<RefreshIcon />}
                                onClick={this.handleReload}
                                size="large"
                            >
                                Перезагрузить страницу
                            </Button>
                            <Button
                                variant="outlined"
                                color="primary"
                                startIcon={<HomeIcon />}
                                onClick={this.handleGoHome}
                                size="large"
                            >
                                На главную
                            </Button>
                        </Box>

                        {this.state.errorInfo && (
                            <Box className="error-details">
                                <Button
                                    onClick={this.toggleExpand}
                                    endIcon={<ExpandMoreIcon className={this.state.expanded ? 'expanded' : ''} />}
                                >
                                    Технические детали
                                </Button>
                                <Collapse in={this.state.expanded}>
                                    <pre className="error-stack">
                                        {this.state.error?.stack}
                                        {'\n\n'}
                                        {this.state.errorInfo.componentStack}
                                    </pre>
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

## 5. Создание страницы 404 (Not Found)

**src/app/not-found.tsx:**
```tsx
'use client';

import React from 'react';
import Link from 'next/link';
import {
    Container,
    Paper,
    Typography,
    Button,
    Box
} from '@mui/material';
import {
    Home as HomeIcon,
    ArrowBack as ArrowBackIcon,
    Error as ErrorIcon
} from '@mui/icons-material';
import './not-found.css';

export default function NotFound() {
    return (
        <Container maxWidth="md" className="not-found-container">
            <Paper elevation={3} className="not-found-paper">
                <Box className="error-icon">
                    <ErrorIcon color="error" sx={{ fontSize: 120 }} />
                </Box>

                <Typography variant="h1" component="h1" gutterBottom className="error-code">
                    404
                </Typography>

                <Typography variant="h4" component="h2" gutterBottom>
                    Страница не найдена
                </Typography>

                <Typography variant="body1" paragraph color="textSecondary" className="error-message">
                    Запрашиваемая страница не существует или была перемещена.
                </Typography>

                <Box className="error-actions">
                    <Button
                        component={Link}
                        href="/"
                        variant="contained"
                        color="primary"
                        startIcon={<HomeIcon />}
                        size="large"
                    >
                        На главную
                    </Button>
                    <Button
                        variant="outlined"
                        color="primary"
                        startIcon={<ArrowBackIcon />}
                        onClick={() => window.history.back()}
                        size="large"
                    >
                        Вернуться назад
                    </Button>
                </Box>
            </Paper>
        </Container>
    );
}
```

## 6. Создание страницы 500 (Server Error)

**src/app/error-server/page.tsx:**
```tsx
'use client';

import React from 'react';
import Link from 'next/link';
import { useSearchParams } from 'next/navigation';
import {
    Container,
    Paper,
    Typography,
    Button,
    Box,
    Alert
} from '@mui/material';
import {
    Home as HomeIcon,
    Refresh as RefreshIcon,
    Warning as WarningIcon
} from '@mui/icons-material';
import './error-server.css';

export default function ErrorServer() {
    const searchParams = useSearchParams();
    const error = searchParams.get('error');
    const message = searchParams.get('message');

    return (
        <Container maxWidth="md" className="error-server-container">
            <Paper elevation={3} className="error-server-paper">
                <Box className="error-icon">
                    <WarningIcon color="error" sx={{ fontSize: 120 }} />
                </Box>

                <Typography variant="h1" component="h1" gutterBottom className="error-code">
                    500
                </Typography>

                <Typography variant="h4" component="h2" gutterBottom>
                    Ошибка сервера
                </Typography>

                <Typography variant="body1" paragraph color="textSecondary" className="error-message">
                    Произошла внутренняя ошибка сервера. Пожалуйста, попробуйте позже.
                </Typography>

                {error && (
                    <Alert severity="error" className="error-details">
                        <Typography variant="body2">
                            <strong>Код ошибки:</strong> {error}
                        </Typography>
                        {message && (
                            <Typography variant="body2">
                                <strong>Сообщение:</strong> {message}
                            </Typography>
                        )}
                    </Alert>
                )}

                <Box className="error-actions">
                    <Button
                        component={Link}
                        href="/"
                        variant="contained"
                        color="primary"
                        startIcon={<HomeIcon />}
                        size="large"
                    >
                        На главную
                    </Button>
                    <Button
                        variant="outlined"
                        color="primary"
                        startIcon={<RefreshIcon />}
                        onClick={() => window.location.reload()}
                        size="large"
                    >
                        Попробовать снова
                    </Button>
                </Box>
            </Paper>
        </Container>
    );
}
```

## 7. Создание компонента ErrorAlert для отображения ошибок в компонентах

**src/components/ErrorAlert.tsx:**
```tsx
'use client';

import React from 'react';
import {
    Alert,
    AlertTitle,
    Collapse,
    IconButton,
    Box,
    Typography
} from '@mui/material';
import {
    Close as CloseIcon,
    BugReport as BugIcon
} from '@mui/icons-material';

interface ErrorAlertProps {
    error: string | null;
    title?: string;
    details?: string;
    onClose?: () => void;
    showDetails?: boolean;
}

export const ErrorAlert: React.FC<ErrorAlertProps> = ({
    error,
    title = 'Ошибка',
    details,
    onClose,
    showDetails = false
}) => {
    const [open, setOpen] = React.useState(!!error);
    const [expanded, setExpanded] = React.useState(false);

    React.useEffect(() => {
        setOpen(!!error);
    }, [error]);

    const handleClose = () => {
        setOpen(false);
        if (onClose) {
            onClose();
        }
    };

    if (!error) return null;

    return (
        <Collapse in={open}>
            <Alert
                severity="error"
                className="error-alert"
                action={
                    <IconButton
                        aria-label="close"
                        color="inherit"
                        size="small"
                        onClick={handleClose}
                    >
                        <CloseIcon fontSize="inherit" />
                    </IconButton>
                }
            >
                <AlertTitle>{title}</AlertTitle>
                <Typography variant="body2">{error}</Typography>
                
                {showDetails && details && (
                    <Box mt={1}>
                        <IconButton
                            size="small"
                            onClick={() => setExpanded(!expanded)}
                            sx={{ mr: 1 }}
                        >
                            <BugIcon fontSize="small" />
                        </IconButton>
                        <Typography variant="caption" color="textSecondary">
                            {expanded ? details : 'Нажмите для просмотра деталей'}
                        </Typography>
                    </Box>
                )}
            </Alert>
        </Collapse>
    );
};
```

## 8. Создание страницы демонстрации обработки ошибок

**src/app/error-demo/page.tsx:**
```tsx
'use client';

import React, { useState } from 'react';
import {
    Container,
    Paper,
    Typography,
    Button,
    Box,
    Card,
    CardContent,
    Grid,
    Alert,
    TextField,
    Divider
} from '@mui/material';
import {
    Error as ErrorIcon,
    Warning as WarningIcon,
    Info as InfoIcon,
    Http as HttpIcon,
    BugReport as BugIcon
} from '@mui/icons-material';
import { useRouter } from 'next/navigation';
import api from '@/services/axios.config';
import { errorService } from '@/services/error.service';
import { messageService } from '@/services/message.service';
import { ErrorAlert } from '@/components/ErrorAlert';
import './error-demo.css';

const ErrorDemoPage: React.FC = () => {
    const [error, setError] = useState<string | null>(null);
    const [errorDetails, setErrorDetails] = useState<string | null>(null);
    const [userId, setUserId] = useState('999999');
    const router = useRouter();

    // Демонстрация 404 ошибки
    const triggerNotFound = async () => {
        try {
            await api.get(`/Users/${userId}`);
        } catch (err: any) {
            setError(err.response?.data?.message || 'Пользователь не найден');
            setErrorDetails(`Статус: ${err.response?.status}\nURL: ${err.config?.url}`);
        }
    };

    // Демонстрация 401 ошибки
    const triggerUnauthorized = async () => {
        try {
            // Пытаемся получить доступ к защищенному ресурсу без токена
            await api.get('/Users/admin');
        } catch (err: any) {
            setError(err.response?.data?.message || 'Не авторизован');
            setErrorDetails(`Статус: ${err.response?.status}\nСообщение: Требуется авторизация`);
        }
    };

    // Демонстрация ошибки валидации
    const triggerValidationError = async () => {
        try {
            await api.post('/Users', {
                login: '', // Пустой логин вызовет ошибку валидации
                password: '123' // Слишком короткий пароль
            });
        } catch (err: any) {
            const errors = err.response?.data?.errors;
            if (errors) {
                const errorMessages: string[] = [];
                Object.keys(errors).forEach(key => {
                    errorMessages.push(`${key}: ${errors[key].join(', ')}`);
                });
                setError('Ошибка валидации');
                setErrorDetails(errorMessages.join('\n'));
                
                // Также показываем через messageService
                messageService.error(errorMessages.join(', '));
            }
        }
    };

    // Демонстрация сетевой ошибки
    const triggerNetworkError = () => {
        // Имитация сетевой ошибки
        errorService.handleError({
            request: {},
            message: 'Network Error'
        });
        setError('Сервер не отвечает');
        setErrorDetails('Проверьте подключение к сети и убедитесь, что сервер запущен');
    };

    // Демонстрация программной ошибки
    const triggerProgramError = () => {
        try {
            // Генерируем программную ошибку
            throw new Error('Это тестовая программная ошибка');
        } catch (err: any) {
            setError(err.message);
            setErrorDetails(`Стек вызовов:\n${err.stack}`);
            
            // Также пробрасываем в ErrorBoundary
            setTimeout(() => {
                throw err;
            }, 0);
        }
    };

    // Переход на несуществующую страницу
    const goToNotFound = () => {
        router.push('/this-page-does-not-exist');
    };

    return (
        <Container maxWidth="lg" className="error-demo-container">
            <Paper elevation={3} className="error-demo-paper">
                <Typography variant="h3" component="h1" gutterBottom align="center">
                    Демонстрация обработки ошибок
                </Typography>

                <Typography variant="subtitle1" paragraph align="center" color="textSecondary">
                    Нажмите на кнопки, чтобы увидеть различные типы ошибок и способы их обработки
                </Typography>

                <Divider sx={{ my: 3 }} />

                <ErrorAlert
                    error={error}
                    title="Произошла ошибка"
                    details={errorDetails || undefined}
                    onClose={() => {
                        setError(null);
                        setErrorDetails(null);
                    }}
                    showDetails
                />

                <Grid container spacing={3} className="demo-grid">
                    <Grid item xs={12} md={6}>
                        <Card className="demo-card">
                            <CardContent>
                                <Box display="flex" alignItems="center" gap={2} mb={2}>
                                    <ErrorIcon color="error" fontSize="large" />
                                    <Typography variant="h6">
                                        HTTP ошибки
                                    </Typography>
                                </Box>

                                <Box display="flex" gap={2} flexWrap="wrap">
                                    <Button
                                        variant="contained"
                                        color="error"
                                        startIcon={<HttpIcon />}
                                        onClick={triggerNotFound}
                                    >
                                        404 Not Found
                                    </Button>
                                    
                                    <Button
                                        variant="contained"
                                        color="warning"
                                        startIcon={<HttpIcon />}
                                        onClick={triggerUnauthorized}
                                    >
                                        401 Unauthorized
                                    </Button>
                                    
                                    <TextField
                                        size="small"
                                        label="ID пользователя"
                                        value={userId}
                                        onChange={(e) => setUserId(e.target.value)}
                                        sx={{ width: '100%', mt: 1 }}
                                    />
                                </Box>
                            </CardContent>
                        </Card>
                    </Grid>

                    <Grid item xs={12} md={6}>
                        <Card className="demo-card">
                            <CardContent>
                                <Box display="flex" alignItems="center" gap={2} mb={2}>
                                    <WarningIcon color="warning" fontSize="large" />
                                    <Typography variant="h6">
                                        Ошибки валидации
                                    </Typography>
                                </Box>

                                <Button
                                    variant="contained"
                                    color="warning"
                                    fullWidth
                                    startIcon={<WarningIcon />}
                                    onClick={triggerValidationError}
                                >
                                    Ошибка валидации
                                </Button>
                            </CardContent>
                        </Card>
                    </Grid>

                    <Grid item xs={12} md={6}>
                        <Card className="demo-card">
                            <CardContent>
                                <Box display="flex" alignItems="center" gap={2} mb={2}>
                                    <InfoIcon color="info" fontSize="large" />
                                    <Typography variant="h6">
                                        Сетевые ошибки
                                    </Typography>
                                </Box>

                                <Button
                                    variant="contained"
                                    color="info"
                                    fullWidth
                                    startIcon={<InfoIcon />}
                                    onClick={triggerNetworkError}
                                >
                                    Ошибка сети
                                </Button>
                            </CardContent>
                        </Card>
                    </Grid>

                    <Grid item xs={12} md={6}>
                        <Card className="demo-card">
                            <CardContent>
                                <Box display="flex" alignItems="center" gap={2} mb={2}>
                                    <BugIcon color="secondary" fontSize="large" />
                                    <Typography variant="h6">
                                        Программные ошибки
                                    </Typography>
                                </Box>

                                <Box display="flex" gap={2} flexDirection="column">
                                    <Button
                                        variant="contained"
                                        color="secondary"
                                        fullWidth
                                        startIcon={<BugIcon />}
                                        onClick={triggerProgramError}
                                    >
                                        Программная ошибка
                                    </Button>
                                    
                                    <Button
                                        variant="outlined"
                                        color="secondary"
                                        fullWidth
                                        startIcon={<BugIcon />}
                                        onClick={goToNotFound}
                                    >
                                        404 - Страница не найдена
                                    </Button>
                                </Box>
                            </CardContent>
                        </Card>
                    </Grid>
                </Grid>

                <Box className="info-section" mt={4}>
                    <Alert severity="info">
                        <AlertTitle>Как работает обработка ошибок</AlertTitle>
                        <ul>
                            <li>Все HTTP ошибки перехватываются Axios interceptor'ом</li>
                            <li>Ошибки валидации показываются с деталями от сервера</li>
                            <li>Ошибки сети обрабатываются с понятным сообщением</li>
                            <li>Программные ошибки ловит ErrorBoundary</li>
                            <li>404 ошибки перенаправляют на специальную страницу</li>
                        </ul>
                    </Alert>
                </Box>
            </Paper>
        </Container>
    );
};

export default ErrorDemoPage;
```

## 9. Создание стилей для страниц ошибок

**src/app/not-found.css:**
```css
.not-found-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: calc(100vh - 64px);
    padding: 2rem;
}

.not-found-paper {
    padding: 3rem;
    text-align: center;
    max-width: 600px;
    width: 100%;
    border-radius: 24px !important;
}

.error-icon {
    margin-bottom: 2rem;
    animation: pulse 2s infinite;
}

.error-code {
    font-size: 8rem !important;
    font-weight: 700 !important;
    background: linear-gradient(135deg, #f44336, #ff9800);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    margin-bottom: 1rem !important;
}

.error-message {
    margin: 2rem 0 !important;
}

.error-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
    margin-top: 2rem;
}

@keyframes pulse {
    0% {
        transform: scale(1);
    }
    50% {
        transform: scale(1.1);
    }
    100% {
        transform: scale(1);
    }
}

@media (max-width: 600px) {
    .not-found-paper {
        padding: 1.5rem;
    }
    
    .error-code {
        font-size: 5rem !important;
    }
    
    .error-actions {
        flex-direction: column;
    }
}
```

**src/app/error-server/error-server.css:**
```css
.error-server-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: calc(100vh - 64px);
    padding: 2rem;
}

.error-server-paper {
    padding: 3rem;
    text-align: center;
    max-width: 600px;
    width: 100%;
    border-radius: 24px !important;
}

.error-details {
    margin: 2rem 0 !important;
    text-align: left;
}

@media (max-width: 600px) {
    .error-server-paper {
        padding: 1.5rem;
    }
    
    .error-actions {
        flex-direction: column;
    }
}
```

**src/app/error-demo/error-demo.css:**
```css
.error-demo-container {
    flex: 1;
    padding: 2rem 1rem;
    min-height: calc(100vh - 64px);
}

.error-demo-paper {
    padding: 2rem;
    border-radius: 16px !important;
}

.demo-grid {
    margin-top: 2rem;
}

.demo-card {
    height: 100%;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.demo-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.error-alert {
    margin-bottom: 2rem !important;
}

.info-section {
    margin-top: 2rem;
}

.info-section ul {
    margin: 0.5rem 0 0 1.5rem;
}

.info-section li {
    margin: 0.25rem 0;
}

@media (max-width: 600px) {
    .error-demo-paper {
        padding: 1rem;
    }
    
    .demo-card {
        margin-bottom: 1rem;
    }
}
```

## 10. Обновление корневого макета с ErrorBoundary

**src/app/layout.tsx:**
```tsx
import type { Metadata } from 'next';
import { Roboto } from 'next/font/google';
import { AppRouterCacheProvider } from '@mui/material-nextjs/v14-appRouter';
import { ThemeProvider } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { Toaster } from 'react-hot-toast';
import theme from '@/theme';
import Header from '@/components/Header';
import LoadingSpinner from '@/components/LoadingSpinner';
import { AuthProvider } from '@/contexts/AuthContext';
import { LoadingProvider } from '@/contexts/LoadingContext';
import { ErrorBoundary } from '@/components/ErrorBoundary';
import './globals.css';

const roboto = Roboto({
    weight: ['300', '400', '500', '700'],
    subsets: ['latin', 'cyrillic'],
    display: 'swap',
    variable: '--font-roboto',
});

export const metadata: Metadata = {
    title: 'SampleApp Next.js',
    description: 'Демонстрационное приложение на Next.js',
};

export default function RootLayout({
    children,
}: {
    children: React.ReactNode;
}) {
    return (
        <html lang="ru" className={roboto.variable}>
            <body>
                <AppRouterCacheProvider>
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
                                <ErrorBoundary>
                                    <div className="app">
                                        <LoadingSpinner />
                                        <Header />
                                        <main className="main-content">
                                            {children}
                                        </main>
                                    </div>
                                </ErrorBoundary>
                            </AuthProvider>
                        </LoadingProvider>
                    </ThemeProvider>
                </AppRouterCacheProvider>
            </body>
        </html>
    );
}
```

## 11. Добавление ссылки на демо ошибок в Header

**src/components/Header.tsx:**
```tsx
// Добавить импорт
import BugReportIcon from '@mui/icons-material/BugReport';

// Добавить в навигационные кнопки
<Button
    component={Link}
    href="/error-demo"
    color="inherit"
    startIcon={<BugReportIcon />}
    className={pathname === '/error-demo' ? 'active' : ''}
>
    Ошибки
</Button>
```

## Тестирование функциональности

1. **HTTP ошибки**:
   - 404 - запрос несуществующего пользователя
   - 401 - попытка доступа без авторизации
   - Ошибки валидации при создании пользователя

2. **Сетевые ошибки**:
   - Отключите сервер и попробуйте выполнить запрос
   - Должно появиться сообщение о недоступности сервера

3. **Программные ошибки**:
   - Нажмите кнопку программной ошибки
   - ErrorBoundary должен показать страницу с ошибкой

4. **404 страница**:
   - Перейдите на несуществующий маршрут
   - Должна открыться красивая страница 404

## Сравнение Angular vs Next.js подходов для обработки ошибок

| Angular | Next.js |
|---------|---------|
| `HttpInterceptorFn` для ошибок | Axios error interceptor |
| `ErrorHandler` класс | `ErrorBoundary` компонент |
| `MatSnackBar` для уведомлений | `messageService` с toast |
| Кастомные страницы ошибок | `not-found.tsx`, `error-server` |
| `catchError` в RxJS | try/catch в async/await |
| `throwError` | `Promise.reject` |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint11
git checkout -b sprint11

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint11: Обработка ошибок"

# Переключение на master
git checkout master

# Ребейз sprint11 в master
git rebase sprint11
```

Эта реализация полностью воспроизводит функциональность Angular на Next.js с:
- Глобальным перехватчиком ошибок для HTTP запросов
- Централизованным сервисом обработки ошибок
- ErrorBoundary для критических ошибок
- Красивыми страницами 404 и 500
- Демонстрационной страницей со всеми типами ошибок
- Интеграцией с системой уведомлений