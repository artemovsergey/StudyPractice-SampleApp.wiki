В этом спринте мы создадим комплексную систему обработки ошибок с использованием interceptors, глобального обработчика и компонентов для отображения ошибок.

## 1. Установка дополнительных зависимостей

```bash
npm install react-native-vector-icons
npm install @react-native-async-storage/async-storage
npm install react-native-safe-area-context
npm install react-native-screens
npm install @react-navigation/native @react-navigation/native-stack
npm install react-native-gesture-handler
npm install react-native-modal
npm install axios

# Для iOS
cd ios && pod install && cd ..
```

## 2. Создание сервиса для обработки ошибок

**src/services/error.service.ts:**
```typescript
import { Alert, Platform } from 'react-native';
import { messageService } from './message.service';

export interface ErrorResponse {
    status: number;
    message: string;
    errors?: Record<string, string[]>;
    timestamp?: string;
    path?: string;
    stack?: string;
}

class ErrorService {
    private listeners: Array<(error: ErrorResponse) => void> = [];
    private errorCount: number = 0;
    private lastError: ErrorResponse | null = null;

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
                        messageService.error(validationErrors.join('\n'));
                    } else {
                        errorResponse.message = data.message || 'Неверный запрос';
                        messageService.error(errorResponse.message);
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

        // Сохраняем последнюю ошибку
        this.lastError = errorResponse;
        this.errorCount++;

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

## 3. Создание Error Interceptor для Axios

**src/interceptors/error.interceptor.ts:**
```typescript
import { AxiosError } from 'axios';
import { errorService } from '../services/error.service';
import { authService } from '../services/auth.service';
import { Platform } from 'react-native';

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
            
            // Здесь мы не делаем автоматический редирект,
            // так как это должно обрабатываться в компонентах
        }
    }

    return Promise.reject(error);
};
```

## 4. Создание компонента ErrorBoundary

**src/components/ErrorBoundary.tsx**
```tsx
import React, { Component, ErrorInfo, ReactNode } from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    ScrollView,
    Modal,
    SafeAreaView
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface Props {
    children: ReactNode;
    fallback?: ReactNode;
}

interface State {
    hasError: boolean;
    error: Error | null;
    errorInfo: ErrorInfo | null;
}

export class ErrorBoundary extends Component<Props, State> {
    constructor(props: Props) {
        super(props);
        this.state = {
            hasError: false,
            error: null,
            errorInfo: null
        };
    }

