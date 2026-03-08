# Перевод Sprint 4 (Loading Interceptor) на React Native

В этом спринте мы создадим глобальный индикатор загрузки для отслеживания HTTP запросов.

## 1. Установка дополнительных зависимостей

```bash
npm install axios
npm install react-native-vector-icons
npm install @react-native-async-storage/async-storage

# Для iOS
cd ios && pod install && cd ..
```

## 2. Создание сервиса для управления состоянием загрузки

**src/services/loading.service.ts:**
```typescript
type LoadingListener = (isLoading: boolean) => void;

class LoadingService {
    private listeners: LoadingListener[] = [];
    private isLoading = false;
    private requestCount = 0;
    private pendingRequests: Map<string, number> = new Map();

    show(requestId?: string) {
        if (requestId) {
            const count = this.pendingRequests.get(requestId) || 0;
            this.pendingRequests.set(requestId, count + 1);
        }

        this.requestCount++;
        if (!this.isLoading) {
            this.isLoading = true;
            this.notifyListeners();
        }
    }

    hide(requestId?: string) {
        if (requestId) {
            const count = this.pendingRequests.get(requestId) || 0;
            if (count > 1) {
                this.pendingRequests.set(requestId, count - 1);
            } else {
                this.pendingRequests.delete(requestId);
            }
        }

        this.requestCount--;
        if (this.requestCount <= 0) {
            this.requestCount = 0;
            this.isLoading = false;
            this.notifyListeners();
        }
    }

    getLoadingState(): boolean {
        return this.isLoading;
    }

    getRequestCount(): number {
        return this.requestCount;
    }

    subscribe(listener: LoadingListener) {
        this.listeners.push(listener);
        listener(this.isLoading);
        return () => {
            this.listeners = this.listeners.filter(l => l !== listener);
        };
    }

    private notifyListeners() {
        this.listeners.forEach(listener => listener(this.isLoading));
    }

    reset() {
        this.requestCount = 0;
        this.pendingRequests.clear();
        this.isLoading = false;
        this.notifyListeners();
    }
}

export const loadingService = new LoadingService();
```

## 3. Создание интерцепторов для Axios

**src/interceptors/loading.interceptor.ts:**
```typescript
import { AxiosError, InternalAxiosRequestConfig, AxiosResponse } from 'axios';
import { loadingService } from '@/services/loading.service';
import { Platform } from 'react-native';

// Генерация уникального ID для запроса
const generateRequestId = (config: InternalAxiosRequestConfig): string => {
    return `${config.method}-${config.url}-${Date.now()}`;
};

// Интерцептор для запросов
export const requestInterceptor = (config: InternalAxiosRequestConfig) => {
    const requestId = generateRequestId(config);
    config.headers = config.headers || {};
    config.headers['X-Request-ID'] = requestId;
    
    // Не показываем лоадер для определенных типов запросов
    const skipLoading = config.headers['X-Skip-Loading'] === 'true';
    
    if (!skipLoading) {
        loadingService.show(requestId);
        
        // Добавляем задержку для демонстрации (как в Angular примере)
        if (__DEV__) {
            return new Promise(resolve => {
                setTimeout(() => resolve(config), 500);
            });
        }
    }
    
    return config;
};

// Интерцептор для ответов
export const responseInterceptor = (response: AxiosResponse) => {
    const requestId = response.config.headers?.['X-Request-ID'] as string;
    const skipLoading = response.config.headers?.['X-Skip-Loading'] === 'true';
    
    if (!skipLoading && requestId) {
        // Добавляем задержку в 1 секунду как в Angular примере
        setTimeout(() => {
            loadingService.hide(requestId);
        }, 1000);
    }
    
    return response;
};

// Интерцептор для ошибок
export const errorInterceptor = (error: AxiosError) => {
    const requestId = error.config?.headers?.['X-Request-ID'] as string;
    const skipLoading = error.config?.headers?.['X-Skip-Loading'] === 'true';
    
    if (!skipLoading && requestId) {
        setTimeout(() => {
            loadingService.hide(requestId);
        }, 1000);
    }
    
    return Promise.reject(error);
};
```

