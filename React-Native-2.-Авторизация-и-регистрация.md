## 1. Установка дополнительных зависимостей

```bash
npm install @react-navigation/bottom-tabs
npm install react-native-vector-icons
npm install react-native-paper
npm install react-native-safe-area-context
npm install react-native-screens
npm install react-native-gesture-handler

# Для iOS
cd ios && pod install && cd ..
```

## 2. Обновление модели User

**src/models/user.entity.ts:**
```typescript
export default interface User {
    id: number;
    name: string;
    login: string;
    password?: string;
    token?: string;
}
```

## 3. Создание контекста авторизации

**src/contexts/AuthContext.tsx:**
```tsx
import React, { createContext, useState, useContext, useEffect, ReactNode } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { Alert } from 'react-native';
import User from '../models/user.entity';
import { authService } from '../services/auth.service';

interface AuthContextType {
    currentUser: User | null;
    login: (login: string, password: string) => Promise<User | null>;
    register: (userData: any) => Promise<any>;
    logout: () => void;
    loading: boolean;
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
        loadUser();
    }, []);

    const loadUser = async () => {
        try {
            const userJson = await AsyncStorage.getItem('user');
            if (userJson) {
                const user = JSON.parse(userJson);
                setCurrentUser(user);
                console.log('Пользователь загружен из AsyncStorage');
            }
        } catch (error) {
            console.error('Ошибка загрузки пользователя:', error);
        } finally {
            setLoading(false);
        }
    };

    const login = async (login: string, password: string): Promise<User | null> => {
        try {
            const user = await authService.login({ login, password });
            if (user) {
                await AsyncStorage.setItem('user', JSON.stringify(user));
                setCurrentUser(user);
                Alert.alert('Успех', 'Вы успешно авторизованы!');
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
            Alert.alert('Успех', 'Регистрация успешна! Теперь вы можете войти.');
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
        try {
            await AsyncStorage.removeItem('user');
            setCurrentUser(null);
            Alert.alert('Выход', 'Вы вышли из системы');
        } catch (error) {
            console.error('Ошибка при выходе:', error);
        }
    };

    const value = {
        currentUser,
        login,
        register,
        logout,
        loading
    };

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
};
```

## 4. Обновление сервиса авторизации

**src/services/auth.service.ts:**
```typescript
import api from './api.config';
import User from '../models/user.entity';

class AuthService {
    async login(credentials: { login: string; password: string }): Promise<User | null> {
        const response = await api.post<User>('/Users/Login', credentials);
        return response.data;
    }

    async register(userData: any): Promise<any> {
        const response = await api.post('/Users', userData);
        return response.data;
    }
}

export const authService = new AuthService();
```

## 5. Создание экрана авторизации

