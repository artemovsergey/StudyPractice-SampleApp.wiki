В этом спринте мы реализуем серверную пагинацию для эффективной работы с большими объемами данных.

## 1. Установка дополнительных зависимостей

```bash
npm install react-native-vector-icons
npm install @react-native-async-storage/async-storage
npm install react-native-safe-area-context
npm install react-native-screens
npm install @react-navigation/native @react-navigation/native-stack
npm install react-native-gesture-handler
npm install react-native-modal
npm install react-native-paper

# Для iOS
cd ios && pod install && cd ..
```

## 2. Обновление сервиса Users с поддержкой серверной пагинации

**src/services/users.service.ts:**
```typescript
import User from '../models/user.entity';
import api from './api.config';

// Интерфейс для ответа с пагинацией
export interface PaginatedResult<T> {
    data: T[];
    count: number;
    pageNumber: number;
    pageSize: number;
    totalPages: number;
}

class UsersService {
    // Получение всех пользователей (для небольших объемов)
    async getAll(): Promise<User[]> {
        try {
            const response = await api.get<User[]>('/Users');
            return response.data;
        } catch (error) {
            console.error('Error fetching users:', error);
            throw error;
        }
    }

    // Получение пользователей с серверной пагинацией
    async getAllWithPagination(pageSize: number, pageNumber: number): Promise<PaginatedResult<User>> {
        try {
            const params = new URLSearchParams();
            params.append('PageSize', pageSize.toString());
            params.append('PageNumber', pageNumber.toString());

            console.log(`Запрос пользователей: pageSize=${pageSize}, pageNumber=${pageNumber}`);
            const response = await api.get<PaginatedResult<User>>(`/Users/option?${params.toString()}`);
            console.log('Получен ответ:', response.data);
            return response.data;
        } catch (error) {
            console.error('Error fetching paginated users:', error);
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

    async create(user: Partial<User>): Promise<User> {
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

## 3. Создание хука для серверной пагинации

**src/hooks/useServerPagination.ts:**
```typescript
import { useState, useCallback, useEffect } from 'react';
import { usersService, PaginatedResult } from '../services/users.service';
import User from '../models/user.entity';

interface UseServerPaginationProps {
    initialPageSize?: number;
    initialPageNumber?: number;
    autoLoad?: boolean;
}

interface UseServerPaginationReturn {
    // Данные
    data: User[];
    totalItems: number;
    totalPages: number;
    loading: boolean;
    error: string | null;
    
    // Параметры пагинации
    pageNumber: number;
    pageSize: number;
    
    // Методы навигации
    loadPage: () => Promise<PaginatedResult<User> | undefined>;
    goToPage: (page: number) => void;
    nextPage: () => void;
    prevPage: () => void;
    changePageSize: (newSize: number) => void;
    refresh: () => Promise<PaginatedResult<User> | undefined>;
    reset: () => void;
    
    // Вспомогательные значения
    hasNextPage: boolean;
    hasPrevPage: boolean;
    isFirstPage: boolean;
    isLastPage: boolean;
    from: number;
    to: number;
}