## 4. Обновление конфигурации Axios с интерцепторами

**src/services/api.config.ts:**
```typescript
import axios from 'axios';
import { Platform } from 'react-native';
import { environment, environmentAndroid } from '../environments/environment';
import { 
    requestInterceptor, 
    responseInterceptor, 
    errorInterceptor 
} from '../interceptors/loading.interceptor';
import { errorInterceptor as httpErrorInterceptor } from '../interceptors/error.interceptor';

// Выбор правильного URL в зависимости от платформы
const getBaseUrl = () => {
    if (Platform.OS === 'android') {
        return environmentAndroid.api;
    }
    return environment.api;
};

const api = axios.create({
    baseURL: getBaseUrl(),
    headers: {
        'Content-Type': 'application/json',
    },
    timeout: 30000, // Увеличиваем таймаут для мобильных сетей
});

// Request interceptors
api.interceptors.request.use(requestInterceptor);
api.interceptors.request.use((config) => {
    // Добавляем токен авторизации если есть
    // В React Native используем AsyncStorage
    return config;
});

// Response interceptors
api.interceptors.response.use(
    (response) => {
        responseInterceptor(response);
        return response;
    },
    (error) => {
        errorInterceptor(error);
        return httpErrorInterceptor(error);
    }
);

export default api;
```

## 5. Создание компонента LoadingOverlay

**src/components/LoadingOverlay.tsx:**
```tsx
import React, { useEffect, useRef } from 'react';
import {
    View,
    Text,
    StyleSheet,
    Modal,
    Animated,
    Easing,
    ActivityIndicator
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { loadingService } from '../services/loading.service';

interface LoadingOverlayProps {
    text?: string;
    showProgress?: boolean;
}

export const LoadingOverlay: React.FC<LoadingOverlayProps> = ({ 
    text = 'Загрузка...',
    showProgress = false 
}) => {
    const [visible, setVisible] = React.useState(false);
    const [requestCount, setRequestCount] = React.useState(0);
    const fadeAnim = useRef(new Animated.Value(0)).current;
    const scaleAnim = useRef(new Animated.Value(0.8)).current;
    const rotateAnim = useRef(new Animated.Value(0)).current;

    useEffect(() => {
        const unsubscribe = loadingService.subscribe((isLoading) => {
            setVisible(isLoading);
            setRequestCount(loadingService.getRequestCount());
            
            if (isLoading) {
                Animated.parallel([
                    Animated.timing(fadeAnim, {
                        toValue: 1,
                        duration: 300,
                        useNativeDriver: true,
                        easing: Easing.ease,
                    }),
                    Animated.spring(scaleAnim, {
                        toValue: 1,
                        friction: 8,
                        tension: 40,
                        useNativeDriver: true,
                    }),
                ]).start();
                
                Animated.loop(
                    Animated.timing(rotateAnim, {
                        toValue: 1,
                        duration: 2000,
                        useNativeDriver: true,
                        easing: Easing.linear,
                    })
                ).start();
            } else {
                Animated.parallel([
                    Animated.timing(fadeAnim, {
                        toValue: 0,
                        duration: 200,
                        useNativeDriver: true,
                    }),
                    Animated.timing(scaleAnim, {
                        toValue: 0.8,
                        duration: 200,
                        useNativeDriver: true,
                    }),
                ]).start(() => {
                    rotateAnim.setValue(0);
                });
            }
        });

        return () => {
            unsubscribe();
        };
    }, []);

    const spin = rotateAnim.interpolate({
        inputRange: [0, 1],
        outputRange: ['0deg', '360deg'],
    });

    if (!visible) return null;

    return (
        <Modal
            transparent
            animationType="none"
            visible={visible}
            onRequestClose={() => {}}
        >
            <View style={styles.overlay}>
                <Animated.View 
                    style={[
                        styles.container,
                        {
                            opacity: fadeAnim,
                            transform: [{ scale: scaleAnim }]
                        }
                    ]}
                >
                    <Animated.View style={{ transform: [{ rotate: spin }] }}>
                        <Icon name="autorenew" size={50} color="#3f51b5" />
                    </Animated.View>
                    
                    <Text style={styles.text}>{text}</Text>
                    
                    {showProgress && requestCount > 1 && (
                        <View style={styles.progressContainer}>
                            <Text style={styles.progressText}>
                                Выполняется запросов: {requestCount}
                            </Text>
                            <View style={styles.progressBar}>
                                {Array.from({ length: requestCount }).map((_, i) => (
                                    <View key={i} style={styles.progressDot} />
                                ))}
                            </View>
                        </View>
                    )}
                </Animated.View>
            </View>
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
    container: {
        backgroundColor: '#fff',
        borderRadius: 16,
        padding: 24,
        alignItems: 'center',
        elevation: 5,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.25,
        shadowRadius: 4,
        minWidth: 200,
    },
    text: {
        fontSize: 16,
        color: '#333',
        marginTop: 16,
        fontWeight: '500',
    },
    progressContainer: {
        marginTop: 12,
        alignItems: 'center',
    },
    progressText: {
        fontSize: 12,
        color: '#666',
        marginBottom: 8,
    },
    progressBar: {
        flexDirection: 'row',
        gap: 4,
    },
    progressDot: {
        width: 8,
        height: 8,
        borderRadius: 4,
        backgroundColor: '#3f51b5',
    },
});
```

