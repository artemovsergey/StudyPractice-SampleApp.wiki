В этом спринте мы создадим профиль пользователя с меню в хедере и динамическим экраном для просмотра профиля.

## 1. Установка дополнительных зависимостей

```bash
npm install @react-native-async-storage/async-storage
npm install react-native-vector-icons
npm install @react-navigation/bottom-tabs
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
    token?: string;
    password?: string;
}
```

## 3. Создание компонента профиля в хедере

**src/components/Header.tsx:**
```tsx
import React, { useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    SafeAreaView,
    Platform,
    StatusBar,
    Modal,
    FlatList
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
    const [menuVisible, setMenuVisible] = useState(false);

    const handleLogout = async () => {
        setMenuVisible(false);
        await logout();
        navigation.replace('Auth');
    };

    const handleProfilePress = () => {
        setMenuVisible(false);
        if (currentUser) {
            navigation.navigate('Profile', { userId: currentUser.id });
        }
    };

    const handleEditPress = () => {
        setMenuVisible(false);
        if (currentUser) {
            navigation.navigate('Edit', { userId: currentUser.id });
        }
    };

    const handleSettingsPress = () => {
        setMenuVisible(false);
        navigation.navigate('Settings');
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
                                onPress={() => setMenuVisible(true)}
                                style={styles.iconButton}
                            >
                                <Icon name="account-circle" size={24} color="#fff" />
                            </TouchableOpacity>
                        </>
                    )}
                </View>
            </View>

            {/* Меню профиля */}
            <Modal
                visible={menuVisible}
                transparent
                animationType="fade"
                onRequestClose={() => setMenuVisible(false)}
            >
                <TouchableOpacity
                    style={styles.modalOverlay}
                    activeOpacity={1}
                    onPress={() => setMenuVisible(false)}
                >
                    <View style={styles.menuContainer}>
                        <View style={styles.menuHeader}>
                            <Icon name="account-circle" size={40} color="#3f51b5" />
                            <View style={styles.userInfo}>
                                <Text style={styles.userName}>{currentUser?.name || 'Пользователь'}</Text>
                                <Text style={styles.userLogin}>@{currentUser?.login}</Text>
                            </View>
                        </View>

                        <TouchableOpacity
                            style={styles.menuItem}
                            onPress={handleProfilePress}
                        >
                            <Icon name="person" size={20} color="#666" />
                            <Text style={styles.menuItemText}>Профиль</Text>
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={styles.menuItem}
                            onPress={handleEditPress}
                        >
                            <Icon name="edit" size={20} color="#666" />
                            <Text style={styles.menuItemText}>Редактировать</Text>
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={styles.menuItem}
                            onPress={handleSettingsPress}
                        >
                            <Icon name="settings" size={20} color="#666" />
                            <Text style={styles.menuItemText}>Настройки</Text>
                        </TouchableOpacity>

                        <View style={styles.menuDivider} />

                        <TouchableOpacity
                            style={[styles.menuItem, styles.logoutItem]}
                            onPress={handleLogout}
                        >
                            <Icon name="logout" size={20} color="#f44336" />
                            <Text style={[styles.menuItemText, styles.logoutText]}>Выход</Text>
                        </TouchableOpacity>
                    </View>
                </TouchableOpacity>
            </Modal>
        </SafeAreaView>
    );
};

const styles = StyleSheet.create({
    safeArea: {
        backgroundColor: '#3f51b5',
        paddingTop: Platform.OS === 'android' ? StatusBar.currentHeight : 0,
        zIndex: 1000,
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
    modalOverlay: {
        flex: 1,
        backgroundColor: 'rgba(0, 0, 0, 0.5)',
        justifyContent: 'flex-start',
        alignItems: 'flex-end',
    },
    menuContainer: {
        backgroundColor: '#fff',
        borderRadius: 12,
        marginTop: Platform.OS === 'ios' ? 90 : 70,
        marginRight: 16,
        minWidth: 200,
        elevation: 5,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.25,
        shadowRadius: 4,
    },
    menuHeader: {
        flexDirection: 'row',
        alignItems: 'center',
        padding: 16,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    userInfo: {
        marginLeft: 12,
    },
    userName: {
        fontSize: 14,
        fontWeight: '600',
        color: '#333',
    },
    userLogin: {
        fontSize: 12,
        color: '#666',
        marginTop: 2,
    },
    menuItem: {
        flexDirection: 'row',
        alignItems: 'center',
        padding: 16,
        gap: 12,
    },
    menuItemText: {
        fontSize: 14,
        color: '#333',
    },
    menuDivider: {
        height: 1,
        backgroundColor: '#f0f0f0',
        marginVertical: 8,
    },
    logoutItem: {
        paddingVertical: 12,
    },
    logoutText: {
        color: '#f44336',
    },
});

export default Header;
```

