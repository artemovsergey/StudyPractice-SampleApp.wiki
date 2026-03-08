В этом спринте мы реализуем JWT авторизацию с сохранением токена в AsyncStorage и автоматическим добавлением в заголовки запросов.

## 1. Установка дополнительных зависимостей

```bash
npm install @react-native-async-storage/async-storage
npm install react-native-vector-icons
npm install axios

# Для iOS
cd ios && pod install && cd ..
```

## 2. Расширение модели User

**src/models/user.entity.ts:**
```typescript
export default interface User {
    id: number;
    name: string;
    login: string;
    token: string; // JWT токен
    password?: string; // Опционально, не храним в AsyncStorage
}
```

## 3. Обновление сервиса Auth с поддержкой JWT

**src/services/auth.service.ts:**
```typescript
import api from './api.config';
import AsyncStorage from '@react-native-async-storage/async-storage';
import User from '../models/user.entity';

class AuthService {
    private currentUserValue: User | null = null;
    private listeners: Array<(user: User | null) => void> = [];

    constructor() {
        this.initializeUser();
    }

    private async initializeUser() {
        try {
            const userJson = await AsyncStorage.getItem('user');
            if (userJson) {
                const user: User = JSON.parse(userJson);
                this.currentUserValue = user;
                console.log('Отправили данные пользователя из AsyncStorage');
                this.notifyListeners();
            } else {
                this.currentUserValue = null;
                console.log('AsyncStorage не содержит данных о пользователе');
            }
        } catch (error) {
            console.error('Ошибка парсинга пользователя из AsyncStorage', error);
            this.currentUserValue = null;
            await AsyncStorage.removeItem('user');
        }
    }

    async login(credentials: { login: string; password: string }): Promise<User | null> {
        try {
            const response = await api.post<User>('/Users/Login', credentials);
            const user = response.data;
            if (user && user.token) {
                await AsyncStorage.setItem('user', JSON.stringify(user));
                this.currentUserValue = user;
                this.notifyListeners();
                return user;
            }
            return null;
        } catch (error) {
            console.error('Login error:', error);
            throw error;
        }
    }

    async register(userData: any): Promise<any> {
        try {
            const response = await api.post('/Users', userData);
            return response.data;
        } catch (error) {
            console.error('Register error:', error);
            throw error;
        }
    }

    async logout(): Promise<void> {
        try {
            await AsyncStorage.removeItem('user');
            this.currentUserValue = null;
            this.notifyListeners();
        } catch (error) {
            console.error('Logout error:', error);
        }
    }

    getCurrentUser(): User | null {
        return this.currentUserValue;
    }

    getToken(): string | null {
        return this.currentUserValue?.token || null;
    }

    // Для подписки на изменения пользователя (для компонентов)
    subscribe(listener: (user: User | null) => void) {
        this.listeners.push(listener);
        listener(this.currentUserValue); // Немедленно вызвать с текущим значением
        return () => {
            this.listeners = this.listeners.filter(l => l !== listener);
        };
    }

    private notifyListeners() {
        this.listeners.forEach(listener => listener(this.currentUserValue));
    }
}

// Экспортируем синглтон
export const authService = new AuthService();
```

## 4. Создание JWT интерцептора для Axios

**src/interceptors/jwt.interceptor.ts:**
```typescript
import { AxiosError, InternalAxiosRequestConfig } from 'axios';
import { authService } from '@/services/auth.service';

export const jwtRequestInterceptor = async (config: InternalAxiosRequestConfig) => {
    // Не добавляем токен для запросов авторизации и регистрации
    const isAuthRequest = config.url?.includes('/Users/Login') || 
                          config.url?.includes('/Users/Register');
    
    if (!isAuthRequest) {
        console.log("jwtInterceptor ... Проверка токена");
        
        const token = authService.getToken();
        
        if (token) {
            config.headers = config.headers || {};
            config.headers.Authorization = `Bearer ${token}`;
            console.log('JWT токен добавлен к запросу');
        } else {
            console.log('Пользователь не авторизован, токен не добавлен');
        }
    }

    return config;
};

export const jwtResponseInterceptor = (error: AxiosError) => {
    if (error.response?.status === 401) {
        console.log('Получена ошибка 401 Unauthorized');
        // При 401 ошибке можно автоматически выйти из системы
        // authService.logout();
    }
    return Promise.reject(error);
};
```