## 6. Создание компонента LoadingSpinner для локальной загрузки

**src/components/LoadingSpinner.tsx:**
```tsx
import React from 'react';
import {
    View,
    ActivityIndicator,
    StyleSheet,
    Text
} from 'react-native';

interface LoadingSpinnerProps {
    size?: 'small' | 'large';
    color?: string;
    text?: string;
    fullScreen?: boolean;
}

export const LoadingSpinner: React.FC<LoadingSpinnerProps> = ({
    size = 'large',
    color = '#3f51b5',
    text,
    fullScreen = false
}) => {
    if (fullScreen) {
        return (
            <View style={styles.fullScreen}>
                <ActivityIndicator size={size} color={color} />
                {text && <Text style={styles.text}>{text}</Text>}
            </View>
        );
    }

    return (
        <View style={styles.container}>
            <ActivityIndicator size={size} color={color} />
            {text && <Text style={styles.text}>{text}</Text>}
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        padding: 20,
        alignItems: 'center',
        justifyContent: 'center',
    },
    fullScreen: {
        flex: 1,
        alignItems: 'center',
        justifyContent: 'center',
        backgroundColor: '#fff',
    },
    text: {
        fontSize: 14,
        color: '#666',
        marginTop: 8,
    },
});
```

## 7. Создание компонента для демонстрации загрузки