## 4. Создание экрана профиля пользователя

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
    Share,
    RefreshControl
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { usersService } from '../services/users.service';
import { useAuth } from '../contexts/AuthContext';
import { AuthGuard } from '../components/guards/AuthGuard';
import { LoadingSpinner } from '../components/LoadingSpinner';
import User from '../models/user.entity';

interface ProfileScreenProps {
    navigation: any;
    route: any;
}

const ProfileScreen: React.FC<ProfileScreenProps> = ({ navigation, route }) => {
    const { userId } = route.params;
    const [user, setUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);
    const [refreshing, setRefreshing] = useState(false);
    const [error, setError] = useState<string | null>(null);
    const { currentUser, token } = useAuth();

    useEffect(() => {
        loadUser();
    }, [userId]);

    const loadUser = async () => {
        try {
            setError(null);
            const data = await usersService.get(userId);
            setUser(data);
        } catch (err) {
            setError('Не удалось загрузить профиль пользователя');
            console.error(err);
        } finally {
            setLoading(false);
            setRefreshing(false);
        }
    };

    const onRefresh = () => {
        setRefreshing(true);
        loadUser();
    };

    const handleShare = async () => {
        try {
            await Share.share({
                message: `Пользователь: ${user?.name || user?.login}\nЛогин: ${user?.login}\nID: ${user?.id}`,
                title: 'Профиль пользователя',
            });
        } catch (error) {
            console.error(error);
        }
    };

    const handleEdit = () => {
        navigation.navigate('Edit', { userId: user?.id });
    };

    const handleBack = () => {
        navigation.goBack();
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
                <TouchableOpacity style={styles.backButton} onPress={handleBack}>
                    <Text style={styles.backButtonText}>Назад</Text>
                </TouchableOpacity>
            </View>
        );
    }

    return (
        <ScrollView 
            style={styles.container}
            refreshControl={
                <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
            }
        >
            <View style={styles.content}>
                {/* Кнопка назад */}
                <TouchableOpacity style={styles.backIcon} onPress={handleBack}>
                    <Icon name="arrow-back" size={24} color="#666" />
                </TouchableOpacity>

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

                {/* Статистика */}
                <View style={styles.statsCard}>
                    <Text style={styles.statsTitle}>Статистика</Text>
                    
                    <View style={styles.statsRow}>
                        <View style={styles.statItem}>
                            <Icon name="event" size={24} color="#3f51b5" />
                            <Text style={styles.statValue}>Активен</Text>
                            <Text style={styles.statLabel}>Статус</Text>
                        </View>
                        
                        <View style={styles.statItem}>
                            <Icon name="vpn-key" size={24} color={user.token ? "#4caf50" : "#f44336"} />
                            <Text style={[styles.statValue, { color: user.token ? "#4caf50" : "#f44336" }]}>
                                {user.token ? 'Есть' : 'Нет'}
                            </Text>
                            <Text style={styles.statLabel}>Токен</Text>
                        </View>
                    </View>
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
                            onPress={handleEdit}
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
                        <Text style={styles.tokenHint}>
                            Используется для авторизации запросов к API
                        </Text>
                    </View>
                )}

                {/* Информация о последнем обновлении */}
                <Text style={styles.lastUpdate}>
                    Последнее обновление: {new Date().toLocaleTimeString()}
                </Text>
            </View>
        </ScrollView>
    );
};