export const useServerPagination = ({
    initialPageSize = 5,
    initialPageNumber = 1,
    autoLoad = true
}: UseServerPaginationProps = {}): UseServerPaginationReturn => {
    const [pageNumber, setPageNumber] = useState(initialPageNumber);
    const [pageSize, setPageSize] = useState(initialPageSize);
    const [totalItems, setTotalItems] = useState(0);
    const [totalPages, setTotalPages] = useState(0);
    const [data, setData] = useState<User[]>([]);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState<string | null>(null);

    const loadPage = useCallback(async () => {
        try {
            setLoading(true);
            setError(null);
            
            const result = await usersService.getAllWithPagination(pageSize, pageNumber);
            
            setData(result.data);
            setTotalItems(result.count);
            setTotalPages(result.totalPages);
            
            return result;
        } catch (err: any) {
            const errorMessage = err.response?.data?.message || 'Ошибка загрузки данных';
            setError(errorMessage);
            throw err;
        } finally {
            setLoading(false);
        }
    }, [pageNumber, pageSize]);

    // Автоматическая загрузка при изменении параметров
    useEffect(() => {
        if (autoLoad) {
            loadPage();
        }
    }, [pageNumber, pageSize, autoLoad]);

    const goToPage = useCallback((page: number) => {
        if (page >= 1 && page <= totalPages) {
            setPageNumber(page);
        }
    }, [totalPages]);

    const nextPage = useCallback(() => {
        if (pageNumber < totalPages) {
            setPageNumber(prev => prev + 1);
        }
    }, [pageNumber, totalPages]);

    const prevPage = useCallback(() => {
        if (pageNumber > 1) {
            setPageNumber(prev => prev - 1);
        }
    }, [pageNumber]);

    const changePageSize = useCallback((newSize: number) => {
        setPageSize(newSize);
        setPageNumber(1); // Сбрасываем на первую страницу
    }, []);

    const refresh = useCallback(() => {
        return loadPage();
    }, [loadPage]);

    const reset = useCallback(() => {
        setPageNumber(initialPageNumber);
        setPageSize(initialPageSize);
        setData([]);
        setError(null);
    }, [initialPageNumber, initialPageSize]);

    return {
        // Данные
        data,
        totalItems,
        totalPages,
        loading,
        error,
        
        // Параметры пагинации
        pageNumber,
        pageSize,
        
        // Методы навигации
        loadPage,
        goToPage,
        nextPage,
        prevPage,
        changePageSize,
        refresh,
        reset,
        
        // Вспомогательные значения
        hasNextPage: pageNumber < totalPages,
        hasPrevPage: pageNumber > 1,
        isFirstPage: pageNumber === 1,
        isLastPage: pageNumber === totalPages,
        from: (pageNumber - 1) * pageSize + 1,
        to: Math.min(pageNumber * pageSize, totalItems)
    };
};
```

## 4. Создание компонента ServerPagination

**src/components/ServerPagination.tsx:**
```tsx
import React from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    Modal,
    FlatList,
    ActivityIndicator
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface ServerPaginationProps {
    pageNumber: number;
    totalPages: number;
    pageSize: number;
    pageSizeOptions: number[];
    loading: boolean;
    onPageChange: (page: number) => void;
    onPageSizeChange: (pageSize: number) => void;
    from: number;
    to: number;
    totalItems: number;
    hasNextPage: boolean;
    hasPrevPage: boolean;
}