**src/screens/AuthScreen.tsx:**
```tsx
import React, { useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    TextInput,
    TouchableOpacity,
    KeyboardAvoidingView,
    Platform,
    ScrollView,
    ActivityIndicator,
    Alert
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useAuth } from '../contexts/AuthContext';

interface AuthScreenProps {
    navigation: any;
}

const AuthScreen: React.FC<AuthScreenProps> = ({ navigation }) => {
    const [login, setLogin] = useState('');
    const [password, setPassword] = useState('');
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const { login: loginUser } = useAuth();

    const handleSubmit = async () => {
        if (!login || !password) {
            Alert.alert('Ошибка', 'Заполните все поля');
            return;
        }

        try {
            setLoading(true);
            await loginUser(login, password);
            navigation.replace('Home');
        } catch (error) {
            // Ошибка уже обработана в контексте
        } finally {
            setLoading(false);
        }
    };

    return (
        <KeyboardAvoidingView
            style={styles.container}
            behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        >
            <ScrollView
                contentContainerStyle={styles.scrollContent}
                keyboardShouldPersistTaps="handled"
            >
                <View style={styles.content}>
                    <View style={styles.header}>
                        <Icon name="lock" size={60} color="#3f51b5" />
                        <Text style={styles.title}>Авторизация</Text>
                        <Text style={styles.subtitle}>Войдите в свой аккаунт</Text>
                    </View>

                    <View style={styles.form}>
                        <View style={styles.inputContainer}>
                            <Icon name="person" size={20} color="#999" style={styles.inputIcon} />
                            <TextInput
                                style={styles.input}
                                placeholder="Логин"
                                value={login}
                                onChangeText={setLogin}
                                autoCapitalize="none"
                                autoCorrect={false}
                                editable={!loading}
                            />
                        </View>

                        <View style={styles.inputContainer}>
                            <Icon name="lock" size={20} color="#999" style={styles.inputIcon} />
                            <TextInput
                                style={styles.input}
                                placeholder="Пароль"
                                value={password}
                                onChangeText={setPassword}
                                secureTextEntry={!showPassword}
                                autoCapitalize="none"
                                autoCorrect={false}
                                editable={!loading}
                            />
                            <TouchableOpacity
                                onPress={() => setShowPassword(!showPassword)}
                                style={styles.eyeIcon}
                            >
                                <Icon
                                    name={showPassword ? 'visibility' : 'visibility-off'}
                                    size={20}
                                    color="#999"
                                />
                            </TouchableOpacity>
                        </View>

                        <TouchableOpacity
                            style={[styles.button, loading && styles.buttonDisabled]}
                            onPress={handleSubmit}
                            disabled={loading}
                        >
                            {loading ? (
                                <ActivityIndicator color="#fff" />
                            ) : (
                                <Text style={styles.buttonText}>Войти</Text>
                            )}
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={styles.linkButton}
                            onPress={() => navigation.navigate('Sign')}
                        >
                            <Text style={styles.linkText}>
                                Нет аккаунта? Зарегистрироваться
                            </Text>
                        </TouchableOpacity>
                    </View>
                </View>
            </ScrollView>
        </KeyboardAvoidingView>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    scrollContent: {
        flexGrow: 1,
    },
    content: {
        flex: 1,
        justifyContent: 'center',
        padding: 20,
    },
    header: {
        alignItems: 'center',
        marginBottom: 40,
    },
    title: {
        fontSize: 32,
        fontWeight: 'bold',
        color: '#333',
        marginTop: 16,
        marginBottom: 8,
    },
    subtitle: {
        fontSize: 16,
        color: '#666',
    },
    form: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 20,
        elevation: 4,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    inputContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        borderWidth: 1,
        borderColor: '#ddd',
        borderRadius: 8,
        marginBottom: 16,
        backgroundColor: '#fff',
    },
    inputIcon: {
        padding: 10,
    },
    input: {
        flex: 1,
        height: 48,
        fontSize: 16,
        color: '#333',
    },
    eyeIcon: {
        padding: 10,
    },
    button: {
        backgroundColor: '#3f51b5',
        borderRadius: 8,
        height: 48,
        justifyContent: 'center',
        alignItems: 'center',
        marginTop: 8,
    },
    buttonDisabled: {
        backgroundColor: '#9fa8da',
    },
    buttonText: {
        color: '#fff',
        fontSize: 16,
        fontWeight: '600',
    },
    linkButton: {
        marginTop: 16,
        alignItems: 'center',
    },
    linkText: {
        color: '#3f51b5',
        fontSize: 14,
    },
});

export default AuthScreen;
```

## 6. Создание экрана регистрации

