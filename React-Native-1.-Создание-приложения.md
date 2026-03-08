В этом спринте мы создадим базовое React Native приложение с аналогичной функциональностью Angular проекта.

## 1. Создание проекта React Native

```bash
# Создание нового React Native проекта с TypeScript
npx react-native init SampleAppRn --template react-native-template-typescript

# Переход в директорию проекта
cd SampleAppRn

# Установка дополнительных зависимостей
npm install axios
npm install @react-navigation/native @react-navigation/native-stack
npm install react-native-safe-area-context react-native-screens
npm install react-native-vector-icons
npm install react-native-paper
npm install react-native-gesture-handler

# Для iOS дополнительно нужно установить pods
cd ios && pod install && cd ..
```

## 2. Настройка структуры проекта

```
src/
  ├── components/
  │   ├── Header.tsx
  │   └── LoadingSpinner.tsx
  ├── screens/
  │   ├── HomeScreen.tsx
  │   └── UsersScreen.tsx
  ├── models/
  │   └── user.entity.ts
  ├── services/
  │   ├── api.config.ts
  │   └── users.service.ts
  ├── interfaces/
  │   └── base.repository.ts
  ├── environments/
  │   └── environment.ts
  └── App.tsx
```

## 3. Настройка окружения

**src/environments/environment.ts:**
```typescript
export const environment = {
    api: 'http://localhost:5071/api/v1'
};

// Для Android эмулятора используйте IP 10.0.2.2 для localhost
export const environmentAndroid = {
    api: 'http://10.0.2.2:5071/api/v1'
};

// Для физического устройства используйте IP вашего компьютера
export const environmentDevice = {
    api: 'http://192.168.1.x:5071/api/v1' // Замените на ваш IP
};
```

## 4. Создание модели данных

**src/models/user.entity.ts:**
```typescript
export default interface User {
    id: number;
    name: string;
    login?: string;
    email?: string;
}
```

## 5. Создание интерфейсов

**src/interfaces/base.repository.ts:**
```typescript
export interface BaseRepository<T> {
    get(id: number): Promise<T>;
    create(object: T): Promise<T>;
    del(id: number): Promise<boolean>;
    update(t: T): Promise<T>;
    getAll(): Promise<T[]>;
}
```

**src/interfaces/user.repository.ts:**
```typescript
import User from '../models/user.entity';
import { BaseRepository } from './base.repository';

export interface UserRepository extends BaseRepository<User> {}
```

## 6. Создание сервиса с Axios

**src/services/api.config.ts:**
```typescript
import axios from 'axios';
import { Platform } from 'react-native';
import { environment, environmentAndroid } from '../environments/environment';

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
    timeout: 10000,
});

export default api;
```

**src/services/users.service.ts:**
```typescript
import User from '../models/user.entity';
import { UserRepository } from '../interfaces/user.repository';
import api from './api.config';

class UsersService implements UserRepository {
    async getAll(): Promise<User[]> {
        try {
            const response = await api.get<User[]>('/Users');
            return response.data;
        } catch (error) {
            console.error('Error fetching users:', error);
            throw error;
        }
    }

    async get(id: number): Promise<User> {
        try {
            const response = await api.get<User>(`/Users/${id}`);
            return response.data;
        } catch (error) {
            console.error(`Error fetching user ${id}:`, error);
            throw error;
        }
    }

    async create(user: User): Promise<User> {
        try {
            const response = await api.post<User>('/Users', user);
            return response.data;
        } catch (error) {
            console.error('Error creating user:', error);
            throw error;
        }
    }

    async update(user: User): Promise<User> {
        try {
            const response = await api.put<User>(`/Users/${user.id}`, user);
            return response.data;
        } catch (error) {
            console.error(`Error updating user ${user.id}:`, error);
            throw error;
        }
    }

    async del(id: number): Promise<boolean> {
        try {
            await api.delete(`/Users/${id}`);
            return true;
        } catch (error) {
            console.error(`Error deleting user ${id}:`, error);
            throw error;
        }
    }
}

export const usersService = new UsersService();
```