export const ServerPagination: React.FC<ServerPaginationProps> = ({
    pageNumber,
    totalPages,
    pageSize,
    pageSizeOptions,
    loading,
    onPageChange,
    onPageSizeChange,
    from,
    to,
    totalItems,
    hasNextPage,
    hasPrevPage
}) => {
    const [showPageSizeSelector, setShowPageSizeSelector] = React.useState(false);

    return (
        <View style={styles.container}>
            <View style={styles.infoContainer}>
                <Text style={styles.infoText}>
                    {from}-{to} из {totalItems}
                </Text>
                {loading && <ActivityIndicator size="small" color="#3f51b5" />}
            </View>

            <View style={styles.controlsContainer}>
                <TouchableOpacity
                    style={[styles.pageButton, !hasPrevPage && styles.pageButtonDisabled]}
                    onPress={() => onPageChange(1)}
                    disabled={!hasPrevPage || loading}
                >
                    <Icon name="first-page" size={20} color={!hasPrevPage || loading ? '#ccc' : '#666'} />
                </TouchableOpacity>

                <TouchableOpacity
                    style={[styles.pageButton, !hasPrevPage && styles.pageButtonDisabled]}
                    onPress={() => onPageChange(pageNumber - 1)}
                    disabled={!hasPrevPage || loading}
                >
                    <Icon name="chevron-left" size={20} color={!hasPrevPage || loading ? '#ccc' : '#666'} />
                </TouchableOpacity>

                <TouchableOpacity
                    style={styles.pageInfoButton}
                    onPress={() => setShowPageSizeSelector(true)}
                    disabled={loading}
                >
                    <Text style={styles.pageInfoText}>
                        {pageNumber} / {totalPages}
                    </Text>
                    <Icon name="arrow-drop-down" size={20} color="#666" />
                </TouchableOpacity>

                <TouchableOpacity
                    style={[styles.pageButton, !hasNextPage && styles.pageButtonDisabled]}
                    onPress={() => onPageChange(pageNumber + 1)}
                    disabled={!hasNextPage || loading}
                >
                    <Icon name="chevron-right" size={20} color={!hasNextPage || loading ? '#ccc' : '#666'} />
                </TouchableOpacity>

                <TouchableOpacity
                    style={[styles.pageButton, !hasNextPage && styles.pageButtonDisabled]}
                    onPress={() => onPageChange(totalPages)}
                    disabled={!hasNextPage || loading}
                >
                    <Icon name="last-page" size={20} color={!hasNextPage || loading ? '#ccc' : '#666'} />
                </TouchableOpacity>
            </View>

            {/* Модальное окно выбора количества строк на странице */}
            <Modal
                visible={showPageSizeSelector}
                transparent
                animationType="fade"
                onRequestClose={() => setShowPageSizeSelector(false)}
            >
                <TouchableOpacity
                    style={styles.modalOverlay}
                    activeOpacity={1}
                    onPress={() => setShowPageSizeSelector(false)}
                >
                    <View style={styles.modalContent}>
                        <Text style={styles.modalTitle}>Строк на странице</Text>
                        <FlatList
                            data={pageSizeOptions}
                            keyExtractor={(item) => item.toString()}
                            renderItem={({ item }) => (
                                <TouchableOpacity
                                    style={[
                                        styles.optionItem,
                                        pageSize === item && styles.optionItemSelected
                                    ]}
                                    onPress={() => {
                                        onPageSizeChange(item);
                                        setShowPageSizeSelector(false);
                                    }}
                                >
                                    <Text style={[
                                        styles.optionText,
                                        pageSize === item && styles.optionTextSelected
                                    ]}>
                                        {item}
                                    </Text>
                                    {pageSize === item && (
                                        <Icon name="check" size={20} color="#3f51b5" />
                                    )}
                                </TouchableOpacity>
                            )}
                        />
                    </View>
                </TouchableOpacity>
            </Modal>
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        paddingVertical: 12,
        paddingHorizontal: 8,
        backgroundColor: '#fff',
        borderTopWidth: 1,
        borderTopColor: '#f0f0f0',
    },
    infoContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        gap: 8,
        flex: 1,
    },
    infoText: {
        fontSize: 12,
        color: '#666',
    },
    controlsContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        gap: 4,
    },
    pageButton: {
        padding: 8,
        borderRadius: 4,
    },
    pageButtonDisabled: {
        opacity: 0.5,
    },
    pageInfoButton: {
        flexDirection: 'row',
        alignItems: 'center',
        paddingHorizontal: 8,
        paddingVertical: 4,
        borderWidth: 1,
        borderColor: '#ddd',
        borderRadius: 4,
        marginHorizontal: 8,
        gap: 4,
    },
    pageInfoText: {
        fontSize: 14,
        color: '#333',
        fontWeight: '500',
    },
    modalOverlay: {
        flex: 1,
        backgroundColor: 'rgba(0, 0, 0, 0.5)',
        justifyContent: 'center',
        alignItems: 'center',
    },
    modalContent: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
        width: '80%',
        maxWidth: 300,
        elevation: 5,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.25,
        shadowRadius: 4,
    },
    modalTitle: {
        fontSize: 16,
        fontWeight: '600',
        color: '#333',
        marginBottom: 16,
        textAlign: 'center',
    },
    optionItem: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        paddingVertical: 12,
        paddingHorizontal: 16,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    optionItemSelected: {
        backgroundColor: '#f0f0f0',
    },
    optionText: {
        fontSize: 14,
        color: '#333',
    },
    optionTextSelected: {
        color: '#3f51b5',
        fontWeight: '500',
    },
});
```

## 5. Создание экрана с серверной пагинацией

**src/screens/UsersServerPaginationScreen.tsx:**
```tsx
import React, { useState, useEffect } from 'react';
import {
    View,
    Text,
    StyleSheet,
    FlatList,
    RefreshControl,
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
import { AddUserModal } from '../components/AddUserModal';
import { ConfirmDialog } from '../components/ConfirmDialog';
import { ServerPagination } from '../components/ServerPagination';
import { useServerPagination } from '../hooks/useServerPagination';
import User from '../models/user.entity';

interface UsersServerPaginationScreenProps {
    navigation: any;
}

const UsersServerPaginationContent: React.FC<UsersServerPaginationScreenProps> = ({ navigation }) => {
    const [addModalVisible, setAddModalVisible] = useState(false);
    const [deleteDialogVisible, setDeleteDialogVisible] = useState(false);
    const [userToDelete, setUserToDelete] = useState<User | null>(null);
    const [searchText, setSearchText] = useState('');
    const [filteredData, setFilteredData] = useState<User[]>([]);
    const { currentUser } = useAuth();

    // Используем хук серверной пагинации
    const {
        data,
        totalItems,
        totalPages,
        loading,
        error,
        pageNumber,
        pageSize,
        loadPage,
        goToPage,
        changePageSize,
        refresh,
        from,
        to,
        hasNextPage,
        hasPrevPage
    } = useServerPagination({
        initialPageSize: 5,
        initialPageNumber: 1,
        autoLoad: true
    });

    // Локальный поиск по загруженной странице
    useEffect(() => {
        if (!searchText.trim()) {
            setFilteredData(data);
        } else {
            const searchLower = searchText.toLowerCase();
            const filtered = data.filter(user => 
                user.login.toLowerCase().includes(searchLower) ||
                (user.name && user.name.toLowerCase().includes(searchLower)) ||
                user.id.toString().includes(searchLower)
            );
            setFilteredData(filtered);
        }
    }, [data, searchText]);

    // CRUD операции с перезагрузкой текущей страницы
    const handleAddUser = async (newUser: Partial<User>) => {
        try {
            setAddModalVisible(false);
            await usersService.create(newUser as User);
            messageService.message('Пользователь успешно создан');
            await refresh();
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
            await refresh();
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

    const clearSearch = () => {
        setSearchText('');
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
                <View style={styles.statsLeft}>
                    <Text style={styles.statsText}>
                        Страница {pageNumber} из {totalPages}
                    </Text>
                    <Text style={styles.statsText}>
                        Всего: {totalItems}
                    </Text>
                </View>
                <TouchableOpacity
                    style={styles.addButton}
                    onPress={() => setAddModalVisible(true)}
                    disabled={loading}
                >
                    <Icon name="add" size={20} color="#fff" />
                    <Text style={styles.addButtonText}>Создать</Text>
                </TouchableOpacity>
            </View>

            <View style={styles.searchContainer}>
                <SearchBar
                    value={searchText}
                    onChangeText={setSearchText}
                    onClear={clearSearch}
                    placeholder="Поиск по текущей странице..."
                />
            </View>

            {searchText ? (
                <View style={styles.searchInfo}>
                    <Text style={styles.searchInfoText}>
                        Найдено на странице: {filteredData.length} из {data.length}
                    </Text>
                    <TouchableOpacity onPress={clearSearch}>
                        <Text style={styles.clearSearchText}>Сбросить</Text>
                    </TouchableOpacity>
                </View>
            ) : null}
        </View>
    );

    const renderFooter = () => (
        <ServerPagination
            pageNumber={pageNumber}
            totalPages={totalPages}
            pageSize={pageSize}
            pageSizeOptions={[5, 10, 25, 50]}
            loading={loading}
            onPageChange={goToPage}
            onPageSizeChange={changePageSize}
            from={from}
            to={to}
            totalItems={totalItems}
            hasNextPage={hasNextPage}
            hasPrevPage={hasPrevPage}
        />
    );

    if (loading && data.length === 0) {
        return <LoadingSpinner fullScreen text="Загрузка пользователей..." />;
    }

    if (error && data.length === 0) {
        return (
            <View style={styles.errorContainer}>
                <Icon name="error-outline" size={60} color="#f44336" />
                <Text style={styles.errorText}>{error}</Text>
                <TouchableOpacity style={styles.retryButton} onPress={refresh}>
                    <Text style={styles.retryText}>Повторить</Text>
                </TouchableOpacity>
            </View>
        );
    }

    return (
        <View style={styles.container}>
            <FlatList
                data={filteredData}
                keyExtractor={(item) => item.id.toString()}
                renderItem={renderUserItem}
                contentContainerStyle={styles.listContent}
                refreshControl={
                    <RefreshControl refreshing={loading} onRefresh={refresh} />
                }
                ListHeaderComponent={renderHeader}
                ListFooterComponent={renderFooter}
                ListEmptyComponent={
                    <View style={styles.emptyContainer}>
                        <Icon name="people-outline" size={80} color="#ccc" />
                        <Text style={styles.emptyText}>
                            {searchText ? 'Пользователи не найдены на этой странице' : 'Нет пользователей'}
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

const UsersServerPaginationScreen: React.FC<UsersServerPaginationScreenProps> = ({ navigation }) => {
    return (
        <AuthGuard navigation={navigation} redirectTo="Auth">
            <UsersServerPaginationContent navigation={navigation} />
        </AuthGuard>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    listContent: {
        paddingBottom: 16,
    },
    headerContainer: {
        backgroundColor: '#fff',
        paddingHorizontal: 16,
        paddingTop: 16,
        paddingBottom: 8,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    statsContainer: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        marginBottom: 16,
    },
    statsLeft: {
        flex: 1,
    },
    statsText: {
        fontSize: 12,
        color: '#666',
        marginBottom: 2,
    },
    addButton: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#4caf50',
        paddingHorizontal: 12,
        paddingVertical: 8,
        borderRadius: 20,
        gap: 4,
    },
    addButtonText: {
        color: '#fff',
        fontSize: 12,
        fontWeight: '500',
    },
    searchContainer: {
        marginBottom: 8,
    },
    searchInfo: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        marginTop: 4,
        marginBottom: 8,
    },
    searchInfoText: {
        fontSize: 11,
        color: '#666',
        fontStyle: 'italic',
    },
    clearSearchText: {
        fontSize: 11,
        color: '#3f51b5',
        fontWeight: '500',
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
        paddingHorizontal: 16,
    },
    emptyText: {
        fontSize: 16,
        color: '#999',
        marginTop: 16,
        marginBottom: 8,
        textAlign: 'center',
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

export default UsersServerPaginationScreen;
```

## 6. Создание информационных карточек для статистики

**src/components/StatsCard.tsx:**
```tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface StatsCardProps {
    title: string;
    value: number;
    icon: string;
    color?: string;
}

export const StatsCard: React.FC<StatsCardProps> = ({
    title,
    value,
    icon,
    color = '#3f51b5'
}) => {
    return (
        <View style={[styles.card, { borderColor: color }]}>
            <Icon name={icon} size={24} color={color} />
            <Text style={styles.value}>{value}</Text>
            <Text style={styles.title}>{title}</Text>
        </View>
    );
};

const styles = StyleSheet.create({
    card: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 16,
        alignItems: 'center',
        borderWidth: 2,
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
        minWidth: 100,
    },
    value: {
        fontSize: 24,
        fontWeight: 'bold',
        color: '#333',
        marginTop: 8,
        marginBottom: 4,
    },
    title: {
        fontSize: 12,
        color: '#666',
        textAlign: 'center',
    },
});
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
import UsersServerPaginationScreen from './screens/UsersServerPaginationScreen';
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
    UsersServerPagination: undefined;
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
                                           route.name === 'UsersAdvanced' ? 'Расширенный' :
                                           route.name === 'UsersServerPagination' ? 'Серверная пагинация' :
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
                        <Stack.Screen name="UsersServerPagination" component={UsersServerPaginationScreen} />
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

## 8. Обновление HomeScreen с ссылкой на серверную пагинацию

**src/screens/HomeScreen.tsx:**
```tsx
// Добавить в featuresContainer:
<TouchableOpacity
    style={styles.featureItem}
    onPress={() => navigation.navigate('UsersServerPagination')}
>
    <Icon name="storage" size={24} color="#3f51b5" />
    <View style={styles.featureTextContainer}>
        <Text style={styles.featureTitle}>Серверная пагинация</Text>
        <Text style={styles.featureDescription}>
            Эффективная загрузка больших объемов данных
        </Text>
    </View>
    <Icon name="chevron-right" size={24} color="#999" />
</TouchableOpacity>
```

## Тестирование функциональности

1. **Серверная пагинация**:
   - При загрузке экрана отправляется запрос с параметрами `PageSize=5&PageNumber=1`
   - При изменении страницы отправляется новый запрос
   - Отображается общее количество элементов

2. **Навигация по страницам**:
   - Используйте кнопки первой/предыдущей/следующей/последней страницы
   - Кнопки блокируются когда нет доступных страниц

3. **Изменение размера страницы**:
   - Нажмите на текущий размер страницы
   - Выберите новое значение из списка
   - Страница сбросится на первую

4. **CRUD с серверной пагинацией**:
   - При создании пользователя данные перезагружаются
   - При удалении пользователя данные перезагружаются
   - Текущая страница обновляется с новыми данными

5. **Локальный поиск**:
   - Поиск работает только по загруженной странице
   - Отображается количество найденных записей
   - Можно сбросить поиск

## Сравнение Angular vs React Native подходов для серверной пагинации

| Angular | React Native |
|---------|--------------|
| `HttpParams` | `URLSearchParams` |
| `signal<number>(5)` | `useState` + кастомный хук |
| `(page)="onPageChange($event)"` | `onPageChange` callback |
| `[pageIndex]="pageNumber() - 1"` | `pageNumber` напрямую |
| Отдельный метод в сервисе | `getAllWithPagination` метод |
| `loadData()` после CRUD | `refresh()` из хука |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint10
git checkout -b sprint10

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint10: Серверная пагинация"

# Переключение на master
git checkout master

# Ребейз sprint10 в master
git rebase sprint10
```

Эта реализация полностью воспроизводит функциональность Angular на React Native с:
- Серверной пагинацией через API параметры
- Корректной синхронизацией номеров страниц
- Перезагрузкой данных после CRUD операций
- Локальным поиском по загруженной странице
- Информацией о текущей странице и общем количестве
- Адаптивным интерфейсом для мобильных устройств