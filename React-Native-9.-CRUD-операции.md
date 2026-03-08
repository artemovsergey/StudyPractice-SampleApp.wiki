В этом спринте мы добавим полноценные CRUD операции: создание, удаление и обновление пользователей.

## 1. Установка дополнительных зависимостей

```bash
npm install react-native-vector-icons
npm install @react-native-async-storage/async-storage
npm install react-native-safe-area-context
npm install react-native-screens
npm install @react-navigation/native @react-navigation/native-stack
npm install react-native-gesture-handler
npm install react-native-modal

# Для iOS
cd ios && pod install && cd ..
```

## 2. Создание сервиса для уведомлений

**src/services/message.service.ts:**
```typescript
import { Alert, Platform } from 'react-native';

class MessageService {
    message(text: string, duration: number = 3000) {
        Alert.alert('Успех', text, [{ text: 'OK' }]);
    }

    error(text: string, duration: number = 3000) {
        Alert.alert('Ошибка', text, [{ text: 'OK' }]);
    }

    info(text: string, duration: number = 3000) {
        Alert.alert('Информация', text, [{ text: 'OK' }]);
    }

    warning(text: string, duration: number = 3000) {
        Alert.alert('Предупреждение', text, [{ text: 'OK' }]);
    }

    confirm(title: string, message: string, onConfirm: () => void, onCancel?: () => void) {
        Alert.alert(
            title,
            message,
            [
                {
                    text: 'Отмена',
                    style: 'cancel',
                    onPress: onCancel
                },
                {
                    text: 'Подтвердить',
                    onPress: onConfirm,
                    style: 'destructive'
                }
            ]
        );
    }
}

export const messageService = new MessageService();
```

## 3. Создание компонента AddUserModal