**src/screens/SignScreen.tsx:**
```tsx
import React, { useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    TextInput,
    TouchableOpacity,
    KeyboardAvoidingView,
    Platform,
    ScrollView,
    ActivityIndicator,
    Alert
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useAuth } from '../contexts/AuthContext';

interface SignScreenProps {
    navigation: any;
}

const SignScreen: React.FC<SignScreenProps> = ({ navigation }) => {
    const [formData, setFormData] = useState({
        login: '',
        password: '',
        name: ''
    });
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const { register } = useAuth();

    const handleSubmit = async () => {
        if (!formData.login || !formData.password) {
            Alert.alert('Ошибка', 'Заполните все обязательные поля');
            return;
        }

        if (formData.password.length < 3) {
            Alert.alert('Ошибка', 'Пароль должен содержать минимум 3 символа');
            return;
        }

        if (formData.login === 'admin') {
            Alert.alert('Ошибка', 'Недопустимый логин пользователя');
            return;
        }

        try {
            setLoading(true);
            await register(formData);
            navigation.replace('Auth');
        } catch (error) {
            // Ошибка уже обработана в контексте
        } finally {
            setLoading(false);
        }
    };

    return (
        <KeyboardAvoidingView
            style={styles.container}
            behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        >
            <ScrollView
                contentContainerStyle={styles.scrollContent}
                keyboardShouldPersistTaps="handled"
            >
                <View style={styles.content}>
                    <View style={styles.header}>
                        <Icon name="person-add" size={60} color="#3f51b5" />
                        <Text style={styles.title}>Регистрация</Text>
                        <Text style={styles.subtitle}>Создайте новый аккаунт</Text>
                    </View>

                    <View style={styles.form}>
                        <View style={styles.inputContainer}>
                            <Icon name="person" size={20} color="#999" style={styles.inputIcon} />
                            <TextInput
                                style={styles.input}
                                placeholder="Логин *"
                                value={formData.login}
                                onChangeText={(text) => setFormData({...formData, login: text})}
                                autoCapitalize="none"
                                autoCorrect={false}
                                editable={!loading}
                            />
                        </View>

                        {formData.login === 'admin' && (
                            <View style={styles.warningContainer}>
                                <Icon name="warning" size={16} color="#f44336" />
                                <Text style={styles.warningText}>
                                    Недопустимый логин пользователя!
                                </Text>
                            </View>
                        )}

                        <View style={styles.inputContainer}>
                            <Icon name="lock" size={20} color="#999" style={styles.inputIcon} />
                            <TextInput
                                style={styles.input}
                                placeholder="Пароль *"
                                value={formData.password}
                                onChangeText={(text) => setFormData({...formData, password: text})}
                                secureTextEntry={!showPassword}
                                autoCapitalize="none"
                                autoCorrect={false}
                                editable={!loading}
                            />
                            <TouchableOpacity
                                onPress={() => setShowPassword(!showPassword)}
                                style={styles.eyeIcon}
                            >
                                <Icon
                                    name={showPassword ? 'visibility' : 'visibility-off'}
                                    size={20}
                                    color="#999"
                                />
                            </TouchableOpacity>
                        </View>

                        {formData.password && formData.password.length > 8 && (
                            <View style={styles.warningContainer}>
                                <Icon name="error" size={16} color="#f44336" />
                                <Text style={styles.warningText}>
                                    Максимум 8 символов
                                </Text>
                            </View>
                        )}

                        <View style={styles.inputContainer}>
                            <Icon name="badge" size={20} color="#999" style={styles.inputIcon} />
                            <TextInput
                                style={styles.input}
                                placeholder="Имя (необязательно)"
                                value={formData.name}
                                onChangeText={(text) => setFormData({...formData, name: text})}
                                autoCapitalize="words"
                                editable={!loading}
                            />
                        </View>

                        <TouchableOpacity
                            style={[styles.button, loading && styles.buttonDisabled]}
                            onPress={handleSubmit}
                            disabled={loading || !formData.login || !formData.password}
                        >
                            {loading ? (
                                <ActivityIndicator color="#fff" />
                            ) : (
                                <Text style={styles.buttonText}>Зарегистрироваться</Text>
                            )}
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={styles.linkButton}
                            onPress={() => navigation.navigate('Auth')}
                        >
                            <Text style={styles.linkText}>
                                Уже есть аккаунт? Войти
                            </Text>
                        </TouchableOpacity>
                    </View>
                </View>
            </ScrollView>
        </KeyboardAvoidingView>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    scrollContent: {
        flexGrow: 1,
    },
    content: {
        flex: 1,
        justifyContent: 'center',
        padding: 20,
    },
    header: {
        alignItems: 'center',
        marginBottom: 40,
    },
    title: {
        fontSize: 32,
        fontWeight: 'bold',
        color: '#333',
        marginTop: 16,
        marginBottom: 8,
    },
    subtitle: {
        fontSize: 16,
        color: '#666',
    },
    form: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 20,
        elevation: 4,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    inputContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        borderWidth: 1,
        borderColor: '#ddd',
        borderRadius: 8,
        marginBottom: 16,
        backgroundColor: '#fff',
    },
    inputIcon: {
        padding: 10,
    },
    input: {
        flex: 1,
        height: 48,
        fontSize: 16,
        color: '#333',
    },
    eyeIcon: {
        padding: 10,
    },
    warningContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#ffebee',
        padding: 8,
        borderRadius: 8,
        marginBottom: 16,
    },
    warningText: {
        color: '#f44336',
        fontSize: 12,
        marginLeft: 8,
        flex: 1,
    },
    button: {
        backgroundColor: '#3f51b5',
        borderRadius: 8,
        height: 48,
        justifyContent: 'center',
        alignItems: 'center',
        marginTop: 8,
    },
    buttonDisabled: {
        backgroundColor: '#9fa8da',
    },
    buttonText: {
        color: '#fff',
        fontSize: 16,
        fontWeight: '600',
    },
    linkButton: {
        marginTop: 16,
        alignItems: 'center',
    },
    linkText: {
        color: '#3f51b5',
        fontSize: 14,
    },
});

export default SignScreen;
```