**src/components/LoadingDemo.tsx:**
```tsx
import React, { useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    ScrollView,
    Alert
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { usersService } from '../services/users.service';
import { LoadingSpinner } from './LoadingSpinner';
import { loadingService } from '../services/loading.service';

interface LoadingDemoProps {
    navigation: any;
}

export const LoadingDemo: React.FC<LoadingDemoProps> = ({ navigation }) => {
    const [localLoading, setLocalLoading] = useState(false);
    const [result, setResult] = useState<string | null>(null);

    const simulateRequest = async () => {
        setLocalLoading(true);
        setResult(null);
        
        try {
            await usersService.getAll();
            setResult('Данные успешно загружены!');
        } catch (error) {
            setResult('Ошибка при загрузке данных');
        } finally {
            setLocalLoading(false);
        }
    };

    const simulateMultipleRequests = async () => {
        setLocalLoading(true);
        setResult(null);
        
        try {
            await Promise.all([
                usersService.getAll(),
                usersService.get(1),
                usersService.getAll()
            ]);
            setResult('Все запросы выполнены успешно!');
        } catch (error) {
            setResult('Ошибка при выполнении запросов');
        } finally {
            setLocalLoading(false);
        }
    };

    const checkLoadingState = () => {
        Alert.alert(
            'Состояние загрузки',
            `Активных запросов: ${loadingService.getRequestCount()}\n` +
            `Лоадер активен: ${loadingService.getLoadingState() ? 'Да' : 'Нет'}`
        );
    };

    return (
        <ScrollView style={styles.container}>
            <View style={styles.content}>
                <View style={styles.header}>
                    <Icon name="hourglass-empty" size={50} color="#3f51b5" />
                    <Text style={styles.title}>Демонстрация лоадера</Text>
                    <Text style={styles.subtitle}>
                        Глобальный индикатор загрузки для HTTP запросов
                    </Text>
                </View>

                <View style={styles.infoCard}>
                    <Text style={styles.infoTitle}>Как это работает</Text>
                    <View style={styles.infoItem}>
                        <Icon name="check-circle" size={16} color="#4caf50" />
                        <Text style={styles.infoText}>
                            При каждом HTTP запросе счетчик увеличивается
                        </Text>
                    </View>
                    <View style={styles.infoItem}>
                        <Icon name="check-circle" size={16} color="#4caf50" />
                        <Text style={styles.infoText}>
                            При первом запросе появляется лоадер
                        </Text>
                    </View>
                    <View style={styles.infoItem}>
                        <Icon name="check-circle" size={16} color="#4caf50" />
                        <Text style={styles.infoText}>
                            После завершения всех запросов лоадер скрывается с задержкой
                        </Text>
                    </View>
                </View>

                <View style={styles.actions}>
                    <TouchableOpacity
                        style={[styles.button, localLoading && styles.buttonDisabled]}
                        onPress={simulateRequest}
                        disabled={localLoading}
                    >
                        {localLoading ? (
                            <ActivityIndicator color="#fff" size="small" />
                        ) : (
                            <>
                                <Icon name="cloud-download" size={20} color="#fff" />
                                <Text style={styles.buttonText}>Загрузить данные</Text>
                            </>
                        )}
                    </TouchableOpacity>

                    <TouchableOpacity
                        style={[styles.button, styles.buttonSecondary, localLoading && styles.buttonDisabled]}
                        onPress={simulateMultipleRequests}
                        disabled={localLoading}
                    >
                        <Icon name="cloud-queue" size={20} color="#fff" />
                        <Text style={styles.buttonText}>Множественные запросы</Text>
                    </TouchableOpacity>

                    <TouchableOpacity
                        style={[styles.button, styles.buttonInfo]}
                        onPress={checkLoadingState}
                    >
                        <Icon name="info" size={20} color="#fff" />
                        <Text style={styles.buttonText}>Проверить состояние</Text>
                    </TouchableOpacity>
                </View>

                {result && (
                    <View style={[styles.resultCard, result.includes('Ошибка') ? styles.errorCard : styles.successCard]}>
                        <Icon 
                            name={result.includes('Ошибка') ? 'error' : 'check-circle'} 
                            size={24} 
                            color={result.includes('Ошибка') ? '#f44336' : '#4caf50'} 
                        />
                        <Text style={[
                            styles.resultText,
                            result.includes('Ошибка') ? styles.errorText : styles.successText
                        ]}>
                            {result}
                        </Text>
                    </View>
                )}

                <View style={styles.statsCard}>
                    <Text style={styles.statsTitle}>Текущая статистика</Text>
                    <View style={styles.statsRow}>
                        <Text>Активных запросов:</Text>
                        <Text style={styles.statsValue}>{loadingService.getRequestCount()}</Text>
                    </View>
                    <View style={styles.statsRow}>
                        <Text>Состояние лоадера:</Text>
                        <Text style={[
                            styles.statsValue,
                            { color: loadingService.getLoadingState() ? '#4caf50' : '#f44336' }
                        ]}>
                            {loadingService.getLoadingState() ? 'Активен' : 'Не активен'}
                        </Text>
                    </View>
                </View>

                <TouchableOpacity
                    style={styles.navButton}
                    onPress={() => navigation.navigate('Users')}
                >
                    <Icon name="people" size={20} color="#3f51b5" />
                    <Text style={styles.navButtonText}>Перейти к пользователям</Text>
                    <Icon name="chevron-right" size={20} color="#3f51b5" />
                </TouchableOpacity>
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
    infoCard: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
        marginBottom: 16,
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    infoTitle: {
        fontSize: 16,
        fontWeight: '600',
        color: '#333',
        marginBottom: 12,
    },
    infoItem: {
        flexDirection: 'row',
        alignItems: 'center',
        marginBottom: 8,
        gap: 8,
    },
    infoText: {
        fontSize: 14,
        color: '#666',
        flex: 1,
    },
    actions: {
        marginBottom: 16,
    },
    button: {
        backgroundColor: '#3f51b5',
        borderRadius: 8,
        height: 48,
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'center',
        marginBottom: 12,
        gap: 8,
    },
    buttonSecondary: {
        backgroundColor: '#f50057',
    },
    buttonInfo: {
        backgroundColor: '#2196f3',
    },
    buttonDisabled: {
        opacity: 0.6,
    },
    buttonText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '600',
    },
    resultCard: {
        flexDirection: 'row',
        alignItems: 'center',
        padding: 16,
        borderRadius: 8,
        marginBottom: 16,
        gap: 12,
    },
    successCard: {
        backgroundColor: '#e8f5e8',
    },
    errorCard: {
        backgroundColor: '#ffebee',
    },
    resultText: {
        fontSize: 14,
        flex: 1,
    },
    successText: {
        color: '#4caf50',
    },
    errorText: {
        color: '#f44336',
    },
    statsCard: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
        marginBottom: 16,
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    statsTitle: {
        fontSize: 16,
        fontWeight: '600',
        color: '#333',
        marginBottom: 12,
    },
    statsRow: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        marginBottom: 8,
    },
    statsValue: {
        fontWeight: '600',
    },
    navButton: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    navButtonText: {
        fontSize: 16,
        color: '#3f51b5',
        fontWeight: '500',
    },
});
```