**src/components/AddUserModal.tsx:**
```tsx
import React, { useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    Modal,
    TouchableOpacity,
    ScrollView,
    KeyboardAvoidingView,
    Platform,
    ActivityIndicator
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { FormInput } from './FormInput';
import User from '../models/user.entity';

interface AddUserModalProps {
    visible: boolean;
    onClose: () => void;
    onSave: (user: Partial<User>) => void;
}

export const AddUserModal: React.FC<AddUserModalProps> = ({
    visible,
    onClose,
    onSave
}) => {
    const [user, setUser] = useState<Partial<User>>({
        login: '',
        password: '',
        name: ''
    });
    const [showPassword, setShowPassword] = useState(false);
    const [errors, setErrors] = useState<{ [key: string]: string }>({});
    const [loading, setLoading] = useState(false);

    const validate = (): boolean => {
        const newErrors: { [key: string]: string } = {};

        if (!user.login?.trim()) {
            newErrors.login = 'Логин обязателен';
        }
        if (!user.password?.trim()) {
            newErrors.password = 'Пароль обязателен';
        }
        if (user.password && user.password.length < 3) {
            newErrors.password = 'Пароль должен содержать минимум 3 символа';
        }

        setErrors(newErrors);
        return Object.keys(newErrors).length === 0;
    };

    const handleSave = () => {
        if (validate()) {
            setLoading(true);
            onSave(user);
            // Сброс формы
            setUser({ login: '', password: '', name: '' });
            setErrors({});
            setLoading(false);
            onClose();
        }
    };

    const handleCancel = () => {
        setUser({ login: '', password: '', name: '' });
        setErrors({});
        onClose();
    };

    const handleChange = (field: keyof User) => (text: string) => {
        setUser(prev => ({ ...prev, [field]: text }));
        // Очищаем ошибку для этого поля при изменении
        if (errors[field]) {
            setErrors(prev => ({ ...prev, [field]: '' }));
        }
    };

    const isValid = user.login?.trim() && user.password?.trim() && user.password.length >= 3;

    return (
        <Modal
            visible={visible}
            animationType="slide"
            transparent
            onRequestClose={handleCancel}
        >
            <KeyboardAvoidingView
                style={styles.container}
                behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
            >
                <View style={styles.overlay}>
                    <View style={styles.modal}>
                        <View style={styles.header}>
                            <Icon name="person-add" size={24} color="#3f51b5" />
                            <Text style={styles.title}>Создание пользователя</Text>
                            <TouchableOpacity onPress={handleCancel}>
                                <Icon name="close" size={24} color="#666" />
                            </TouchableOpacity>
                        </View>

                        <ScrollView style={styles.content} showsVerticalScrollIndicator={false}>
                            <FormInput
                                label="Логин"
                                value={user.login || ''}
                                onChangeText={handleChange('login')}
                                error={errors.login}
                                touched={true}
                                required
                                icon="person"
                            />

                            <FormInput
                                label="Пароль"
                                value={user.password || ''}
                                onChangeText={handleChange('password')}
                                error={errors.password}
                                touched={true}
                                secureTextEntry={!showPassword}
                                required
                                icon="lock"
                            />

                            <FormInput
                                label="Имя"
                                value={user.name || ''}
                                onChangeText={handleChange('name')}
                                icon="badge"
                                autoCapitalize="words"
                            />
                        </ScrollView>

                        <View style={styles.footer}>
                            <TouchableOpacity
                                style={styles.cancelButton}
                                onPress={handleCancel}
                            >
                                <Text style={styles.cancelButtonText}>Отмена</Text>
                            </TouchableOpacity>

                            <TouchableOpacity
                                style={[styles.saveButton, !isValid && styles.saveButtonDisabled]}
                                onPress={handleSave}
                                disabled={!isValid || loading}
                            >
                                {loading ? (
                                    <ActivityIndicator color="#fff" size="small" />
                                ) : (
                                    <Text style={styles.saveButtonText}>Создать</Text>
                                )}
                            </TouchableOpacity>
                        </View>
                    </View>
                </View>
            </KeyboardAvoidingView>
        </Modal>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
    },
    overlay: {
        flex: 1,
        backgroundColor: 'rgba(0, 0, 0, 0.5)',
        justifyContent: 'center',
        alignItems: 'center',
    },
    modal: {
        backgroundColor: '#fff',
        borderRadius: 12,
        width: '90%',
        maxWidth: 400,
        maxHeight: '80%',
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
        padding: 16,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    title: {
        fontSize: 18,
        fontWeight: '600',
        color: '#333',
        flex: 1,
        marginLeft: 12,
    },
    content: {
        padding: 16,
        maxHeight: 400,
    },
    footer: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'flex-end',
        padding: 16,
        borderTopWidth: 1,
        borderTopColor: '#f0f0f0',
        gap: 12,
    },
    cancelButton: {
        paddingVertical: 10,
        paddingHorizontal: 16,
        borderRadius: 8,
        backgroundColor: '#f5f5f5',
    },
    cancelButtonText: {
        color: '#666',
        fontSize: 14,
        fontWeight: '500',
    },
    saveButton: {
        paddingVertical: 10,
        paddingHorizontal: 16,
        borderRadius: 8,
        backgroundColor: '#3f51b5',
        minWidth: 100,
        alignItems: 'center',
    },
    saveButtonDisabled: {
        backgroundColor: '#9fa8da',
    },
    saveButtonText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '500',
    },
});
```

## 4. Создание компонента ConfirmDialog