    static getDerivedStateFromError(error: Error): State {
        return {
            hasError: true,
            error,
            errorInfo: null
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
        this.setState({
            hasError: false,
            error: null,
            errorInfo: null
        });
    };

    render() {
        if (this.state.hasError) {
            if (this.props.fallback) {
                return this.props.fallback;
            }

            return (
                <SafeAreaView style={styles.container}>
                    <ScrollView contentContainerStyle={styles.content}>
                        <View style={styles.iconContainer}>
                            <Icon name="bug-report" size={80} color="#f44336" />
                        </View>

                        <Text style={styles.title}>Что-то пошло не так</Text>

                        <Text style={styles.message}>
                            Произошла критическая ошибка в приложении.
                        </Text>

                        {this.state.error && (
                            <View style={styles.errorDetails}>
                                <Text style={styles.errorText}>
                                    {this.state.error.toString()}
                                </Text>
                            </View>
                        )}

                        <View style={styles.actions}>
                            <TouchableOpacity
                                style={styles.reloadButton}
                                onPress={this.handleReload}
                            >
                                <Icon name="refresh" size={20} color="#fff" />
                                <Text style={styles.reloadButtonText}>
                                    Перезагрузить
                                </Text>
                            </TouchableOpacity>
                        </View>
                    </ScrollView>
                </SafeAreaView>
            );
        }

        return this.props.children;
    }
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    content: {
        flexGrow: 1,
        justifyContent: 'center',
        alignItems: 'center',
        padding: 20,
    },
    iconContainer: {
        marginBottom: 20,
    },
    title: {
        fontSize: 24,
        fontWeight: 'bold',
        color: '#333',
        marginBottom: 10,
        textAlign: 'center',
    },
    message: {
        fontSize: 16,
        color: '#666',
        marginBottom: 20,
        textAlign: 'center',
    },
    errorDetails: {
        backgroundColor: '#ffebee',
        borderRadius: 8,
        padding: 16,
        marginBottom: 20,
        width: '100%',
    },
    errorText: {
        fontSize: 12,
        color: '#f44336',
        fontFamily: Platform.OS === 'ios' ? 'Menlo' : 'monospace',
    },
    actions: {
        flexDirection: 'row',
        justifyContent: 'center',
    },
    reloadButton: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#3f51b5',
        paddingHorizontal: 24,
        paddingVertical: 12,
        borderRadius: 8,
        gap: 8,
    },
    reloadButtonText: {
        color: '#fff',
        fontSize: 16,
        fontWeight: '600',
    },
});
```

## 5. Создание компонента ErrorAlert

**src/components/ErrorAlert.tsx**
```tsx
import React, { useEffect, useRef } from 'react';
import {
    View,
    Text,
    StyleSheet,
    Animated,
    TouchableOpacity,
    Modal
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface ErrorAlertProps {
    visible: boolean;
    title?: string;
    message: string;
    details?: string;
    onClose: () => void;
    autoClose?: boolean;
    duration?: number;
}

export const ErrorAlert: React.FC<ErrorAlertProps> = ({
    visible,
    title = 'Ошибка',
    message,
    details,
    onClose,
    autoClose = true,
    duration = 5000
}) => {
    const [showDetails, setShowDetails] = React.useState(false);
    const fadeAnim = useRef(new Animated.Value(0)).current;
    const slideAnim = useRef(new Animated.Value(-100)).current;

    useEffect(() => {
        if (visible) {
            Animated.parallel([
                Animated.timing(fadeAnim, {
                    toValue: 1,
                    duration: 300,
                    useNativeDriver: true,
                }),
                Animated.spring(slideAnim, {
                    toValue: 0,
                    useNativeDriver: true,
                    friction: 8,
                }),
            ]).start();

            if (autoClose) {
                const timer = setTimeout(() => {
                    handleClose();
                }, duration);
                return () => clearTimeout(timer);
            }
        } else {
            fadeAnim.setValue(0);
            slideAnim.setValue(-100);
        }
    }, [visible]);

    const handleClose = () => {
        Animated.parallel([
            Animated.timing(fadeAnim, {
                toValue: 0,
                duration: 200,
                useNativeDriver: true,
            }),
            Animated.timing(slideAnim, {
                toValue: -100,
                duration: 200,
                useNativeDriver: true,
            }),
        ]).start(() => {
            onClose();
            setShowDetails(false);
        });
    };

    if (!visible) return null;

    return (
        <Modal
            transparent
            visible={visible}
            animationType="none"
            onRequestClose={handleClose}
        >
            <Animated.View style={[styles.overlay, { opacity: fadeAnim }]}>
                <Animated.View
                    style={[
                        styles.alert,
                        { transform: [{ translateY: slideAnim }] }
                    ]}
                >
                    <View style={styles.header}>
                        <View style={styles.titleContainer}>
                            <Icon name="error" size={24} color="#f44336" />
                            <Text style={styles.title}>{title}</Text>
                        </View>
                        <TouchableOpacity onPress={handleClose}>
                            <Icon name="close" size={20} color="#666" />
                        </TouchableOpacity>
                    </View>

                    <Text style={styles.message}>{message}</Text>

                    {details && (
                        <View style={styles.detailsContainer}>
                            <TouchableOpacity
                                style={styles.detailsHeader}
                                onPress={() => setShowDetails(!showDetails)}
                            >
                                <Text style={styles.detailsHeaderText}>
                                    {showDetails ? 'Скрыть детали' : 'Показать детали'}
                                </Text>
                                <Icon
                                    name={showDetails ? 'expand-less' : 'expand-more'}
                                    size={20}
                                    color="#666"
                                />
                            </TouchableOpacity>

                            {showDetails && (
                                <View style={styles.details}>
                                    <Text style={styles.detailsText}>{details}</Text>
                                </View>
                            )}
                        </View>
                    )}
                </Animated.View>
            </Animated.View>
        </Modal>
    );
};

const styles = StyleSheet.create({
    overlay: {
        flex: 1,
        backgroundColor: 'rgba(0, 0, 0, 0.5)',
        justifyContent: 'center',
        alignItems: 'center',
    },
    alert: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 20,
        width: '90%',
        maxWidth: 400,
        elevation: 5,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.25,
        shadowRadius: 4,
    },
    header: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        marginBottom: 16,
    },
    titleContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        gap: 8,
    },
    title: {
        fontSize: 18,
        fontWeight: '600',
        color: '#333',
    },
    message: {
        fontSize: 14,
        color: '#666',
        marginBottom: 16,
        lineHeight: 20,
    },
    detailsContainer: {
        marginTop: 8,
    },
    detailsHeader: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        paddingVertical: 8,
    },
    detailsHeaderText: {
        fontSize: 12,
        color: '#3f51b5',
    },
    details: {
        backgroundColor: '#f5f5f5',
        borderRadius: 8,
        padding: 12,
        marginTop: 8,
    },
    detailsText: {
        fontSize: 11,
        color: '#666',
        fontFamily: Platform.OS === 'ios' ? 'Menlo' : 'monospace',
    },
});
```

## 6. Создание страницы 404 (Not Found)

**src/screens/NotFoundScreen.tsx**
```tsx
import React from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    SafeAreaView
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface NotFoundScreenProps {
    navigation: any;
}