## 5. Обновление конфигурации Axios с JWT интерцептором

**src/services/api.config.ts:**
```typescript
import axios from 'axios';
import { Platform } from 'react-native';
import { environment, environmentAndroid } from '../environments/environment';
import { 
    requestInterceptor as loadingRequestInterceptor, 
    responseInterceptor as loadingResponseInterceptor,
    errorInterceptor as loadingErrorInterceptor 
} from '../interceptors/loading.interceptor';
import { errorInterceptor as httpErrorInterceptor } from '../interceptors/error.interceptor';
import { jwtRequestInterceptor, jwtResponseInterceptor } from '../interceptors/jwt.interceptor';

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
    timeout: 30000,
});

// Request interceptors (выполняются в порядке добавления)
api.interceptors.request.use(async (config) => {
    // JWT интерцептор должен быть асинхронным
    config = await jwtRequestInterceptor(config);
    return config;
});
api.interceptors.request.use(loadingRequestInterceptor);

// Response interceptors (выполняются в обратном порядке)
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

## 6. Обновление контекста авторизации

**src/contexts/AuthContext.tsx:**
```tsx
import React, { createContext, useState, useContext, useEffect, ReactNode } from 'react';
import { Alert } from 'react-native';
import User from '../models/user.entity';
import { authService } from '../services/auth.service';

interface AuthContextType {
    currentUser: User | null;
    login: (login: string, password: string) => Promise<User | null>;
    register: (userData: any) => Promise<any>;
    logout: () => void;
    loading: boolean;
    token: string | null;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const useAuth = () => {
    const context = useContext(AuthContext);
    if (!context) {
        throw new Error('useAuth must be used within an AuthProvider');
    }
    return context;
};

interface AuthProviderProps {
    children: ReactNode;
}

export const AuthProvider: React.FC<AuthProviderProps> = ({ children }) => {
    const [currentUser, setCurrentUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        // Подписываемся на изменения пользователя из authService
        const unsubscribe = authService.subscribe((user) => {
            setCurrentUser(user);
            setLoading(false);
        });

        return () => {
            unsubscribe();
        };
    }, []);

    const login = async (login: string, password: string): Promise<User | null> => {
        try {
            const user = await authService.login({ login, password });
            if (user) {
                Alert.alert('Успех', 'Успешная авторизация!');
                return user;
            }
            return null;
        } catch (error: any) {
            const message = error.response?.data?.message || 'Ошибка авторизации';
            Alert.alert('Ошибка', message);
            throw error;
        }
    };

    const register = async (userData: any): Promise<any> => {
        try {
            const response = await authService.register(userData);
            Alert.alert('Успех', 'Регистрация успешна! Теперь войдите в систему');
            return response;
        } catch (error: any) {
            const errors = error.response?.data?.errors;
            if (errors) {
                const messages = Object.values(errors).flat().join('\n');
                Alert.alert('Ошибка регистрации', messages);
            } else {
                Alert.alert('Ошибка', error.response?.data?.message || 'Ошибка регистрации');
            }
            throw error;
        }
    };

    const logout = async () => {
        await authService.logout();
        Alert.alert('Выход', 'Вы вышли из системы');
    };

    const value = {
        currentUser,
        login,
        register,
        logout,
        loading,
        token: authService.getToken()
    };

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
};
```

## 7. Создание защищенного маршрута (Auth Guard)

**src/components/ProtectedRoute.tsx:**
```tsx
import React, { useEffect } from 'react';
import { View, ActivityIndicator, StyleSheet } from 'react-native';
import { useAuth } from '../contexts/AuthContext';

interface ProtectedRouteProps {
    children: React.ReactNode;
    navigation: any;
}

export const ProtectedRoute: React.FC<ProtectedRouteProps> = ({ children, navigation }) => {
    const { currentUser, loading } = useAuth();

    useEffect(() => {
        if (!loading && !currentUser) {
            navigation.replace('Auth');
        }
    }, [currentUser, loading, navigation]);

    if (loading) {
        return (
            <View style={styles.loadingContainer}>
                <ActivityIndicator size="large" color="#3f51b5" />
            </View>
        );
    }

    return currentUser ? <>{children}</> : null;
};