## 7. Создание компонента Header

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

interface HeaderProps {
    title: string;
    onHomePress?: () => void;
    onUsersPress?: () => void;
    showBackButton?: boolean;
    onBackPress?: () => void;
}

const Header: React.FC<HeaderProps> = ({
    title,
    onHomePress,
    onUsersPress,
    showBackButton,
    onBackPress
}) => {
    return (
        <SafeAreaView style={styles.safeArea}>
            <View style={styles.header}>
                <View style={styles.leftContainer}>
                    {showBackButton ? (
                        <TouchableOpacity onPress={onBackPress} style={styles.iconButton}>
                            <Icon name="arrow-back" size={24} color="#fff" />
                        </TouchableOpacity>
                    ) : null}
                    <Text style={styles.title}>{title}</Text>
                </View>
                
                <View style={styles.rightContainer}>
                    {onHomePress && (
                        <TouchableOpacity onPress={onHomePress} style={styles.iconButton}>
                            <Icon name="home" size={24} color="#fff" />
                        </TouchableOpacity>
                    )}
                    {onUsersPress && (
                        <TouchableOpacity onPress={onUsersPress} style={styles.iconButton}>
                            <Icon name="people" size={24} color="#fff" />
                        </TouchableOpacity>
                    )}
                </View>
            </View>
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
        fontSize: 20,
        fontWeight: '500',
        marginLeft: 8,
    },
    iconButton: {
        padding: 8,
    },
});

export default Header;
```

## 8. Создание компонента LoadingSpinner

**src/components/LoadingSpinner.tsx:**
```tsx
import React from 'react';
import {
    View,
    ActivityIndicator,
    StyleSheet,
    Modal,
    Text
} from 'react-native';

interface LoadingSpinnerProps {
    visible: boolean;
    text?: string;
}

const LoadingSpinner: React.FC<LoadingSpinnerProps> = ({ visible, text = 'Загрузка...' }) => {
    return (
        <Modal
            transparent
            animationType="fade"
            visible={visible}
            onRequestClose={() => {}}
        >
            <View style={styles.overlay}>
                <View style={styles.container}>
                    <ActivityIndicator size="large" color="#3f51b5" />
                    {text ? <Text style={styles.text}>{text}</Text> : null}
                </View>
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
        padding: 20,
        borderRadius: 10,
        flexDirection: 'row',
        alignItems: 'center',
        gap: 15,
    },
    text: {
        fontSize: 16,
        color: '#333',
    },
});

export default LoadingSpinner;
```

## 9. Создание экрана Home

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

const { width } = Dimensions.get('window');

interface HomeScreenProps {
    navigation: any;
}

const HomeScreen: React.FC<HomeScreenProps> = ({ navigation }) => {
    return (
        <ScrollView style={styles.container}>
            <View style={styles.content}>
                <View style={styles.welcomeCard}>
                    <Icon name="waving-hand" size={60} color="#3f51b5" />
                    <Text style={styles.welcomeTitle}>Добро пожаловать!</Text>
                    <Text style={styles.welcomeText}>
                        Это демонстрационное приложение на React Native
                    </Text>
                </View>

                <View style={styles.infoCard}>
                    <Text style={styles.infoTitle}>О приложении</Text>
                    <Text style={styles.infoText}>
                        SampleApp.RN - мобильная версия приложения для управления пользователями.
                        Приложение взаимодействует с REST API и демонстрирует основные возможности
                        React Native.
                    </Text>
                </View>

                <View style={styles.featuresContainer}>
                    <Text style={styles.featuresTitle}>Возможности:</Text>
                    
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

                    <View style={styles.featureItem}>
                        <Icon name="storage" size={24} color="#3f51b5" />
                        <View style={styles.featureTextContainer}>
                            <Text style={styles.featureTitle}>API интеграция</Text>
                            <Text style={styles.featureDescription}>
                                Взаимодействие с REST API
                            </Text>
                        </View>
                    </View>

                    <View style={styles.featureItem}>
                        <Icon name="palette" size={24} color="#3f51b5" />
                        <View style={styles.featureTextContainer}>
                            <Text style={styles.featureTitle}>Material Design</Text>
                            <Text style={styles.featureDescription}>
                                Современный интерфейс
                            </Text>
                        </View>
                    </View>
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

## 10. Создание экрана Users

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
import User from '../models/user.entity';
import LoadingSpinner from '../components/LoadingSpinner';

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
        return <LoadingSpinner visible={true} text="Загрузка пользователей..." />;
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

## 11. Создание главного компонента App

**src/App.tsx:**
```tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { StatusBar } from 'react-native';