const NotFoundScreen: React.FC<NotFoundScreenProps> = ({ navigation }) => {
    return (
        <SafeAreaView style={styles.container}>
            <View style={styles.content}>
                <View style={styles.iconContainer}>
                    <Icon name="error-outline" size={120} color="#f44336" />
                </View>

                <Text style={styles.errorCode}>404</Text>

                <Text style={styles.title}>Страница не найдена</Text>

                <Text style={styles.message}>
                    Запрашиваемая страница не существует или была перемещена.
                </Text>

                <View style={styles.actions}>
                    <TouchableOpacity
                        style={styles.homeButton}
                        onPress={() => navigation.navigate('Home')}
                    >
                        <Icon name="home" size={20} color="#fff" />
                        <Text style={styles.homeButtonText}>На главную</Text>
                    </TouchableOpacity>

                    <TouchableOpacity
                        style={styles.backButton}
                        onPress={() => navigation.goBack()}
                    >
                        <Icon name="arrow-back" size={20} color="#3f51b5" />
                        <Text style={styles.backButtonText}>Назад</Text>
                    </TouchableOpacity>
                </View>
            </View>
        </SafeAreaView>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    content: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
        padding: 20,
    },
    iconContainer: {
        marginBottom: 20,
    },
    errorCode: {
        fontSize: 72,
        fontWeight: 'bold',
        color: '#f44336',
        marginBottom: 10,
    },
    title: {
        fontSize: 24,
        fontWeight: 'bold',
        color: '#333',
        marginBottom: 10,
        textAlign: 'center',
    },
    message: {
        fontSize: 16,
        color: '#666',
        marginBottom: 30,
        textAlign: 'center',
        lineHeight: 22,
    },
    actions: {
        flexDirection: 'row',
        gap: 12,
    },
    homeButton: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#3f51b5',
        paddingHorizontal: 20,
        paddingVertical: 12,
        borderRadius: 8,
        gap: 8,
    },
    homeButtonText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '600',
    },
    backButton: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#fff',
        paddingHorizontal: 20,
        paddingVertical: 12,
        borderRadius: 8,
        gap: 8,
        borderWidth: 1,
        borderColor: '#3f51b5',
    },
    backButtonText: {
        color: '#3f51b5',
        fontSize: 14,
        fontWeight: '600',
    },
});