## 8. Создание экрана для демонстрации лоадера

**src/screens/LoadingDemoScreen.tsx:**
```tsx
import React from 'react';
import { View, StyleSheet } from 'react-native';
import { LoadingDemo } from '../components/LoadingDemo';

interface LoadingDemoScreenProps {
    navigation: any;
}

const LoadingDemoScreen: React.FC<LoadingDemoScreenProps> = ({ navigation }) => {
    return (
        <View style={styles.container}>
            <LoadingDemo navigation={navigation} />
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
});

export default LoadingDemoScreen;
```

## 9. Обновление главного компонента App с LoadingOverlay

**src/App.tsx:**
```tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { StatusBar } from 'react-native';

import { AuthProvider } from './contexts/AuthContext';
import { LoadingOverlay } from './components/LoadingOverlay';
import HomeScreen from './screens/HomeScreen';
import UsersScreen from './screens/UsersScreen';
import AuthScreen from './screens/AuthScreen';
import SignScreen from './screens/SignScreen';
import LoadingDemoScreen from './screens/LoadingDemoScreen';
import Header from './components/Header';

export type RootStackParamList = {
    Home: undefined;
    Users: undefined;
    Auth: { registered?: boolean } | undefined;
    Sign: undefined;
    LoadingDemo: undefined;
};

const Stack = createNativeStackNavigator<RootStackParamList>();

const App: React.FC = () => {
    return (
        <SafeAreaProvider>
            <StatusBar backgroundColor="#3f51b5" barStyle="light-content" />
            <AuthProvider>
                <NavigationContainer>
                    <LoadingOverlay text="Загрузка данных..." showProgress />
                    <Stack.Navigator
                        screenOptions={({ navigation, route }) => ({
                            header: () => (
                                <Header
                                    navigation={navigation}
                                    showBack={route.name !== 'Home'}
                                    title={route.name === 'Home' ? 'Главная' : 
                                           route.name === 'Users' ? 'Пользователи' :
                                           route.name === 'Auth' ? 'Вход' : 
                                           route.name === 'Sign' ? 'Регистрация' : 
                                           'Демо лоадера'}
                                />
                            ),
                        })}
                    >
                        <Stack.Screen name="Home" component={HomeScreen} />
                        <Stack.Screen name="Users" component={UsersScreen} />
                        <Stack.Screen name="Auth" component={AuthScreen} />
                        <Stack.Screen name="Sign" component={SignScreen} />
                        <Stack.Screen name="LoadingDemo" component={LoadingDemoScreen} />
                    </Stack.Navigator>
                </NavigationContainer>
            </AuthProvider>
        </SafeAreaProvider>
    );
};

export default App;
```