## 7. Создание компонента Header с навигацией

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
                    <Icon name="account-circle" size={16} color="#fff" />
                    <Text style={styles.userText}>{currentUser.login}</Text>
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
        gap: 4,
    },
    userText: {
        color: '#fff',
        fontSize: 12,
        opacity: 0.9,
    },
});

export default Header;
```

## 8. Обновление экрана Home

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

## 9. Обновление главного компонента App

**src/App.tsx:**
```tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { StatusBar } from 'react-native';

import { AuthProvider } from './contexts/AuthContext';
import HomeScreen from './screens/HomeScreen';
import UsersScreen from './screens/UsersScreen';
import AuthScreen from './screens/AuthScreen';
import SignScreen from './screens/SignScreen';
import Header from './components/Header';

const Stack = createNativeStackNavigator();

const App: React.FC = () => {
    return (
        <SafeAreaProvider>
            <StatusBar backgroundColor="#3f51b5" barStyle="light-content" />
            <AuthProvider>
                <NavigationContainer>
                    <Stack.Navigator
                        screenOptions={({ navigation, route }) => ({
                            header: () => (
                                <Header
                                    navigation={navigation}
                                    showBack={route.name !== 'Home'}
                                    title={route.name === 'Home' ? 'Главная' : 
                                           route.name === 'Users' ? 'Пользователи' :
                                           route.name === 'Auth' ? 'Вход' : 'Регистрация'}
                                />
                            ),
                        })}
                    >
                        <Stack.Screen name="Home" component={HomeScreen} />
                        <Stack.Screen name="Users" component={UsersScreen} />
                        <Stack.Screen name="Auth" component={AuthScreen} />
                        <Stack.Screen name="Sign" component={SignScreen} />
                    </Stack.Navigator>
                </NavigationContainer>
            </AuthProvider>
        </SafeAreaProvider>
    );
};

export default App;
```

## 10. Установка AsyncStorage

```bash
npm install @react-native-async-storage/async-storage
```

## 11. Настройка Android для работы с Vector Icons

**android/app/build.gradle:**
```gradle
apply from: "../../node_modules/react-native-vector-icons/fonts.gradle"
```

## 12. Тестирование функциональности

1. **Регистрация**:
   - Перейдите на экран регистрации
   - Заполните форму и создайте аккаунт
   - Проверьте валидацию (логин admin запрещен, пароль > 8 символов)

2. **Авторизация**:
   - Войдите с созданным аккаунтом
   - Проверьте сохранение сессии после перезапуска

3. **Навигация**:
   - Проверьте работу навигации между экранами
   - Кнопка "Назад" должна работать корректно

4. **Выход из системы**:
   - Нажмите на иконку выхода в хедере
   - Должен произойти выход и редирект на экран входа

## Сравнение Angular vs React Native подходов

| Angular | React Native |
|---------|--------------|
| `RouterModule` для навигации | `@react-navigation/native` |
| `FormsModule` для форм | Контролируемые компоненты |
| `localStorage` | `AsyncStorage` |
| `(click)` события | `onPress` обработчики |
| CSS стили | StyleSheet API |
| Material Design компоненты | React Native Paper |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint2
git checkout -b sprint2

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint2: Добавление авторизации и регистрации"

# Переключение на master
git checkout master

# Ребейз sprint2 в master
git rebase sprint2
```

Эта реализация полностью воспроизводит функциональность Angular приложения на React Native с:
- Авторизацией и регистрацией
- Сохранением сессии в AsyncStorage
- Навигацией между экранами
- Валидацией форм
- Material Design интерфейсом