export default NotFoundScreen;
```

## 7. Создание страницы 500 (Server Error)

**src/screens/ServerErrorScreen.tsx**
```tsx
import React from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    SafeAreaView,
    ScrollView
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface ServerErrorScreenProps {
    navigation: any;
    route: any;
}

const ServerErrorScreen: React.FC<ServerErrorScreenProps> = ({ navigation, route }) => {
    const { error, message } = route.params || {};
    const [showDetails, setShowDetails] = React.useState(false);

    return (
        <SafeAreaView style={styles.container}>
            <ScrollView contentContainerStyle={styles.content}>
                <View style={styles.iconContainer}>
                    <Icon name="warning" size={120} color="#f44336" />
                </View>

                <Text style={styles.errorCode}>500</Text>

                <Text style={styles.title}>Ошибка сервера</Text>

                <Text style={styles.message}>
                    Произошла внутренняя ошибка сервера. Пожалуйста, попробуйте позже.
                </Text>

                {error && (
                    <View style={styles.errorDetails}>
                        <TouchableOpacity
                            style={styles.detailsHeader}
                            onPress={() => setShowDetails(!showDetails)}
                        >
                            <Text style={styles.detailsHeaderText}>
                                {showDetails ? 'Скрыть детали' : 'Показать детали'}
                            </Text>
                            <Icon
                                name={showDetails ? 'expand-less' : 'expand-more'}
                                size={20}
                                color="#666"
                            />
                        </TouchableOpacity>

                        {showDetails && (
                            <View style={styles.details}>
                                <Text style={styles.detailsText}>
                                    Код ошибки: {error}
                                </Text>
                                {message && (
                                    <Text style={styles.detailsText}>
                                        Сообщение: {message}
                                    </Text>
                                )}
                            </View>
                        )}
                    </View>
                )}

                <View style={styles.actions}>
                    <TouchableOpacity
                        style={styles.homeButton}
                        onPress={() => navigation.navigate('Home')}
                    >
                        <Icon name="home" size={20} color="#fff" />
                        <Text style={styles.homeButtonText}>На главную</Text>
                    </TouchableOpacity>

                    <TouchableOpacity
                        style={styles.retryButton}
                        onPress={() => navigation.goBack()}
                    >
                        <Icon name="refresh" size={20} color="#3f51b5" />
                        <Text style={styles.retryButtonText}>Попробовать снова</Text>
                    </TouchableOpacity>
                </View>
            </ScrollView>
        </SafeAreaView>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    content: {
        flexGrow: 1,
        justifyContent: 'center',
        alignItems: 'center',
        padding: 20,
    },
    iconContainer: {
        marginBottom: 20,
    },
    errorCode: {
        fontSize: 72,
        fontWeight: 'bold',
        color: '#f44336',
        marginBottom: 10,
    },
    title: {
        fontSize: 24,
        fontWeight: 'bold',
        color: '#333',
        marginBottom: 10,
        textAlign: 'center',
    },
    message: {
        fontSize: 16,
        color: '#666',
        marginBottom: 30,
        textAlign: 'center',
        lineHeight: 22,
    },
    errorDetails: {
        width: '100%',
        marginBottom: 30,
    },
    detailsHeader: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'center',
        gap: 4,
        paddingVertical: 8,
    },
    detailsHeaderText: {
        fontSize: 14,
        color: '#3f51b5',
    },
    details: {
        backgroundColor: '#ffebee',
        borderRadius: 8,
        padding: 16,
        marginTop: 8,
    },
    detailsText: {
        fontSize: 12,
        color: '#f44336',
        marginBottom: 4,
        fontFamily: Platform.OS === 'ios' ? 'Menlo' : 'monospace',
    },
    actions: {
        flexDirection: 'row',
        gap: 12,
        flexWrap: 'wrap',
        justifyContent: 'center',
    },
    homeButton: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#3f51b5',
        paddingHorizontal: 20,
        paddingVertical: 12,
        borderRadius: 8,
        gap: 8,
    },
    homeButtonText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '600',
    },
    retryButton: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#fff',
        paddingHorizontal: 20,
        paddingVertical: 12,
        borderRadius: 8,
        gap: 8,
        borderWidth: 1,
        borderColor: '#3f51b5',
    },
    retryButtonText: {
        color: '#3f51b5',
        fontSize: 14,
        fontWeight: '600',
    },
});