## 10. Обновление экрана Home с ссылкой на демо лоадера

**src/screens/HomeScreen.tsx:**
```tsx
import React from 'react';
import {
    View,
    Text,
    StyleSheet,
    ScrollView,
    TouchableOpacity,
    Dimensions
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useAuth } from '../contexts/AuthContext';

const { width } = Dimensions.get('window');

interface HomeScreenProps {
    navigation: any;
}

const HomeScreen: React.FC<HomeScreenProps> = ({ navigation }) => {
    const { currentUser } = useAuth();

    return (
        <ScrollView style={styles.container}>
            <View style={styles.content}>
                <View style={styles.welcomeCard}>
                    <Icon name="waving-hand" size={60} color="#3f51b5" />
                    {currentUser ? (
                        <>
                            <Text style={styles.welcomeTitle}>
                                Добро пожаловать, {currentUser.login}!
                            </Text>
                            <Text style={styles.welcomeText}>
                                ID: {currentUser.id} • {currentUser.name || 'Без имени'}
                            </Text>
                        </>
                    ) : (
                        <>
                            <Text style={styles.welcomeTitle}>Добро пожаловать!</Text>
                            <Text style={styles.welcomeText}>
                                Войдите или зарегистрируйтесь чтобы продолжить
                            </Text>
                        </>
                    )}
                </View>

                <View style={styles.infoCard}>
                    <Text style={styles.infoTitle}>О приложении</Text>
                    <Text style={styles.infoText}>
                        SampleApp.RN - мобильная версия приложения для управления пользователями.
                    </Text>
                </View>

                <View style={styles.featuresContainer}>
                    <Text style={styles.featuresTitle}>Возможности:</Text>
                    
                    {currentUser ? (
                        <>
                            <TouchableOpacity
                                style={styles.featureItem}
                                onPress={() => navigation.navigate('Users')}
                            >
                                <Icon name="people" size={24} color="#3f51b5" />
                                <View style={styles.featureTextContainer}>
                                    <Text style={styles.featureTitle}>Пользователи</Text>
                                    <Text style={styles.featureDescription}>
                                        Просмотр списка пользователей
                                    </Text>
                                </View>
                                <Icon name="chevron-right" size={24} color="#999" />
                            </TouchableOpacity>

                            <TouchableOpacity
                                style={styles.featureItem}
                                onPress={() => navigation.navigate('LoadingDemo')}
                            >
                                <Icon name="hourglass-empty" size={24} color="#3f51b5" />
                                <View style={styles.featureTextContainer}>
                                    <Text style={styles.featureTitle}>Демо лоадера</Text>
                                    <Text style={styles.featureDescription}>
                                        Тестирование глобального индикатора загрузки
                                    </Text>
                                </View>
                                <Icon name="chevron-right" size={24} color="#999" />
                            </TouchableOpacity>
                        </>
                    ) : (
                        <>
                            <TouchableOpacity
                                style={styles.featureItem}
                                onPress={() => navigation.navigate('Auth')}
                            >
                                <Icon name="login" size={24} color="#3f51b5" />
                                <View style={styles.featureTextContainer}>
                                    <Text style={styles.featureTitle}>Вход</Text>
                                    <Text style={styles.featureDescription}>
                                        Авторизуйтесь в системе
                                    </Text>
                                </View>
                                <Icon name="chevron-right" size={24} color="#999" />
                            </TouchableOpacity>

                            <TouchableOpacity
                                style={styles.featureItem}
                                onPress={() => navigation.navigate('Sign')}
                            >
                                <Icon name="person-add" size={24} color="#3f51b5" />
                                <View style={styles.featureTextContainer}>
                                    <Text style={styles.featureTitle}>Регистрация</Text>
                                    <Text style={styles.featureDescription}>
                                        Создайте новый аккаунт
                                    </Text>
                                </View>
                                <Icon name="chevron-right" size={24} color="#999" />
                            </TouchableOpacity>
                        </>
                    )}
                </View>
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
    welcomeCard: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 24,
        alignItems: 'center',
        marginBottom: 16,
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    welcomeTitle: {
        fontSize: 24,
        fontWeight: 'bold',
        color: '#333',
        marginTop: 16,
        marginBottom: 8,
        textAlign: 'center',
    },
    welcomeText: {
        fontSize: 14,
        color: '#666',
        textAlign: 'center',
    },
    infoCard: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
        marginBottom: 16,
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    infoTitle: {
        fontSize: 18,
        fontWeight: '600',
        color: '#333',
        marginBottom: 8,
    },
    infoText: {
        fontSize: 14,
        color: '#666',
        lineHeight: 20,
    },
    featuresContainer: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    featuresTitle: {
        fontSize: 18,
        fontWeight: '600',
        color: '#333',
        marginBottom: 16,
    },
    featureItem: {
        flexDirection: 'row',
        alignItems: 'center',
        paddingVertical: 12,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    featureTextContainer: {
        flex: 1,
        marginLeft: 12,
    },
    featureTitle: {
        fontSize: 16,
        fontWeight: '500',
        color: '#333',
        marginBottom: 4,
    },
    featureDescription: {
        fontSize: 12,
        color: '#999',
    },
});

export default HomeScreen;
```