const styles = StyleSheet.create({
    loadingContainer: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
        backgroundColor: '#f5f5f5',
    },
});
```

## 8. Обновление экрана Users с проверкой авторизации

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
import { useAuth } from '../contexts/AuthContext';
import { ProtectedRoute } from '../components/ProtectedRoute';
import { LoadingSpinner } from '../components/LoadingSpinner';
import User from '../models/user.entity';

interface UsersScreenProps {
    navigation: any;
}

const UsersContent: React.FC<UsersScreenProps> = ({ navigation }) => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState(true);
    const [refreshing, setRefreshing] = useState(false);
    const [error, setError] = useState<string | null>(null);
    const { currentUser, token } = useAuth();

    useEffect(() => {
        loadUsers();
    }, []);

    const loadUsers = async () => {
        try {
            setError(null);
            const data = await usersService.getAll();
            setUsers(data);
        } catch (err: any) {
            if (err.response?.status === 401) {
                setError('Сессия истекла. Пожалуйста, войдите в систему заново.');
            } else {
                setError('Не удалось загрузить пользователей');
            }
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
            `ID: ${user.id}\nИмя: ${user.name}\nЛогин: ${user.login || 'Не указан'}\nТокен: ${user.token ? 'Есть' : 'Нет'}`,
            [{ text: 'OK' }]
        );
    };

    const renderUserItem = ({ item }: { item: User }) => (
        <TouchableOpacity
            style={styles.userCard}
            onPress={() => handleUserPress(item)}
            activeOpacity={0.7}
        >
            <View style={[styles.userAvatar, currentUser?.id === item.id && styles.currentUserAvatar]}>
                <Text style={styles.userAvatarText}>
                    {item.name?.charAt(0).toUpperCase() || 'U'}
                </Text>
                {currentUser?.id === item.id && (
                    <View style={styles.currentUserBadge}>
                        <Icon name="star" size={12} color="#fff" />
                    </View>
                )}
            </View>
            
            <View style={styles.userInfo}>
                <Text style={styles.userName}>{item.name || 'Без имени'}</Text>
                <Text style={styles.userLogin}>{item.login || 'Нет логина'}</Text>
                <Text style={styles.userId}>ID: {item.id}</Text>
            </View>
            
            {item.token && (
                <View style={styles.tokenBadge}>
                    <Icon name="vpn-key" size={16} color="#4caf50" />
                </View>
            )}
            
            <Icon name="chevron-right" size={24} color="#999" />
        </TouchableOpacity>
    );

    const renderHeader = () => (
        <View style={styles.header}>
            <Text style={styles.headerTitle}>
                Всего пользователей: {users.length}
            </Text>
            {token && (
                <View style={styles.tokenInfo}>
                    <Icon name="vpn-key" size={16} color="#4caf50" />
                    <Text style={styles.tokenText}>JWT активен</Text>
                </View>
            )}
        </View>
    );

    if (loading) {
        return <LoadingSpinner fullScreen text="Загрузка пользователей..." />;
    }

    if (error) {
        return (
            <View style={styles.errorContainer}>
                <Icon name="error-outline" size={60} color="#f44336" />
                <Text style={styles.errorText}>{error}</Text>
                <TouchableOpacity style={styles.retryButton} onPress={loadUsers}>
                    <Text style={styles.retryText}>Повторить</Text>
                </TouchableOpacity>
            </View>
        );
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
                ListHeaderComponent={renderHeader}
                ListEmptyComponent={
                    <View style={styles.emptyContainer}>
                        <Icon name="people-outline" size={80} color="#ccc" />
                        <Text style={styles.emptyText}>Нет пользователей</Text>
                    </View>
                }
            />
        </View>
    );
};

const UsersScreen: React.FC<UsersScreenProps> = ({ navigation }) => {
    return (
        <ProtectedRoute navigation={navigation}>
            <UsersContent navigation={navigation} />
        </ProtectedRoute>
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
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        marginBottom: 16,
    },
    headerTitle: {
        fontSize: 16,
        color: '#666',
    },
    tokenInfo: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#e8f5e8',
        paddingHorizontal: 8,
        paddingVertical: 4,
        borderRadius: 12,
        gap: 4,
    },
    tokenText: {
        fontSize: 12,
        color: '#4caf50',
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
        position: 'relative',
    },
    currentUserAvatar: {
        backgroundColor: '#f50057',
    },
    userAvatarText: {
        color: '#fff',
        fontSize: 20,
        fontWeight: 'bold',
    },
    currentUserBadge: {
        position: 'absolute',
        bottom: -2,
        right: -2,
        backgroundColor: '#ffc107',
        borderRadius: 8,
        width: 16,
        height: 16,
        justifyContent: 'center',
        alignItems: 'center',
        borderWidth: 2,
        borderColor: '#fff',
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
    tokenBadge: {
        marginRight: 8,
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

## 9. Обновление экрана Profile с отображением токена

**src/screens/ProfileScreen.tsx:**
```tsx
import React, { useEffect, useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    ScrollView,
    TouchableOpacity,
    Alert,
    Share
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { usersService } from '../services/users.service';
import { useAuth } from '../contexts/AuthContext';
import { ProtectedRoute } from '../components/ProtectedRoute';
import { LoadingSpinner } from '../components/LoadingSpinner';
import User from '../models/user.entity';

interface ProfileScreenProps {
    navigation: any;
    route: any;
}

const ProfileContent: React.FC<ProfileScreenProps> = ({ navigation, route }) => {
    const { userId } = route.params;
    const [user, setUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<string | null>(null);
    const { currentUser, token } = useAuth();

    useEffect(() => {
        loadUser();
    }, [userId]);

    const loadUser = async () => {
        try {
            setLoading(true);
            setError(null);
            const data = await usersService.get(userId);
            setUser(data);
        } catch (err) {
            setError('Не удалось загрузить профиль пользователя');
            console.error(err);
        } finally {
            setLoading(false);
        }
    };

    const handleShare = async () => {
        try {
            await Share.share({
                message: `Пользователь: ${user?.name}\nЛогин: ${user?.login}\nID: ${user?.id}`,
                title: 'Профиль пользователя',
            });
        } catch (error) {
            console.error(error);
        }
    };

    const isOwnProfile = currentUser?.id === user?.id;

    if (loading) {
        return <LoadingSpinner fullScreen text="Загрузка профиля..." />;
    }

    if (error || !user) {
        return (
            <View style={styles.errorContainer}>
                <Icon name="error-outline" size={60} color="#f44336" />
                <Text style={styles.errorText}>{error || 'Пользователь не найден'}</Text>
                <TouchableOpacity style={styles.retryButton} onPress={loadUser}>
                    <Text style={styles.retryText}>Повторить</Text>
                </TouchableOpacity>
            </View>
        );
    }

    return (
        <ScrollView style={styles.container}>
            <View style={styles.content}>
                {/* Шапка профиля */}
                <View style={styles.header}>
                    <View style={[styles.avatar, isOwnProfile && styles.ownAvatar]}>
                        <Text style={styles.avatarText}>
                            {user.name?.charAt(0).toUpperCase() || user.login.charAt(0).toUpperCase()}
                        </Text>
                        {isOwnProfile && (
                            <View style={styles.ownBadge}>
                                <Icon name="star" size={16} color="#fff" />
                            </View>
                        )}
                    </View>
                    
                    <Text style={styles.name}>{user.name || 'Без имени'}</Text>
                    <Text style={styles.login}>@{user.login}</Text>
                    
                    {isOwnProfile && token && (
                        <View style={styles.tokenContainer}>
                            <Icon name="vpn-key" size={16} color="#4caf50" />
                            <Text style={styles.tokenText}>JWT токен активен</Text>
                        </View>
                    )}
                </View>

                {/* Информация о пользователе */}
                <View style={styles.infoCard}>
                    <Text style={styles.infoTitle}>Информация</Text>
                    
                    <View style={styles.infoRow}>
                        <Icon name="badge" size={20} color="#666" />
                        <Text style={styles.infoLabel}>ID:</Text>
                        <Text style={styles.infoValue}>{user.id}</Text>
                    </View>
                    
                    <View style={styles.infoRow}>
                        <Icon name="person" size={20} color="#666" />
                        <Text style={styles.infoLabel}>Логин:</Text>
                        <Text style={styles.infoValue}>{user.login}</Text>
                    </View>
                    
                    <View style={styles.infoRow}>
                        <Icon name="drive-file-rename-outline" size={20} color="#666" />
                        <Text style={styles.infoLabel}>Имя:</Text>
                        <Text style={styles.infoValue}>{user.name || 'Не указано'}</Text>
                    </View>
                    
                    {user.token && (
                        <View style={styles.infoRow}>
                            <Icon name="vpn-key" size={20} color="#4caf50" />
                            <Text style={styles.infoLabel}>Токен:</Text>
                            <Text style={styles.tokenValue} numberOfLines={1}>
                                {user.token.substring(0, 20)}...
                            </Text>
                        </View>
                    )}
                </View>

                {/* Действия */}
                <View style={styles.actions}>
                    <TouchableOpacity style={styles.actionButton} onPress={handleShare}>
                        <Icon name="share" size={20} color="#3f51b5" />
                        <Text style={styles.actionText}>Поделиться</Text>
                    </TouchableOpacity>
                    
                    {isOwnProfile && (
                        <TouchableOpacity 
                            style={[styles.actionButton, styles.editButton]}
                            onPress={() => navigation.navigate('Edit', { userId: user.id })}
                        >
                            <Icon name="edit" size={20} color="#fff" />
                            <Text style={[styles.actionText, styles.editButtonText]}>
                                Редактировать
                            </Text>
                        </TouchableOpacity>
                    )}
                </View>

                {/* Дополнительная информация для своего профиля */}
                {isOwnProfile && token && (
                    <View style={styles.tokenInfoCard}>
                        <Text style={styles.tokenInfoTitle}>Ваш JWT токен</Text>
                        <Text style={styles.tokenFullValue} selectable>
                            {token}
                        </Text>
                    </View>
                )}
            </View>
        </ScrollView>
    );
};

const ProfileScreen: React.FC<ProfileScreenProps> = (props) => {
    return (
        <ProtectedRoute navigation={props.navigation}>
            <ProfileContent {...props} />
        </ProtectedRoute>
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
    avatar: {
        width: 100,
        height: 100,
        borderRadius: 50,
        backgroundColor: '#3f51b5',
        justifyContent: 'center',
        alignItems: 'center',
        marginBottom: 16,
        position: 'relative',
    },
    ownAvatar: {
        backgroundColor: '#f50057',
    },
    avatarText: {
        color: '#fff',
        fontSize: 40,
        fontWeight: 'bold',
    },
    ownBadge: {
        position: 'absolute',
        bottom: 5,
        right: 5,
        backgroundColor: '#ffc107',
        borderRadius: 15,
        width: 30,
        height: 30,
        justifyContent: 'center',
        alignItems: 'center',
        borderWidth: 2,
        borderColor: '#fff',
    },
    name: {
        fontSize: 24,
        fontWeight: 'bold',
        color: '#333',
        marginBottom: 4,
    },
    login: {
        fontSize: 16,
        color: '#666',
        marginBottom: 12,
    },
    tokenContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#e8f5e8',
        paddingHorizontal: 12,
        paddingVertical: 6,
        borderRadius: 20,
        gap: 6,
    },
    tokenText: {
        fontSize: 12,
        color: '#4caf50',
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
        marginBottom: 16,
    },
    infoRow: {
        flexDirection: 'row',
        alignItems: 'center',
        paddingVertical: 10,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
        gap: 12,
    },
    infoLabel: {
        fontSize: 14,
        color: '#666',
        width: 60,
    },
    infoValue: {
        flex: 1,
        fontSize: 14,
        color: '#333',
        fontWeight: '500',
    },
    tokenValue: {
        flex: 1,
        fontSize: 12,
        color: '#4caf50',
        fontFamily: 'monospace',
    },
    actions: {
        flexDirection: 'row',
        gap: 12,
        marginBottom: 16,
    },
    actionButton: {
        flex: 1,
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'center',
        backgroundColor: '#fff',
        borderRadius: 8,
        padding: 12,
        gap: 8,
        borderWidth: 1,
        borderColor: '#3f51b5',
    },
    editButton: {
        backgroundColor: '#3f51b5',
        borderColor: '#3f51b5',
    },
    actionText: {
        fontSize: 14,
        color: '#3f51b5',
        fontWeight: '500',
    },
    editButtonText: {
        color: '#fff',
    },
    tokenInfoCard: {
        backgroundColor: '#e8f5e8',
        borderRadius: 12,
        padding: 16,
        marginBottom: 16,
    },
    tokenInfoTitle: {
        fontSize: 14,
        fontWeight: '600',
        color: '#4caf50',
        marginBottom: 8,
    },
    tokenFullValue: {
        fontSize: 12,
        color: '#333',
        fontFamily: 'monospace',
        backgroundColor: '#fff',
        padding: 12,
        borderRadius: 8,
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

export default ProfileScreen;
```

## 10. Обновление навигации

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
import ProfileScreen from './screens/ProfileScreen';
import AuthScreen from './screens/AuthScreen';
import SignScreen from './screens/SignScreen';
import LoadingDemoScreen from './screens/LoadingDemoScreen';
import Header from './components/Header';

export type RootStackParamList = {
    Home: undefined;
    Users: undefined;
    Profile: { userId: number };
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
                    <LoadingOverlay text="Загрузка..." showProgress />
                    <Stack.Navigator
                        screenOptions={({ navigation, route }) => ({
                            header: () => (
                                <Header
                                    navigation={navigation}
                                    showBack={route.name !== 'Home'}
                                    title={route.name === 'Home' ? 'Главная' : 
                                           route.name === 'Users' ? 'Пользователи' :
                                           route.name === 'Profile' ? 'Профиль' :
                                           route.name === 'Auth' ? 'Вход' : 
                                           route.name === 'Sign' ? 'Регистрация' : 
                                           'Демо лоадера'}
                                />
                            ),
                        })}
                    >
                        <Stack.Screen name="Home" component={HomeScreen} />
                        <Stack.Screen name="Users" component={UsersScreen} />
                        <Stack.Screen name="Profile" component={ProfileScreen} />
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

## 11. Обновление компонента Header

**src/components/Header.tsx:**
```tsx
import React from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    SafeAreaView,
    Platform,
    StatusBar
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useAuth } from '../contexts/AuthContext';

interface HeaderProps {
    navigation: any;
    showBack?: boolean;
    title: string;
}

const Header: React.FC<HeaderProps> = ({ navigation, showBack, title }) => {
    const { currentUser, logout } = useAuth();

    const handleLogout = async () => {
        await logout();
        navigation.replace('Auth');
    };

    const handleProfilePress = () => {
        if (currentUser) {
            navigation.navigate('Profile', { userId: currentUser.id });
        }
    };

    return (
        <SafeAreaView style={styles.safeArea}>
            <View style={styles.header}>
                <View style={styles.leftContainer}>
                    {showBack ? (
                        <TouchableOpacity
                            onPress={() => navigation.goBack()}
                            style={styles.iconButton}
                        >
                            <Icon name="arrow-back" size={24} color="#fff" />
                        </TouchableOpacity>
                    ) : null}
                    <Text style={styles.title}>{title}</Text>
                </View>

                <View style={styles.rightContainer}>
                    <TouchableOpacity
                        onPress={() => navigation.navigate('Home')}
                        style={styles.iconButton}
                    >
                        <Icon name="home" size={24} color="#fff" />
                    </TouchableOpacity>

                    {currentUser && (
                        <>
                            <TouchableOpacity
                                onPress={() => navigation.navigate('Users')}
                                style={styles.iconButton}
                            >
                                <Icon name="people" size={24} color="#fff" />
                            </TouchableOpacity>
                            
                            <TouchableOpacity
                                onPress={handleProfilePress}
                                style={styles.iconButton}
                            >
                                <Icon name="account-circle" size={24} color="#fff" />
                            </TouchableOpacity>
                            
                            <TouchableOpacity
                                onPress={handleLogout}
                                style={styles.iconButton}
                            >
                                <Icon name="logout" size={24} color="#fff" />
                            </TouchableOpacity>
                        </>
                    )}
                </View>
            </View>
            {currentUser && (
                <View style={styles.userInfo}>
                    <Icon name="vpn-key" size={12} color="#ffeb3b" />
                    <Text style={styles.userText}>{currentUser.login}</Text>
                    {currentUser.token && (
                        <View style={styles.tokenDot} />
                    )}
                </View>
            )}
        </SafeAreaView>
    );
};

const styles = StyleSheet.create({
    safeArea: {
        backgroundColor: '#3f51b5',
        paddingTop: Platform.OS === 'android' ? StatusBar.currentHeight : 0,
    },
    header: {
        height: 56,
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        paddingHorizontal: 16,
    },
    leftContainer: {
        flexDirection: 'row',
        alignItems: 'center',
    },
    rightContainer: {
        flexDirection: 'row',
        alignItems: 'center',
    },
    title: {
        color: '#fff',
        fontSize: 18,
        fontWeight: '500',
        marginLeft: 8,
    },
    iconButton: {
        padding: 8,
    },
    userInfo: {
        flexDirection: 'row',
        alignItems: 'center',
        paddingHorizontal: 16,
        paddingBottom: 8,
        gap: 6,
    },
    userText: {
        color: '#fff',
        fontSize: 12,
        opacity: 0.9,
    },
    tokenDot: {
        width: 8,
        height: 8,
        borderRadius: 4,
        backgroundColor: '#4caf50',
    },
});

export default Header;
```

## 12. Обновление экрана Home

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
    const { currentUser, token } = useAuth();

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
                            {token && (
                                <View style={styles.tokenBadge}>
                                    <Icon name="vpn-key" size={16} color="#4caf50" />
                                    <Text style={styles.tokenBadgeText}>JWT активен</Text>
                                </View>
                            )}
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
                        Использует JWT авторизацию для защиты API запросов.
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
                                onPress={() => navigation.navigate('Profile', { userId: currentUser.id })}
                            >
                                <Icon name="account-circle" size={24} color="#3f51b5" />
                                <View style={styles.featureTextContainer}>
                                    <Text style={styles.featureTitle}>Мой профиль</Text>
                                    <Text style={styles.featureDescription}>
                                        Просмотр и редактирование профиля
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

                {currentUser && token && (
                    <View style={styles.jwtInfo}>
                        <Text style={styles.jwtTitle}>JWT токен</Text>
                        <Text style={styles.jwtValue} numberOfLines={2}>
                            {token.substring(0, 50)}...
                        </Text>
                    </View>
                )}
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
    tokenBadge: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#e8f5e8',
        paddingHorizontal: 12,
        paddingVertical: 6,
        borderRadius: 20,
        marginTop: 12,
        gap: 6,
    },
    tokenBadgeText: {
        fontSize: 12,
        color: '#4caf50',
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
        marginBottom: 16,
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
    jwtInfo: {
        backgroundColor: '#e8f5e8',
        borderRadius: 12,
        padding: 16,
    },
    jwtTitle: {
        fontSize: 14,
        fontWeight: '600',
        color: '#4caf50',
        marginBottom: 8,
    },
    jwtValue: {
        fontSize: 12,
        color: '#333',
        fontFamily: 'monospace',
    },
});

export default HomeScreen;
```

## Тестирование функциональности

1. **Сохранение пользователя**:
   - Авторизуйтесь в системе
   - Закройте и перезапустите приложение
   - Пользователь должен остаться авторизованным

2. **JWT в запросах**:
   - Откройте экран пользователей
   - Все запросы должны содержать заголовок `Authorization: Bearer <token>`

3. **Защита маршрутов**:
   - Выйдите из системы
   - Попробуйте перейти на экран пользователей через навигацию
   - Должно перенаправить на экран входа

4. **Отображение токена**:
   - На главном экране отображается информация о JWT
   - В профиле виден полный токен (можно скопировать)

## Сравнение Angular vs React Native подходов для JWT

| Angular | React Native |
|---------|--------------|
| `localStorage` | `AsyncStorage` |
| `HttpInterceptorFn` | Axios interceptors |
| `authService.currentUser()` | `useAuth()` хук |
| `canActivate` guard | `ProtectedRoute` компонент |
| `Bearer ${token}` | `Bearer ${token}` в headers |
| `inject(Router)` | `navigation.replace()` |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint5
git checkout -b sprint5

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint5: JWT авторизация"

# Переключение на master
git checkout master

# Ребейз sprint5 в master
git rebase sprint5
```

Эта реализация полностью воспроизводит функциональность Angular JWT подхода на React Native с:
- Персистентностью пользователя при перезапуске приложения
- Автоматическим добавлением JWT токена к запросам
- Обработкой 401 ошибок
- Защитой маршрутов через компонент-обертку
- Отображением информации о токене в интерфейсе