export default ServerErrorScreen;
```

## 8. Создание экрана демонстрации ошибок

**src/screens/ErrorDemoScreen.tsx**
```tsx
import React, { useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    ScrollView,
    TouchableOpacity,
    TextInput,
    Alert
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import api from '../services/api.config';
import { errorService } from '../services/error.service';
import { messageService } from '../services/message.service';
import { ErrorAlert } from '../components/ErrorAlert';
import { useAuth } from '../contexts/AuthContext';

interface ErrorDemoScreenProps {
    navigation: any;
}

const ErrorDemoScreen: React.FC<ErrorDemoScreenProps> = ({ navigation }) => {
    const [error, setError] = useState<string | null>(null);
    const [errorDetails, setErrorDetails] = useState<string | null>(null);
    const [userId, setUserId] = useState('999999');
    const [errorAlertVisible, setErrorAlertVisible] = useState(false);
    const { logout } = useAuth();

    // Демонстрация 404 ошибки
    const triggerNotFound = async () => {
        try {
            await api.get(`/Users/${userId}`);
        } catch (err: any) {
            setError(err.response?.data?.message || 'Пользователь не найден');
            setErrorDetails(`Статус: ${err.response?.status}\nURL: ${err.config?.url}`);
            setErrorAlertVisible(true);
        }
    };

    // Демонстрация 401 ошибки
    const triggerUnauthorized = async () => {
        try {
            await api.get('/Users/admin');
        } catch (err: any) {
            setError(err.response?.data?.message || 'Не авторизован');
            setErrorDetails(`Статус: ${err.response?.status}\nСообщение: Требуется авторизация`);
            setErrorAlertVisible(true);
            
            // Через 2 секунды перенаправляем на вход
            setTimeout(() => {
                logout();
                navigation.navigate('Auth');
            }, 2000);
        }
    };

    // Демонстрация ошибки валидации
    const triggerValidationError = async () => {
        try {
            await api.post('/Users', {
                login: '',
                password: '123'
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
                setErrorAlertVisible(true);
                
                messageService.error(errorMessages.join('\n'));
            }
        }
    };

    // Демонстрация сетевой ошибки
    const triggerNetworkError = () => {
        errorService.handleError({
            request: {},
            message: 'Network Error'
        });
        setError('Сервер не отвечает');
        setErrorDetails('Проверьте подключение к сети и убедитесь, что сервер запущен');
        setErrorAlertVisible(true);
    };

    // Демонстрация программной ошибки
    const triggerProgramError = () => {
        try {
            throw new Error('Это тестовая программная ошибка');
        } catch (err: any) {
            setError(err.message);
            setErrorDetails(`Стек вызовов:\n${err.stack}`);
            setErrorAlertVisible(true);
        }
    };

    // Переход на несуществующий экран
    const goToNotFound = () => {
        navigation.navigate('NotFound' as never);
    };

    return (
        <ScrollView style={styles.container}>
            <View style={styles.content}>
                <View style={styles.header}>
                    <Icon name="bug-report" size={50} color="#f44336" />
                    <Text style={styles.title}>Демонстрация ошибок</Text>
                    <Text style={styles.subtitle}>
                        Нажмите на кнопки, чтобы увидеть различные типы ошибок
                    </Text>
                </View>

                <View style={styles.section}>
                    <Text style={styles.sectionTitle}>HTTP ошибки</Text>
                    
                    <View style={styles.card}>
                        <View style={styles.inputContainer}>
                            <Text style={styles.inputLabel}>ID пользователя:</Text>
                            <TextInput
                                style={styles.input}
                                value={userId}
                                onChangeText={setUserId}
                                keyboardType="numeric"
                                placeholder="Введите ID"
                            />
                        </View>

                        <TouchableOpacity
                            style={[styles.button, styles.errorButton]}
                            onPress={triggerNotFound}
                        >
                            <Icon name="error" size={20} color="#fff" />
                            <Text style={styles.buttonText}>404 Not Found</Text>
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={[styles.button, styles.warningButton]}
                            onPress={triggerUnauthorized}
                        >
                            <Icon name="lock" size={20} color="#fff" />
                            <Text style={styles.buttonText}>401 Unauthorized</Text>
                        </TouchableOpacity>
                    </View>
                </View>

                <View style={styles.section}>
                    <Text style={styles.sectionTitle}>Ошибки валидации</Text>
                    
                    <View style={styles.card}>
                        <TouchableOpacity
                            style={[styles.button, styles.warningButton]}
                            onPress={triggerValidationError}
                        >
                            <Icon name="warning" size={20} color="#fff" />
                            <Text style={styles.buttonText}>Ошибка валидации</Text>
                        </TouchableOpacity>
                    </View>
                </View>

                <View style={styles.section}>
                    <Text style={styles.sectionTitle}>Сетевые ошибки</Text>
                    
                    <View style={styles.card}>
                        <TouchableOpacity
                            style={[styles.button, styles.infoButton]}
                            onPress={triggerNetworkError}
                        >
                            <Icon name="wifi-off" size={20} color="#fff" />
                            <Text style={styles.buttonText}>Ошибка сети</Text>
                        </TouchableOpacity>
                    </View>
                </View>

                <View style={styles.section}>
                    <Text style={styles.sectionTitle}>Программные ошибки</Text>
                    
                    <View style={styles.card}>
                        <TouchableOpacity
                            style={[styles.button, styles.secondaryButton]}
                            onPress={triggerProgramError}
                        >
                            <Icon name="bug-report" size={20} color="#fff" />
                            <Text style={styles.buttonText}>Программная ошибка</Text>
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={[styles.button, styles.outlineButton]}
                            onPress={goToNotFound}
                        >
                            <Icon name="error-outline" size={20} color="#3f51b5" />
                            <Text style={[styles.buttonText, styles.outlineButtonText]}>
                                404 - Страница не найдена
                            </Text>
                        </TouchableOpacity>
                    </View>
                </View>

                <View style={styles.infoCard}>
                    <Icon name="info" size={20} color="#2196f3" />
                    <Text style={styles.infoText}>
                        Все ошибки перехватываются глобальным обработчиком и отображаются через систему уведомлений.
                    </Text>
                </View>

                {/* Компонент для отображения ошибок */}
                <ErrorAlert
                    visible={errorAlertVisible}
                    title="Произошла ошибка"
                    message={error || ''}
                    details={errorDetails || undefined}
                    onClose={() => setErrorAlertVisible(false)}
                    autoClose={true}
                />
            </View>
        </ScrollView>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    content: {
        padding: 16,
    },
    header: {
        alignItems: 'center',
        marginBottom: 24,
    },
    title: {
        fontSize: 24,
        fontWeight: 'bold',
        color: '#333',
        marginTop: 12,
        marginBottom: 8,
    },
    subtitle: {
        fontSize: 14,
        color: '#666',
        textAlign: 'center',
    },
    section: {
        marginBottom: 20,
    },
    sectionTitle: {
        fontSize: 18,
        fontWeight: '600',
        color: '#333',
        marginBottom: 12,
    },
    card: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
        gap: 12,
    },
    inputContainer: {
        marginBottom: 8,
    },
    inputLabel: {
        fontSize: 14,
        color: '#666',
        marginBottom: 4,
    },
    input: {
        borderWidth: 1,
        borderColor: '#ddd',
        borderRadius: 8,
        padding: 12,
        fontSize: 16,
        color: '#333',
    },
    button: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'center',
        padding: 14,
        borderRadius: 8,
        gap: 8,
    },
    errorButton: {
        backgroundColor: '#f44336',
    },
    warningButton: {
        backgroundColor: '#ff9800',
    },
    infoButton: {
        backgroundColor: '#2196f3',
    },
    secondaryButton: {
        backgroundColor: '#9c27b0',
    },
    outlineButton: {
        backgroundColor: '#fff',
        borderWidth: 1,
        borderColor: '#3f51b5',
    },
    buttonText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '600',
    },
    outlineButtonText: {
        color: '#3f51b5',
    },
    infoCard: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#e3f2fd',
        borderRadius: 12,
        padding: 16,
        marginTop: 16,
        gap: 12,
    },
    infoText: {
        flex: 1,
        fontSize: 14,
        color: '#2196f3',
        lineHeight: 20,
    },
});