## 11. Обновление экрана Users с индикатором загрузки

**src/screens/UsersScreen.tsx:**
```tsx
import React, { useEffect, useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    FlatList,
    RefreshControl,
    Alert,
    TouchableOpacity
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { usersService } from '../services/users.service';
import { LoadingSpinner } from '../components/LoadingSpinner';
import User from '../models/user.entity';

interface UsersScreenProps {
    navigation: any;
}

const UsersScreen: React.FC<UsersScreenProps> = ({ navigation }) => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState(true);
    const [refreshing, setRefreshing] = useState(false);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        loadUsers();
    }, []);

    const loadUsers = async () => {
        try {
            setError(null);
            const data = await usersService.getAll();
            setUsers(data);
        } catch (err) {
            setError('Не удалось загрузить пользователей');
            console.error(err);
        } finally {
            setLoading(false);
        }
    };

    const onRefresh = async () => {
        setRefreshing(true);
        await loadUsers();
        setRefreshing(false);
    };

    const handleUserPress = (user: User) => {
        Alert.alert(
            'Информация о пользователе',
            `ID: ${user.id}\nИмя: ${user.name}\nЛогин: ${user.login || 'Не указан'}`,
            [{ text: 'OK' }]
        );
    };

    const renderUserItem = ({ item }: { item: User }) => (
        <TouchableOpacity
            style={styles.userCard}
            onPress={() => handleUserPress(item)}
            activeOpacity={0.7}
        >
            <View style={styles.userAvatar}>
                <Text style={styles.userAvatarText}>
                    {item.name?.charAt(0).toUpperCase() || 'U'}
                </Text>
            </View>
            
            <View style={styles.userInfo}>
                <Text style={styles.userName}>{item.name || 'Без имени'}</Text>
                <Text style={styles.userLogin}>{item.login || 'Нет логина'}</Text>
                <Text style={styles.userId}>ID: {item.id}</Text>
            </View>
            
            <Icon name="chevron-right" size={24} color="#999" />
        </TouchableOpacity>
    );

    const renderEmptyList = () => (
        <View style={styles.emptyContainer}>
            <Icon name="people-outline" size={80} color="#ccc" />
            <Text style={styles.emptyText}>Нет пользователей</Text>
            {error && (
                <TouchableOpacity style={styles.retryButton} onPress={loadUsers}>
                    <Text style={styles.retryText}>Повторить</Text>
                </TouchableOpacity>
            )}
        </View>
    );

    const renderError = () => (
        <View style={styles.errorContainer}>
            <Icon name="error-outline" size={60} color="#f44336" />
            <Text style={styles.errorText}>{error}</Text>
            <TouchableOpacity style={styles.retryButton} onPress={loadUsers}>
                <Text style={styles.retryText}>Повторить</Text>
            </TouchableOpacity>
        </View>
    );

    if (loading) {
        return <LoadingSpinner fullScreen text="Загрузка пользователей..." />;
    }

    if (error) {
        return renderError();
    }

    return (
        <View style={styles.container}>
            <FlatList
                data={users}
                keyExtractor={(item) => item.id.toString()}
                renderItem={renderUserItem}
                contentContainerStyle={styles.listContent}
                refreshControl={
                    <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
                }
                ListEmptyComponent={renderEmptyList}
                ListHeaderComponent={
                    <View style={styles.header}>
                        <Text style={styles.headerTitle}>
                            Всего пользователей: {users.length}
                        </Text>
                    </View>
                }
            />
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    listContent: {
        padding: 16,
        flexGrow: 1,
    },
    header: {
        marginBottom: 16,
    },
    headerTitle: {
        fontSize: 16,
        color: '#666',
        textAlign: 'center',
    },
    userCard: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
        marginBottom: 8,
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 1 },
        shadowOpacity: 0.1,
        shadowRadius: 2,
    },
    userAvatar: {
        width: 50,
        height: 50,
        borderRadius: 25,
        backgroundColor: '#3f51b5',
        justifyContent: 'center',
        alignItems: 'center',
        marginRight: 12,
    },
    userAvatarText: {
        color: '#fff',
        fontSize: 20,
        fontWeight: 'bold',
    },
    userInfo: {
        flex: 1,
    },
    userName: {
        fontSize: 16,
        fontWeight: '600',
        color: '#333',
        marginBottom: 4,
    },
    userLogin: {
        fontSize: 14,
        color: '#666',
        marginBottom: 2,
    },
    userId: {
        fontSize: 12,
        color: '#999',
    },
    emptyContainer: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
        paddingVertical: 40,
    },
    emptyText: {
        fontSize: 16,
        color: '#999',
        marginTop: 16,
        marginBottom: 16,
    },
    errorContainer: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
        padding: 20,
    },
    errorText: {
        fontSize: 16,
        color: '#f44336',
        textAlign: 'center',
        marginTop: 16,
        marginBottom: 16,
    },
    retryButton: {
        backgroundColor: '#3f51b5',
        paddingHorizontal: 24,
        paddingVertical: 12,
        borderRadius: 8,
    },
    retryText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '600',
    },
});

export default UsersScreen;
```