**src/components/ConfirmDialog.tsx:**
```tsx
import React from 'react';
import {
    View,
    Text,
    StyleSheet,
    Modal,
    TouchableOpacity
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface ConfirmDialogProps {
    visible: boolean;
    title?: string;
    message: string;
    confirmText?: string;
    cancelText?: string;
    onConfirm: () => void;
    onCancel: () => void;
    severity?: 'error' | 'warning' | 'info';
}

export const ConfirmDialog: React.FC<ConfirmDialogProps> = ({
    visible,
    title = 'Подтверждение',
    message,
    confirmText = 'Удалить',
    cancelText = 'Отмена',
    onConfirm,
    onCancel,
    severity = 'error'
}) => {
    const getIcon = () => {
        switch (severity) {
            case 'error':
                return <Icon name="error" size={40} color="#f44336" />;
            case 'warning':
                return <Icon name="warning" size={40} color="#ff9800" />;
            case 'info':
                return <Icon name="info" size={40} color="#2196f3" />;
            default:
                return <Icon name="error" size={40} color="#f44336" />;
        }
    };

    const getColor = () => {
        switch (severity) {
            case 'error': return '#f44336';
            case 'warning': return '#ff9800';
            case 'info': return '#2196f3';
            default: return '#f44336';
        }
    };

    return (
        <Modal
            visible={visible}
            transparent
            animationType="fade"
            onRequestClose={onCancel}
        >
            <View style={styles.overlay}>
                <View style={styles.dialog}>
                    <View style={styles.iconContainer}>
                        {getIcon()}
                    </View>
                    
                    <Text style={styles.title}>{title}</Text>
                    <Text style={styles.message}>{message}</Text>
                    
                    <View style={styles.actions}>
                        <TouchableOpacity
                            style={styles.cancelButton}
                            onPress={onCancel}
                        >
                            <Text style={styles.cancelButtonText}>{cancelText}</Text>
                        </TouchableOpacity>
                        
                        <TouchableOpacity
                            style={[styles.confirmButton, { backgroundColor: getColor() }]}
                            onPress={onConfirm}
                        >
                            <Text style={styles.confirmButtonText}>{confirmText}</Text>
                        </TouchableOpacity>
                    </View>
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
    dialog: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 24,
        width: '80%',
        maxWidth: 400,
        alignItems: 'center',
        elevation: 5,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.25,
        shadowRadius: 4,
    },
    iconContainer: {
        marginBottom: 16,
    },
    title: {
        fontSize: 18,
        fontWeight: '600',
        color: '#333',
        marginBottom: 8,
        textAlign: 'center',
    },
    message: {
        fontSize: 14,
        color: '#666',
        marginBottom: 24,
        textAlign: 'center',
        lineHeight: 20,
    },
    actions: {
        flexDirection: 'row',
        justifyContent: 'flex-end',
        gap: 12,
        width: '100%',
    },
    cancelButton: {
        flex: 1,
        paddingVertical: 12,
        paddingHorizontal: 16,
        borderRadius: 8,
        backgroundColor: '#f5f5f5',
        alignItems: 'center',
    },
    cancelButtonText: {
        color: '#666',
        fontSize: 14,
        fontWeight: '500',
    },
    confirmButton: {
        flex: 1,
        paddingVertical: 12,
        paddingHorizontal: 16,
        borderRadius: 8,
        alignItems: 'center',
    },
    confirmButtonText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '500',
    },
});
```

## 5. Обновление экрана Users с CRUD операциями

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
    TouchableOpacity,
    ActivityIndicator
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { usersService } from '../services/users.service';
import { messageService } from '../services/message.service';
import { useAuth } from '../contexts/AuthContext';
import { AuthGuard } from '../components/guards/AuthGuard';
import { LoadingSpinner } from '../components/LoadingSpinner';
import { SearchBar } from '../components/SearchBar';
import { SortHeader } from '../components/SortHeader';
import { Pagination } from '../components/Pagination';
import { AddUserModal } from '../components/AddUserModal';
import { ConfirmDialog } from '../components/ConfirmDialog';
import { useSort } from '../hooks/useSort';
import { useSearch } from '../hooks/useSearch';
import { usePagination } from '../hooks/usePagination';
import User from '../models/user.entity';

interface UsersScreenProps {
    navigation: any;
}