export default ErrorDemoScreen;
```

## 9. Обновление навигации

**src/App.tsx:**
```tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { StatusBar } from 'react-native';

import { AuthProvider } from './contexts/AuthContext';
import { LoadingOverlay } from './components/LoadingOverlay';
import { ErrorBoundary } from './components/ErrorBoundary';
import HomeScreen from './screens/HomeScreen';
import UsersScreen from './screens/UsersScreen';
import UsersAdvancedScreen from './screens/UsersAdvancedScreen';
import UsersServerPaginationScreen from './screens/UsersServerPaginationScreen';
import ProfileScreen from './screens/ProfileScreen';
import EditProfileScreen from './screens/EditProfileScreen';
import AuthScreen from './screens/AuthScreen';
import SignScreen from './screens/SignScreen';
import LoadingDemoScreen from './screens/LoadingDemoScreen';
import ErrorDemoScreen from './screens/ErrorDemoScreen';
import NotFoundScreen from './screens/NotFoundScreen';
import ServerErrorScreen from './screens/ServerErrorScreen';
import Header from './components/Header';

export type RootStackParamList = {
    Home: undefined;
    Users: undefined;
    UsersAdvanced: undefined;
    UsersServerPagination: undefined;
    Profile: { userId: number };
    Edit: { userId: number };
    Auth: { registered?: boolean; returnUrl?: string } | undefined;
    Sign: undefined;
    LoadingDemo: undefined;
    ErrorDemo: undefined;
    NotFound: undefined;
    ServerError: { error?: string; message?: string } | undefined;
};