import HomeScreen from './screens/HomeScreen';
import UsersScreen from './screens/UsersScreen';
import Header from './components/Header';

const Stack = createNativeStackNavigator();

const App: React.FC = () => {
    return (
        <SafeAreaProvider>
            <StatusBar backgroundColor="#3f51b5" barStyle="light-content" />
            <NavigationContainer>
                <Stack.Navigator
                    screenOptions={{
                        header: ({ navigation, route, options, back }) => (
                            <Header
                                title={options.title || route.name}
                                showBackButton={!!back}
                                onBackPress={navigation.goBack}
                                onHomePress={() => navigation.navigate('Home')}
                                onUsersPress={() => navigation.navigate('Users')}
                            />
                        ),
                    }}
                >
                    <Stack.Screen
                        name="Home"
                        component={HomeScreen}
                        options={{ title: 'Главная' }}
                    />
                    <Stack.Screen
                        name="Users"
                        component={UsersScreen}
                        options={{ title: 'Пользователи' }}
                    />
                </Stack.Navigator>
            </NavigationContainer>
        </SafeAreaProvider>
    );
};

export default App;
```

## 12. Обновление корневого файла index.js

**index.js:**
```javascript
/**
 * @format
 */

import {AppRegistry} from 'react-native';
import App from './src/App';
import {name as appName} from './app.json';

AppRegistry.registerComponent(appName, () => App);
```

## 13. Настройка Android для работы с локальным API

**android/app/src/main/AndroidManifest.xml:**
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <application
        android:usesCleartextTraffic="true"
        ...>
        ...
    </application>
</manifest>
```

## 14. Настройка iOS для работы с локальным API

**ios/SampleAppRn/Info.plist:**
```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

## 15. Скрипты для запуска

**package.json:**
```json
{
    "scripts": {
        "android": "react-native run-android",
        "ios": "react-native run-ios",
        "start": "react-native start",
        "test": "jest",
        "lint": "eslint ."
    }
}
```

## 16. Запуск приложения

```bash
# Запуск Metro bundler
npm start

# На другом терминале, для Android
npm run android

# Для iOS
npm run ios
```

## Сравнение Angular vs React Native подходов

| Angular | React Native |
|---------|--------------|
| `ng new` | `react-native init` |
| Компоненты с шаблонами | JSX компоненты |
| `ng serve` | `npm start` + `npm run android/ios` |
| `HttpClient` + RxJS | `axios` + Promise/async-await |
| Material Design через Angular Material | React Native Paper или Native Base |
| Роутинг через `RouterModule` | React Navigation |
| CSS стили | StyleSheet API |

## Особенности React Native реализации

1. **Платформозависимые URL**: Разные URL для Android эмулятора и iOS
2. **Нативные компоненты**: Использование React Native компонентов вместо HTML
3. **Стилизация**: StyleSheet API вместо CSS
4. **Навигация**: React Navigation вместо веб-роутинга
5. **Сетевые запросы**: Особые настройки для localhost на эмуляторах

Эта реализация полностью воспроизводит функциональность Angular приложения на React Native с учетом особенностей мобильной разработки.