// Оборачиваем в AuthGuard для защиты маршрута
export default function ProtectedProfileScreen(props: ProfileScreenProps) {
    return (
        <AuthGuard navigation={props.navigation} redirectTo="Auth">
            <ProfileScreen {...props} />
        </AuthGuard>
    );
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    content: {
        padding: 16,
    },
    backIcon: {
        marginBottom: 16,
        alignSelf: 'flex-start',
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
        fontSize: 18,
        fontWeight: '600',
        color: '#333',
        marginBottom: 16,
    },
    statsRow: {
        flexDirection: 'row',
        justifyContent: 'space-around',
    },
    statItem: {
        alignItems: 'center',
        gap: 4,
    },
    statValue: {
        fontSize: 16,
        fontWeight: '600',
        color: '#333',
        marginTop: 4,
    },
    statLabel: {
        fontSize: 12,
        color: '#666',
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
        marginBottom: 8,
    },
    tokenHint: {
        fontSize: 11,
        color: '#666',
        fontStyle: 'italic',
    },
    lastUpdate: {
        fontSize: 11,
        color: '#999',
        textAlign: 'center',
        marginTop: 8,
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
        marginBottom: 8,
    },
    retryText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '600',
    },
    backButton: {
        paddingHorizontal: 24,
        paddingVertical: 12,
        borderRadius: 8,
        borderWidth: 1,
        borderColor: '#3f51b5',
    },
    backButtonText: {
        color: '#3f51b5',
        fontSize: 14,
        fontWeight: '600',
    },
});
```

## 5. Создание экрана редактирования профиля

**src/screens/EditProfileScreen.tsx:**
```tsx
import React, { useEffect, useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    ScrollView,
    TouchableOpacity,
    Alert,
    TextInput,
    KeyboardAvoidingView,
    Platform
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { usersService } from '../services/users.service';
import { useAuth } from '../contexts/AuthContext';
import { AuthGuard } from '../components/guards/AuthGuard';
import { LoadingSpinner } from '../components/LoadingSpinner';
import { FormInput } from '../components/FormInput';
import User from '../models/user.entity';

interface EditProfileScreenProps {
    navigation: any;
    route: any;
}

const EditProfileScreen: React.FC<EditProfileScreenProps> = ({ navigation, route }) => {
    const { userId } = route.params;
    const [user, setUser] = useState<User | null>(null);
    const [formData, setFormData] = useState({
        name: '',
        login: '',
        password: ''
    });
    const [loading, setLoading] = useState(true);
    const [saving, setSaving] = useState(false);
    const [error, setError] = useState<string | null>(null);
    const { currentUser, token } = useAuth();

    useEffect(() => {
        // Проверяем, что пользователь редактирует свой профиль
        if (currentUser && userId !== currentUser.id) {
            Alert.alert(
                'Ошибка',
                'Вы можете редактировать только свой профиль',
                [{ text: 'OK', onPress: () => navigation.goBack() }]
            );
            return;
        }

        loadUser();
    }, [userId, currentUser]);

    const loadUser = async () => {
        try {
            setLoading(true);
            setError(null);
            const data = await usersService.get(userId);
            setUser(data);
            setFormData({
                name: data.name || '',
                login: data.login,
                password: ''
            });
        } catch (err) {
            setError('Не удалось загрузить данные пользователя');
            console.error(err);
        } finally {
            setLoading(false);
        }
    };

    const handleSave = async () => {
        if (!formData.login.trim()) {
            Alert.alert('Ошибка', 'Логин не может быть пустым');
            return;
        }

        try {
            setSaving(true);
            setError(null);

            const updatedUser = {
                ...user,
                name: formData.name,
                login: formData.login,
                ...(formData.password ? { password: formData.password } : {})
            };

            await usersService.update(updatedUser as User);
            Alert.alert(
                'Успех',
                'Профиль успешно обновлен',
                [{ text: 'OK', onPress: () => navigation.goBack() }]
            );
        } catch (err: any) {
            const errors = err.response?.data?.errors;
            if (errors) {
                const messages = Object.values(errors).flat().join('\n');
                setError(messages);
            } else {
                setError(err.response?.data?.message || 'Ошибка при обновлении профиля');
            }
        } finally {
            setSaving(false);
        }
    };

    if (loading) {
        return <LoadingSpinner fullScreen text="Загрузка профиля..." />;
    }

    if (error) {
        return (
            <View style={styles.errorContainer}>
                <Icon name="error-outline" size={60} color="#f44336" />
                <Text style={styles.errorText}>{error}</Text>
                <TouchableOpacity style={styles.retryButton} onPress={loadUser}>
                    <Text style={styles.retryText}>Повторить</Text>
                </TouchableOpacity>
            </View>
        );
    }

    return (
        <KeyboardAvoidingView
            style={styles.container}
            behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        >
            <ScrollView contentContainerStyle={styles.scrollContent}>
                <View style={styles.content}>
                    {/* Заголовок */}
                    <View style={styles.header}>
                        <TouchableOpacity onPress={() => navigation.goBack()} style={styles.closeButton}>
                            <Icon name="close" size={24} color="#666" />
                        </TouchableOpacity>
                        <Text style={styles.title}>Редактирование профиля</Text>
                        <TouchableOpacity onPress={handleSave} disabled={saving}>
                            <Text style={[styles.saveButton, saving && styles.saveButtonDisabled]}>
                                {saving ? 'Сохранение...' : 'Сохранить'}
                            </Text>
                        </TouchableOpacity>
                    </View>

                    {/* Аватар */}
                    <View style={styles.avatarSection}>
                        <View style={styles.avatar}>
                            <Text style={styles.avatarText}>
                                {formData.name?.charAt(0).toUpperCase() || formData.login.charAt(0).toUpperCase()}
                            </Text>
                        </View>
                        <TouchableOpacity style={styles.changeAvatarButton}>
                            <Text style={styles.changeAvatarText}>Изменить фото</Text>
                        </TouchableOpacity>
                    </View>

                    {/* Форма */}
                    <View style={styles.form}>
                        <FormInput
                            label="Имя"
                            value={formData.name}
                            onChangeText={(text) => setFormData({ ...formData, name: text })}
                            icon="badge"
                            autoCapitalize="words"
                        />

                        <FormInput
                            label="Логин"
                            value={formData.login}
                            onChangeText={(text) => setFormData({ ...formData, login: text })}
                            icon="person"
                            required
                        />

                        <FormInput
                            label="Новый пароль (оставьте пустым, если не хотите менять)"
                            value={formData.password}
                            onChangeText={(text) => setFormData({ ...formData, password: text })}
                            secureTextEntry
                            icon="lock"
                        />

                        {token && (
                            <View style={styles.tokenInfo}>
                                <Icon name="vpn-key" size={16} color="#4caf50" />
                                <Text style={styles.tokenInfoText}>
                                    JWT токен останется активным после обновления
                                </Text>
                            </View>
                        )}
                    </View>

                    {/* Информация о пользователе */}
                    <View style={styles.infoCard}>
                        <Text style={styles.infoTitle}>Информация</Text>
                        <Text style={styles.infoText}>
                            ID: {user?.id}
                        </Text>
                        <Text style={styles.infoText}>
                            Текущий токен: {token ? 'Активен' : 'Не активен'}
                        </Text>
                    </View>
                </View>
            </ScrollView>
        </KeyboardAvoidingView>
    );
};

export default function ProtectedEditProfileScreen(props: EditProfileScreenProps) {
    return (
        <AuthGuard navigation={props.navigation} redirectTo="Auth">
            <EditProfileScreen {...props} />
        </AuthGuard>
    );
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    scrollContent: {
        flexGrow: 1,
    },
    content: {
        padding: 16,
    },
    header: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        marginBottom: 24,
    },
    closeButton: {
        padding: 8,
    },
    title: {
        fontSize: 18,
        fontWeight: '600',
        color: '#333',
    },
    saveButton: {
        fontSize: 16,
        color: '#3f51b5',
        fontWeight: '600',
        padding: 8,
    },
    saveButtonDisabled: {
        color: '#999',
    },
    avatarSection: {
        alignItems: 'center',
        marginBottom: 24,
    },
    avatar: {
        width: 100,
        height: 100,
        borderRadius: 50,
        backgroundColor: '#3f51b5',
        justifyContent: 'center',
        alignItems: 'center',
        marginBottom: 12,
    },
    avatarText: {
        color: '#fff',
        fontSize: 40,
        fontWeight: 'bold',
    },
    changeAvatarButton: {
        padding: 8,
    },
    changeAvatarText: {
        color: '#3f51b5',
        fontSize: 14,
    },
    form: {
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
    tokenInfo: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#e8f5e8',
        padding: 12,
        borderRadius: 8,
        marginTop: 8,
        gap: 8,
    },
    tokenInfoText: {
        fontSize: 12,
        color: '#4caf50',
        flex: 1,
    },
    infoCard: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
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
        marginBottom: 8,
    },
    infoText: {
        fontSize: 14,
        color: '#666',
        marginBottom: 4,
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
```

## 6. Обновление навигации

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
import EditProfileScreen from './screens/EditProfileScreen';
import AuthScreen from './screens/AuthScreen';
import SignScreen from './screens/SignScreen';
import LoadingDemoScreen from './screens/LoadingDemoScreen';
import Header from './components/Header';

export type RootStackParamList = {
    Home: undefined;
    Users: undefined;
    Profile: { userId: number };
    Edit: { userId: number };
    Auth: { registered?: boolean; returnUrl?: string } | undefined;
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
                                           route.name === 'Edit' ? 'Редактирование' :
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
                        <Stack.Screen name="Edit" component={EditProfileScreen} />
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

## 7. Обновление экрана Users с навигацией к профилю

**src/screens/UsersScreen.tsx** (добавляем обработчик нажатия):

```tsx
const handleUserPress = (user: User) => {
    navigation.navigate('Profile', { userId: user.id });
};
```

## Тестирование функциональности

1. **Меню профиля**:
   - Авторизуйтесь в системе
   - Нажмите на иконку профиля в хедере
   - Должно открыться меню с пунктами "Профиль", "Редактировать", "Выход"

2. **Просмотр профиля**:
   - Нажмите "Профиль" в меню
   - Должна открыться страница с информацией о пользователе
   - Для своего профиля отображается звездочка и JWT токен

3. **Редактирование профиля**:
   - Нажмите "Редактировать" в меню или на странице профиля
   - Измените данные и сохраните
   - Появится уведомление об успехе

4. **Защита маршрутов**:
   - Выйдите из системы
   - Попробуйте перейти напрямую по экрану профиля через Deeplink
   - Должен сработать AuthGuard и перенаправить на страницу входа

5. **Навигация по пользователям**:
   - На экране пользователей нажмите на любого пользователя
   - Откроется его профиль (с ограниченными правами)

## Сравнение Angular vs React Native подходов для профиля

| Angular | React Native |
|---------|--------------|
| `ActivatedRoute` для получения параметров | `route.params` |
| `router.navigate()` | `navigation.navigate()` |
| `authService.currentUser()` | `useAuth()` хук |
| `mat-menu` | Кастомный `Modal` с меню |
| `{{ user.login }}` | `{user.login}` в JSX |
| `@if` в шаблоне | Тернарные операторы |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint7
git checkout -b sprint7

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint7: Профиль пользователя"

# Переключение на master
git checkout master

# Ребейз sprint7 в master
git rebase sprint7
```

Эта реализация полностью воспроизводит функциональность Angular профиля пользователя на React Native с:
- Выпадающим меню профиля в хедере
- Защищенным экраном профиля с параметром id
- Загрузкой данных пользователя по ID из API
- Редактированием профиля (только для своего профиля)
- Отображением JWT токена в профиле
- Навигацией между профилями пользователей
- Pull-to-refresh для обновления данных