const Stack = createNativeStackNavigator<RootStackParamList>();

const App: React.FC = () => {
    return (
        <SafeAreaProvider>
            <StatusBar backgroundColor="#3f51b5" barStyle="light-content" />
            <ErrorBoundary>
                <AuthProvider>
                    <NavigationContainer>
                        <LoadingOverlay text="Загрузка..." showProgress />
                        <Stack.Navigator
                            screenOptions={({ navigation, route }) => ({
                                header: () => (
                                    <Header
                                        navigation={navigation}
                                        showBack={route.name !== 'Home'}
                                        title={route.name === 'Home' ? 'Главная' : 
                                               route.name === 'Users' ? 'Пользователи' :
                                               route.name === 'UsersAdvanced' ? 'Расширенный' :
                                               route.name === 'UsersServerPagination' ? 'Серверная пагинация' :
                                               route.name === 'Profile' ? 'Профиль' :
                                               route.name === 'Edit' ? 'Редактирование' :
                                               route.name === 'Auth' ? 'Вход' : 
                                               route.name === 'Sign' ? 'Регистрация' : 
                                               route.name === 'LoadingDemo' ? 'Демо лоадера' :
                                               route.name === 'ErrorDemo' ? 'Демо ошибок' :
                                               route.name === 'NotFound' ? '404' :
                                               route.name === 'ServerError' ? '500' : 
                                               'SampleApp'}
                                    />
                                ),
                            })}
                        >
                            <Stack.Screen name="Home" component={HomeScreen} />
                            <Stack.Screen name="Users" component={UsersScreen} />
                            <Stack.Screen name="UsersAdvanced" component={UsersAdvancedScreen} />
                            <Stack.Screen name="UsersServerPagination" component={UsersServerPaginationScreen} />
                            <Stack.Screen name="Profile" component={ProfileScreen} />
                            <Stack.Screen name="Edit" component={EditProfileScreen} />
                            <Stack.Screen name="Auth" component={AuthScreen} />
                            <Stack.Screen name="Sign" component={SignScreen} />
                            <Stack.Screen name="LoadingDemo" component={LoadingDemoScreen} />
                            <Stack.Screen name="ErrorDemo" component={ErrorDemoScreen} />
                            <Stack.Screen name="NotFound" component={NotFoundScreen} />
                            <Stack.Screen name="ServerError" component={ServerErrorScreen} />
                        </Stack.Navigator>
                    </NavigationContainer>
                </AuthProvider>
            </ErrorBoundary>
        </SafeAreaProvider>
    );
};