const UsersContent: React.FC<UsersScreenProps> = ({ navigation }) => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState(true);
    const [refreshing, setRefreshing] = useState(false);
    const [error, setError] = useState<string | null>(null);
    const [addModalVisible, setAddModalVisible] = useState(false);
    const [deleteDialogVisible, setDeleteDialogVisible] = useState(false);
    const [userToDelete, setUserToDelete] = useState<User | null>(null);
    const { currentUser } = useAuth();

    // Загрузка данных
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
                setTimeout(() => {
                    navigation.replace('Auth', { returnUrl: 'Users' });
                }, 2000);
            } else {
                setError('Не удалось загрузить пользователей');
            }
            console.error(err);
        } finally {
            setLoading(false);
            setRefreshing(false);
        }
    };

    const onRefresh = () => {
        setRefreshing(true);
        loadUsers();
    };

    // Поиск
    const {
        searchText,
        filteredData: searchedUsers,
        handleSearch,
        clearSearch
    } = useSearch(users, {
        searchableFields: ['login', 'name', 'id']
    });

    // Сортировка
    const {
        sortedData: sortedUsers,
        sortConfig,
        requestSort
    } = useSort(searchedUsers, { key: 'id', direction: 'asc' });

    // Пагинация
    const {
        paginatedData: paginatedUsers,
        page,
        rowsPerPage,
        rowsPerPageOptions,
        handleChangePage,
        handleChangeRowsPerPage,
        resetPagination,
        totalCount,
        totalPages,
        from,
        to,
        hasNextPage,
        hasPrevPage,
        nextPage,
        prevPage
    } = usePagination(sortedUsers, { initialRowsPerPage: 5 });

    // Сброс пагинации при поиске
    useEffect(() => {
        resetPagination();
    }, [searchText]);

    // CRUD операции
    const handleAddUser = async (newUser: Partial<User>) => {
        try {
            await usersService.create(newUser as User);
            messageService.message('Пользователь успешно создан');
            loadUsers();
        } catch (err: any) {
            const errors = err.response?.data?.errors;
            if (errors) {
                const messages = Object.values(errors).flat().join('\n');
                messageService.error(messages);
            } else {
                messageService.error(err.response?.data?.message || 'Ошибка при создании пользователя');
            }
        }
    };

    const handleDeletePress = (user: User) => {
        setUserToDelete(user);
        setDeleteDialogVisible(true);
    };

    const handleDeleteConfirm = async () => {
        if (!userToDelete) return;

        try {
            setDeleteDialogVisible(false);
            await usersService.del(userToDelete.id);
            messageService.message(`Пользователь ${userToDelete.login} удален`);
            loadUsers();
        } catch (err: any) {
            messageService.error(err.response?.data?.message || 'Ошибка при удалении пользователя');
        } finally {
            setUserToDelete(null);
        }
    };

    const handleDeleteCancel = () => {
        setDeleteDialogVisible(false);
        setUserToDelete(null);
    };

    const handleUserPress = (user: User) => {
        navigation.navigate('Profile', { userId: user.id });
    };

    const handleEditPress = (user: User) => {
        navigation.navigate('Edit', { userId: user.id });
    };

    const renderUserItem = ({ item, index }: { item: User; index: number }) => (
        <View style={[
            styles.userCard,
            index % 2 === 0 ? styles.cardEven : styles.cardOdd
        ]}>
            <TouchableOpacity
                style={styles.userInfoContainer}
                onPress={() => handleUserPress(item)}
                activeOpacity={0.7}
            >
                <View style={[styles.userAvatar, currentUser?.id === item.id && styles.currentUserAvatar]}>
                    <Text style={styles.userAvatarText}>
                        {item.name?.charAt(0).toUpperCase() || item.login.charAt(0).toUpperCase()}
                    </Text>
                    {currentUser?.id === item.id && (
                        <View style={styles.currentUserBadge}>
                            <Icon name="star" size={12} color="#fff" />
                        </View>
                    )}
                </View>
                
                <View style={styles.userInfo}>
                    <Text style={styles.userName} numberOfLines={1}>
                        {item.name || 'Без имени'}
                    </Text>
                    <Text style={styles.userLogin}>@{item.login}</Text>
                    <Text style={styles.userId}>ID: {item.id}</Text>
                </View>
            </TouchableOpacity>

            <View style={styles.actionButtons}>
                <TouchableOpacity
                    style={styles.actionButton}
                    onPress={() => handleEditPress(item)}
                >
                    <Icon name="edit" size={20} color="#3f51b5" />
                </TouchableOpacity>

                {currentUser?.id !== item.id && (
                    <TouchableOpacity
                        style={styles.actionButton}
                        onPress={() => handleDeletePress(item)}
                    >
                        <Icon name="delete" size={20} color="#f44336" />
                    </TouchableOpacity>
                )}
            </View>
        </View>
    );

    const renderHeader = () => (
        <View style={styles.headerContainer}>
            <View style={styles.statsContainer}>
                <Text style={styles.statsText}>
                    Показано: {paginatedUsers.length} из {totalCount}
                </Text>
                <Text style={styles.statsText}>
                    Всего: {users.length}
                </Text>
                <TouchableOpacity
                    style={styles.addButton}
                    onPress={() => setAddModalVisible(true)}
                >
                    <Icon name="add" size={20} color="#fff" />
                    <Text style={styles.addButtonText}>Создать</Text>
                </TouchableOpacity>
            </View>

            {/* Заголовки сортировки */}
            <View style={styles.sortHeader}>
                <SortHeader
                    title="ID"
                    active={sortConfig.key === 'id'}
                    direction={sortConfig.direction}
                    onPress={() => requestSort('id')}
                    style={styles.sortId}
                />
                <SortHeader
                    title="Имя"
                    active={sortConfig.key === 'name'}
                    direction={sortConfig.direction}
                    onPress={() => requestSort('name')}
                    style={styles.sortName}
                />
                <SortHeader
                    title="Логин"
                    active={sortConfig.key === 'login'}
                    direction={sortConfig.direction}
                    onPress={() => requestSort('login')}
                    style={styles.sortLogin}
                />
                <View style={styles.sortAction} />
            </View>
        </View>
    );

    const renderFooter = () => (
        <Pagination
            page={page}
            totalPages={totalPages}
            rowsPerPage={rowsPerPage}
            rowsPerPageOptions={rowsPerPageOptions}
            onPageChange={handleChangePage}
            onRowsPerPageChange={handleChangeRowsPerPage}
            from={from}
            to={to}
            totalCount={totalCount}
        />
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
            {/* Поиск */}
            <View style={styles.searchContainer}>
                <SearchBar
                    value={searchText}
                    onChangeText={handleSearch}
                    onClear={clearSearch}
                    placeholder="Поиск по ID, логину или имени..."
                />
            </View>

            <FlatList
                data={paginatedUsers}
                keyExtractor={(item) => item.id.toString()}
                renderItem={renderUserItem}
                contentContainerStyle={styles.listContent}
                refreshControl={
                    <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
                }
                ListHeaderComponent={renderHeader}
                ListFooterComponent={renderFooter}
                ListEmptyComponent={
                    <View style={styles.emptyContainer}>
                        <Icon name="people-outline" size={80} color="#ccc" />
                        <Text style={styles.emptyText}>
                            {searchText ? 'Пользователи не найдены' : 'Нет пользователей'}
                        </Text>
                        {searchText && (
                            <TouchableOpacity onPress={clearSearch}>
                                <Text style={styles.clearSearchText}>Очистить поиск</Text>
                            </TouchableOpacity>
                        )}
                    </View>
                }
                stickyHeaderIndices={[0]}
            />

            {/* Модальное окно добавления пользователя */}
            <AddUserModal
                visible={addModalVisible}
                onClose={() => setAddModalVisible(false)}
                onSave={handleAddUser}
            />

            {/* Диалог подтверждения удаления */}
            <ConfirmDialog
                visible={deleteDialogVisible}
                title="Подтверждение удаления"
                message={`Вы действительно хотите удалить пользователя ${userToDelete?.login}? Это действие нельзя отменить.`}
                confirmText="Удалить"
                cancelText="Отмена"
                onConfirm={handleDeleteConfirm}
                onCancel={handleDeleteCancel}
                severity="error"
            />
        </View>
    );
};