## Тестирование функциональности

1. **Глобальный лоадер**:
   - Перейдите на страницу пользователей
   - Должен появиться глобальный лоадер с анимацией
   - Лоадер отображается поверх всего приложения

2. **Демо страница**:
   - Нажмите "Демо лоадера" на главном экране
   - Попробуйте разные типы запросов
   - Наблюдайте за счетчиком запросов

3. **Множественные запросы**:
   - Нажмите "Множественные запросы"
   - Лоадер будет активен до завершения всех запросов
   - Отображается количество активных запросов

4. **Локальный лоадер**:
   - На странице пользователей отображается локальный индикатор
   - Pull-to-refresh также показывает индикатор

## Сравнение Angular vs React Native подходов

| Angular | React Native |
|---------|--------------|
| `BusyService` с сигналами | `LoadingService` с подписками |
| `loadingInterceptor` с `finalize` | Axios interceptors |
| `delay(1000)` в интерцепторе | `setTimeout` в responseInterceptor |
| `MatProgressSpinnerModule` | `ActivityIndicator` компонент |
| `@if(busyService.loading())` | Условный рендеринг |
| CSS оверлей | `Modal` компонент |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint4
git checkout -b sprint4

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint4: Создание лоадера"

# Переключение на master
git checkout master

# Ребейз sprint4 в master
git rebase sprint4
```

Эта реализация полностью воспроизводит функциональность Angular лоадера на React Native с:
- Счетчиком запросов для множественных запросов
- Задержкой в 1 секунду перед скрытием
- Глобальным оверлеем с анимацией
- Отображением количества активных запросов
- Демонстрационной страницей для тестирования