export default App;
```

## 10. Обновление HomeScreen с ссылкой на демо ошибок

**src/screens/HomeScreen.tsx:**
```tsx
// Добавить в featuresContainer:
<TouchableOpacity
    style={styles.featureItem}
    onPress={() => navigation.navigate('ErrorDemo')}
>
    <Icon name="bug-report" size={24} color="#f44336" />
    <View style={styles.featureTextContainer}>
        <Text style={styles.featureTitle}>Демо ошибок</Text>
        <Text style={styles.featureDescription}>
            Тестирование обработки различных ошибок
        </Text>
    </View>
    <Icon name="chevron-right" size={24} color="#999" />
</TouchableOpacity>
```

## Тестирование функциональности

1. **HTTP ошибки**:
   - 404 - запрос несуществующего пользователя
   - 401 - попытка доступа без авторизации
   - Ошибки валидации при создании пользователя

2. **Сетевые ошибки**:
   - Имитация отсутствия соединения с сервером
   - Появляется соответствующее уведомление

3. **Программные ошибки**:
   - Генерация исключения в коде
   - ErrorBoundary показывает страницу с ошибкой

4. **404 страница**:
   - Переход на несуществующий экран
   - Отображается красивая страница с ошибкой

5. **500 страница**:
   - Имитация ошибки сервера
   - Показывается с деталями ошибки

## Сравнение Angular vs React Native подходов для обработки ошибок

| Angular | React Native |
|---------|--------------|
| `HttpInterceptorFn` | Axios error interceptor |
| `ErrorHandler` класс | `ErrorBoundary` компонент |
| `MatSnackBar` | `Alert.alert()` + кастомные модалки |
| Кастомные страницы ошибок | Отдельные экраны для ошибок |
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

Эта реализация полностью воспроизводит функциональность Angular на React Native с:
- Глобальным перехватчиком ошибок для HTTP запросов
- Централизованным сервисом обработки ошибок
- ErrorBoundary для критических ошибок
- Красивыми экранами для 404 и 500 ошибок
- Демонстрационным экраном со всеми типами ошибок
- Интеграцией с системой уведомлений