const UsersScreen: React.FC<UsersScreenProps> = ({ navigation }) => {
    return (
        <AuthGuard navigation={navigation} redirectTo="Auth">
            <UsersContent navigation={navigation} />
        </AuthGuard>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    searchContainer: {
        padding: 16,
        backgroundColor: '#fff',
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    listContent: {
        paddingBottom: 16,
    },
    headerContainer: {
        backgroundColor: '#fff',
        paddingHorizontal: 16,
        paddingTop: 8,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    statsContainer: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        marginBottom: 8,
    },
    statsText: {
        fontSize: 12,
        color: '#666',
    },
    addButton: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#4caf50',
        paddingHorizontal: 12,
        paddingVertical: 6,
        borderRadius: 16,
        gap: 4,
    },
    addButtonText: {
        color: '#fff',
        fontSize: 12,
        fontWeight: '500',
    },
    sortHeader: {
        flexDirection: 'row',
        alignItems: 'center',
        paddingVertical: 8,
    },
    sortId: {
        width: 60,
    },
    sortName: {
        width: 100,
    },
    sortLogin: {
        width: 100,
    },
    sortAction: {
        flex: 1,
    },
    userCard: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#fff',
        padding: 12,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    cardEven: {
        backgroundColor: '#fff',
    },
    cardOdd: {
        backgroundColor: '#fafafa',
    },
    userInfoContainer: {
        flex: 1,
        flexDirection: 'row',
        alignItems: 'center',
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
    actionButtons: {
        flexDirection: 'row',
        alignItems: 'center',
        gap: 8,
        marginLeft: 8,
    },
    actionButton: {
        padding: 8,
    },
    emptyContainer: {
        alignItems: 'center',
        justifyContent: 'center',
        paddingVertical: 40,
    },
    emptyText: {
        fontSize: 16,
        color: '#999',
        marginTop: 16,
        marginBottom: 8,
    },
    clearSearchText: {
        fontSize: 14,
        color: '#3f51b5',
        textDecorationLine: 'underline',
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

## 6. Обновление экрана редактирования профиля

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
    KeyboardAvoidingView,
    Platform,
    ActivityIndicator
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { usersService } from '../services/users.service';
import { messageService } from '../services/message.service';
import { useAuth } from '../contexts/AuthContext';
import { AuthGuard } from '../components/guards/AuthGuard';
import { LoadingSpinner } from '../components/LoadingSpinner';
import { FormInput } from '../components/FormInput';
import { PreventUnsavedChanges } from '../components/guards/PreventUnsavedChanges';
import User from '../models/user.entity';

interface EditProfileScreenProps {
    navigation: any;
    route: any;
}

const EditProfileContent: React.FC<EditProfileScreenProps> = ({ navigation, route }) => {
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
    const [isDirty, setIsDirty] = useState(false);
    const { currentUser, token } = useAuth();

    useEffect(() => {
        // Проверяем, что пользователь редактирует свой профиль
        if (currentUser && userId !== currentUser.id) {
            messageService.error('Вы можете редактировать только свой профиль');
            navigation.goBack();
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

    const handleChange = (field: keyof typeof formData) => (text: string) => {
        setFormData(prev => ({ ...prev, [field]: text }));
        setIsDirty(true);
    };

    const validateForm = (): boolean => {
        if (!formData.login.trim()) {
            messageService.warning('Логин не может быть пустым');
            return false;
        }
        if (formData.password && formData.password.length < 3) {
            messageService.warning('Пароль должен содержать минимум 3 символа');
            return false;
        }
        return true;
    };

    const handleSave = async () => {
        if (!validateForm()) return;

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
            messageService.message('Профиль успешно обновлен');
            setIsDirty(false);
            navigation.goBack();
        } catch (err: any) {
            const errors = err.response?.data?.errors;
            if (errors) {
                const messages = Object.values(errors).flat().join('\n');
                setError(messages);
                messageService.error(messages);
            } else {
                const errorMsg = err.response?.data?.message || 'Ошибка при обновлении профиля';
                setError(errorMsg);
                messageService.error(errorMsg);
            }
        } finally {
            setSaving(false);
        }
    };

    if (loading) {
        return <LoadingSpinner fullScreen text="Загрузка профиля..." />;
    }

    if (error && !user) {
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
        <PreventUnsavedChanges
            when={isDirty && !saving}
            message="У вас есть несохраненные изменения. Вы действительно хотите покинуть страницу?"
            title="Несохраненные изменения"
        >
            <KeyboardAvoidingView
                style={styles.container}
                behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
            >
                <ScrollView contentContainerStyle={styles.scrollContent}>
                    <View style={styles.content}>
                        {/* Заголовок */}
                        <View style={styles.header}>
                            <TouchableOpacity onPress={() => navigation.goBack()} style={styles.closeButton}>
                                <Icon name="arrow-back" size={24} color="#666" />
                            </TouchableOpacity>
                            <Text style={styles.title}>Редактирование профиля</Text>
                            <TouchableOpacity onPress={handleSave} disabled={saving}>
                                {saving ? (
                                    <ActivityIndicator size="small" color="#3f51b5" />
                                ) : (
                                    <Text style={[styles.saveButton, !isDirty && styles.saveButtonDisabled]}>
                                        Сохранить
                                    </Text>
                                )}
                            </TouchableOpacity>
                        </View>

                        {/* Аватар */}
                        <View style={styles.avatarSection}>
                            <View style={styles.avatar}>
                                <Text style={styles.avatarText}>
                                    {formData.name?.charAt(0).toUpperCase() || formData.login.charAt(0).toUpperCase()}
                                </Text>
                            </View>
                        </View>

                        {/* Форма */}
                        <View style={styles.form}>
                            <FormInput
                                label="Имя"
                                value={formData.name}
                                onChangeText={handleChange('name')}
                                icon="badge"
                                autoCapitalize="words"
                            />

                            <FormInput
                                label="Логин"
                                value={formData.login}
                                onChangeText={handleChange('login')}
                                icon="person"
                                required
                            />

                            <FormInput
                                label="Новый пароль (оставьте пустым, если не хотите менять)"
                                value={formData.password}
                                onChangeText={handleChange('password')}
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

                            {isDirty && (
                                <View style={styles.dirtyIndicator}>
                                    <Icon name="info" size={16} color="#2196f3" />
                                    <Text style={styles.dirtyText}>
                                        ✏️ У вас есть несохраненные изменения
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
        </PreventUnsavedChanges>
    );
};

const EditProfileScreen: React.FC<EditProfileScreenProps> = (props) => {
    return (
        <AuthGuard navigation={props.navigation} redirectTo="Auth">
            <EditProfileContent {...props} />
        </AuthGuard>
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
    dirtyIndicator: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#e3f2fd',
        padding: 12,
        borderRadius: 8,
        marginTop: 8,
        gap: 8,
    },
    dirtyText: {
        fontSize: 12,
        color: '#2196f3',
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

export default EditProfileScreen;
```

## 7. Обновление навигации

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
import UsersAdvancedScreen from './screens/UsersAdvancedScreen';
import ProfileScreen from './screens/ProfileScreen';
import EditProfileScreen from './screens/EditProfileScreen';
import AuthScreen from './screens/AuthScreen';
import SignScreen from './screens/SignScreen';
import LoadingDemoScreen from './screens/LoadingDemoScreen';
import Header from './components/Header';

export type RootStackParamList = {
    Home: undefined;
    Users: undefined;
    UsersAdvanced: undefined;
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
                                           route.name === 'UsersAdvanced' ? 'Расширенный список' :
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
                        <Stack.Screen name="UsersAdvanced" component={UsersAdvancedScreen} />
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

## 8. Обновление HomeScreen с ссылками на CRUD

**src/screens/HomeScreen.tsx:**
```tsx
// Добавить в featuresContainer:
<TouchableOpacity
    style={styles.featureItem}
    onPress={() => navigation.navigate('Users')}
>
    <Icon name="people" size={24} color="#3f51b5" />
    <View style={styles.featureTextContainer}>
        <Text style={styles.featureTitle}>Управление пользователями</Text>
        <Text style={styles.featureDescription}>
            Создание, просмотр, редактирование и удаление
        </Text>
    </View>
    <Icon name="chevron-right" size={24} color="#999" />
</TouchableOpacity>
```

## Тестирование функциональности

1. **Создание пользователя**:
   - Нажмите кнопку "Создать" в шапке списка
   - Заполните форму в модальном окне
   - Нажмите "Создать" - появится уведомление об успехе

2. **Удаление пользователя**:
   - Нажмите иконку корзины у любого пользователя (кроме себя)
   - Появится диалог подтверждения
   - Подтвердите удаление - появится уведомление

3. **Редактирование пользователя**:
   - Нажмите иконку карандаша у своего профиля
   - Перейдите на страницу редактирования
   - Измените данные и нажмите "Сохранить"
   - Появится уведомление об успехе

4. **Защита от несохраненных изменений**:
   - На странице редактирования измените данные
   - Попробуйте уйти со страницы - появится предупреждение

5. **Защита операций**:
   - Нельзя удалить самого себя
   - Нельзя редактировать чужой профиль

## Сравнение Angular vs React Native подходов для CRUD

| Angular | React Native |
|---------|--------------|
| `MatDialog` | `Modal` компонент |
| `MatSnackBar` | `Alert.alert()` через `messageService` |
| `(click)="delete(element)"` | `onPress` обработчик |
| `confirm()` | Кастомный `ConfirmDialog` |
| Отдельные компоненты | Модальные окна в том же экране |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint9
git checkout -b sprint9

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint9: CRUD операции"

# Переключение на master
git checkout master

# Ребейз sprint9 в master
git rebase sprint9
```

Эта реализация полностью воспроизводит функциональность Angular на React Native с:
- Модальным окном для создания пользователя
- Диалогом подтверждения перед удалением
- Страницей редактирования пользователя
- Уведомлениями об успешных операциях
- Защитой от удаления самого себя
- Защитой от потери несохраненных изменений
- Интеграцией всех CRUD операций