В этом спринте мы добавим сортировку, пагинацию и поиск в список пользователей.

## 1. Установка дополнительных зависимостей

```bash
npm install react-native-vector-icons
npm install @react-native-async-storage/async-storage
npm install react-native-safe-area-context
npm install react-native-screens
npm install @react-navigation/native @react-navigation/native-stack

# Для iOS
cd ios && pod install && cd ..
```

## 2. Создание хуков для сортировки, пагинации и поиска

**src/hooks/useSort.ts:**
```typescript
import { useState, useMemo } from 'react';

export type Order = 'asc' | 'desc';

export interface SortConfig<T> {
    key: keyof T | null;
    direction: Order;
}

export const useSort = <T extends object>(initialData: T[], initialConfig?: SortConfig<T>) => {
    const [sortConfig, setSortConfig] = useState<SortConfig<T>>(
        initialConfig || { key: null, direction: 'asc' }
    );

    const sortedData = useMemo(() => {
        if (!sortConfig.key) return initialData;

        return [...initialData].sort((a, b) => {
            const aValue = a[sortConfig.key!]?.toString() || '';
            const bValue = b[sortConfig.key!]?.toString() || '';

            if (sortConfig.direction === 'asc') {
                return aValue.localeCompare(bValue);
            } else {
                return bValue.localeCompare(aValue);
            }
        });
    }, [initialData, sortConfig]);

    const requestSort = (key: keyof T) => {
        let direction: Order = 'asc';
        
        if (sortConfig.key === key && sortConfig.direction === 'asc') {
            direction = 'desc';
        }
        
        setSortConfig({ key, direction });
        console.log(`Sorted ${direction}ending by ${String(key)}`);
    };

    return { 
        sortedData, 
        sortConfig, 
        requestSort 
    };
};
```

**src/hooks/usePagination.ts:**
```typescript
import { useState, useMemo, useCallback } from 'react';

export interface PaginationConfig {
    initialPage?: number;
    initialRowsPerPage?: number;
    rowsPerPageOptions?: number[];
}

export const usePagination = <T>(
    data: T[],
    config?: PaginationConfig
) => {
    const [page, setPage] = useState(config?.initialPage || 0);
    const [rowsPerPage, setRowsPerPage] = useState(config?.initialRowsPerPage || 5);
    const [rowsPerPageOptions] = useState(config?.rowsPerPageOptions || [5, 10, 25, 50]);

    const paginatedData = useMemo(() => {
        const start = page * rowsPerPage;
        const end = start + rowsPerPage;
        return data.slice(start, end);
    }, [data, page, rowsPerPage]);

    const handleChangePage = useCallback((newPage: number) => {
        setPage(newPage);
    }, []);

    const handleChangeRowsPerPage = useCallback((newRowsPerPage: number) => {
        setRowsPerPage(newRowsPerPage);
        setPage(0);
    }, []);

    const nextPage = useCallback(() => {
        if (page < Math.ceil(data.length / rowsPerPage) - 1) {
            setPage(prev => prev + 1);
        }
    }, [page, data.length, rowsPerPage]);

    const prevPage = useCallback(() => {
        if (page > 0) {
            setPage(prev => prev - 1);
        }
    }, [page]);

    const resetPagination = useCallback(() => {
        setPage(0);
    }, []);

    return {
        paginatedData,
        page,
        rowsPerPage,
        rowsPerPageOptions,
        handleChangePage,
        handleChangeRowsPerPage,
        nextPage,
        prevPage,
        resetPagination,
        totalCount: data.length,
        totalPages: Math.ceil(data.length / rowsPerPage),
        hasNextPage: page < Math.ceil(data.length / rowsPerPage) - 1,
        hasPrevPage: page > 0,
        from: page * rowsPerPage + 1,
        to: Math.min((page + 1) * rowsPerPage, data.length)
    };
};
```

**src/hooks/useSearch.ts:**
```typescript
import { useState, useMemo, useCallback } from 'react';

export interface SearchConfig<T> {
    searchableFields: (keyof T)[];
    initialSearch?: string;
}

export const useSearch = <T extends object>(
    data: T[],
    config: SearchConfig<T>
) => {
    const [searchText, setSearchText] = useState(config.initialSearch || '');

    const filteredData = useMemo(() => {
        if (!searchText.trim()) return data;

        const searchLower = searchText.toLowerCase();
        return data.filter(item => {
            return config.searchableFields.some(field => {
                const value = item[field]?.toString().toLowerCase() || '';
                return value.includes(searchLower);
            });
        });
    }, [data, searchText, config.searchableFields]);

    const handleSearch = useCallback((text: string) => {
        setSearchText(text);
    }, []);

    const clearSearch = useCallback(() => {
        setSearchText('');
    }, []);

    return {
        searchText,
        filteredData,
        handleSearch,
        clearSearch,
        setSearchText
    };
};
```

## 3. Создание компонента SearchBar

**src/components/SearchBar.tsx:**
```tsx
import React, { useState, useRef } from 'react';
import {
    View,
    TextInput,
    StyleSheet,
    TouchableOpacity,
    Animated,
    Platform
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface SearchBarProps {
    value: string;
    onChangeText: (text: string) => void;
    onClear?: () => void;
    placeholder?: string;
}

export const SearchBar: React.FC<SearchBarProps> = ({
    value,
    onChangeText,
    onClear,
    placeholder = 'Поиск...'
}) => {
    const [isFocused, setIsFocused] = useState(false);
    const inputRef = useRef<TextInput>(null);
    const scaleAnim = useRef(new Animated.Value(1)).current;

    const handleFocus = () => {
        setIsFocused(true);
        Animated.spring(scaleAnim, {
            toValue: 1.02,
            useNativeDriver: true,
            friction: 8,
        }).start();
    };

    const handleBlur = () => {
        setIsFocused(false);
        Animated.spring(scaleAnim, {
            toValue: 1,
            useNativeDriver: true,
            friction: 8,
        }).start();
    };

    const handleClear = () => {
        onChangeText('');
        onClear?.();
        inputRef.current?.focus();
    };

    return (
        <Animated.View style={[
            styles.container,
            isFocused && styles.containerFocused,
            { transform: [{ scale: scaleAnim }] }
        ]}>
            <Icon name="search" size={20} color="#999" style={styles.searchIcon} />
            
            <TextInput
                ref={inputRef}
                style={styles.input}
                value={value}
                onChangeText={onChangeText}
                onFocus={handleFocus}
                onBlur={handleBlur}
                placeholder={placeholder}
                placeholderTextColor="#999"
                returnKeyType="search"
                clearButtonMode="never"
                autoCapitalize="none"
                autoCorrect={false}
            />
            
            {value.length > 0 && (
                <TouchableOpacity onPress={handleClear} style={styles.clearButton}>
                    <Icon name="close" size={20} color="#999" />
                </TouchableOpacity>
            )}
        </Animated.View>
    );
};

const styles = StyleSheet.create({
    container: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#fff',
        borderRadius: 12,
        paddingHorizontal: 12,
        height: 48,
        borderWidth: 1,
        borderColor: '#ddd',
        elevation: 2,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 1 },
        shadowOpacity: 0.1,
        shadowRadius: 2,
    },
    containerFocused: {
        borderColor: '#3f51b5',
        borderWidth: 2,
    },
    searchIcon: {
        marginRight: 8,
    },
    input: {
        flex: 1,
        fontSize: 16,
        color: '#333',
        padding: 0,
        ...Platform.select({
            ios: {
                paddingVertical: 12,
            },
            android: {
                paddingVertical: 8,
            },
        }),
    },
    clearButton: {
        padding: 4,
    },
});
```

## 4. Создание компонента SortHeader

**src/components/SortHeader.tsx:**
```tsx
import React from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    ViewStyle
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface SortHeaderProps {
    title: string;
    active: boolean;
    direction?: 'asc' | 'desc';
    onPress: () => void;
    style?: ViewStyle;
}

export const SortHeader: React.FC<SortHeaderProps> = ({
    title,
    active,
    direction = 'asc',
    onPress,
    style
}) => {
    return (
        <TouchableOpacity
            style={[styles.container, style]}
            onPress={onPress}
            activeOpacity={0.7}
        >
            <Text style={[styles.title, active && styles.titleActive]}>
                {title}
            </Text>
            {active && (
                <Icon
                    name={direction === 'asc' ? 'arrow-upward' : 'arrow-downward'}
                    size={16}
                    color="#3f51b5"
                    style={styles.icon}
                />
            )}
        </TouchableOpacity>
    );
};

const styles = StyleSheet.create({
    container: {
        flexDirection: 'row',
        alignItems: 'center',
        padding: 8,
    },
    title: {
        fontSize: 14,
        fontWeight: '500',
        color: '#666',
    },
    titleActive: {
        color: '#3f51b5',
        fontWeight: 'bold',
    },
    icon: {
        marginLeft: 4,
    },
});
```

## 5. Создание компонента Pagination

**src/components/Pagination.tsx:**
```tsx
import React from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    Modal,
    FlatList
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface PaginationProps {
    page: number;
    totalPages: number;
    rowsPerPage: number;
    rowsPerPageOptions: number[];
    onPageChange: (page: number) => void;
    onRowsPerPageChange: (rowsPerPage: number) => void;
    from: number;
    to: number;
    totalCount: number;
}

export const Pagination: React.FC<PaginationProps> = ({
    page,
    totalPages,
    rowsPerPage,
    rowsPerPageOptions,
    onPageChange,
    onRowsPerPageChange,
    from,
    to,
    totalCount
}) => {
    const [showRowsSelector, setShowRowsSelector] = React.useState(false);

    return (
        <View style={styles.container}>
            <View style={styles.infoContainer}>
                <Text style={styles.infoText}>
                    {from}-{to} из {totalCount}
                </Text>
            </View>

            <View style={styles.controlsContainer}>
                <TouchableOpacity
                    style={[styles.pageButton, page === 0 && styles.pageButtonDisabled]}
                    onPress={() => onPageChange(0)}
                    disabled={page === 0}
                >
                    <Icon name="first-page" size={20} color={page === 0 ? '#ccc' : '#666'} />
                </TouchableOpacity>

                <TouchableOpacity
                    style={[styles.pageButton, page === 0 && styles.pageButtonDisabled]}
                    onPress={() => onPageChange(page - 1)}
                    disabled={page === 0}
                >
                    <Icon name="chevron-left" size={20} color={page === 0 ? '#ccc' : '#666'} />
                </TouchableOpacity>

                <TouchableOpacity
                    style={styles.rowsPerPageButton}
                    onPress={() => setShowRowsSelector(true)}
                >
                    <Text style={styles.rowsPerPageText}>{rowsPerPage}</Text>
                    <Icon name="arrow-drop-down" size={20} color="#666" />
                </TouchableOpacity>

                <TouchableOpacity
                    style={[styles.pageButton, page === totalPages - 1 && styles.pageButtonDisabled]}
                    onPress={() => onPageChange(page + 1)}
                    disabled={page === totalPages - 1}
                >
                    <Icon name="chevron-right" size={20} color={page === totalPages - 1 ? '#ccc' : '#666'} />
                </TouchableOpacity>

                <TouchableOpacity
                    style={[styles.pageButton, page === totalPages - 1 && styles.pageButtonDisabled]}
                    onPress={() => onPageChange(totalPages - 1)}
                    disabled={page === totalPages - 1}
                >
                    <Icon name="last-page" size={20} color={page === totalPages - 1 ? '#ccc' : '#666'} />
                </TouchableOpacity>
            </View>

            {/* Модальное окно выбора количества строк */}
            <Modal
                visible={showRowsSelector}
                transparent
                animationType="fade"
                onRequestClose={() => setShowRowsSelector(false)}
            >
                <TouchableOpacity
                    style={styles.modalOverlay}
                    activeOpacity={1}
                    onPress={() => setShowRowsSelector(false)}
                >
                    <View style={styles.modalContent}>
                        <Text style={styles.modalTitle}>Строк на странице</Text>
                        <FlatList
                            data={rowsPerPageOptions}
                            keyExtractor={(item) => item.toString()}
                            renderItem={({ item }) => (
                                <TouchableOpacity
                                    style={[
                                        styles.optionItem,
                                        rowsPerPage === item && styles.optionItemSelected
                                    ]}
                                    onPress={() => {
                                        onRowsPerPageChange(item);
                                        setShowRowsSelector(false);
                                    }}
                                >
                                    <Text style={[
                                        styles.optionText,
                                        rowsPerPage === item && styles.optionTextSelected
                                    ]}>
                                        {item}
                                    </Text>
                                    {rowsPerPage === item && (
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
    rowsPerPageButton: {
        flexDirection: 'row',
        alignItems: 'center',
        paddingHorizontal: 8,
        paddingVertical: 4,
        borderWidth: 1,
        borderColor: '#ddd',
        borderRadius: 4,
        marginHorizontal: 8,
    },
    rowsPerPageText: {
        fontSize: 14,
        color: '#333',
        marginRight: 4,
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

## 6. Обновление экрана Users с сортировкой, пагинацией и поиском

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
import { useAuth } from '../contexts/AuthContext';
import { AuthGuard } from '../components/guards/AuthGuard';
import { LoadingSpinner } from '../components/LoadingSpinner';
import { SearchBar } from '../components/SearchBar';
import { SortHeader } from '../components/SortHeader';
import { Pagination } from '../components/Pagination';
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

    const handleUserPress = (user: User) => {
        navigation.navigate('Profile', { userId: user.id });
    };

    const renderUserItem = ({ item, index }: { item: User; index: number }) => (
        <TouchableOpacity
            style={[
                styles.userCard,
                index % 2 === 0 ? styles.cardEven : styles.cardOdd
            ]}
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
            
            <Icon name="chevron-right" size={24} color="#999" />
        </TouchableOpacity>
    );

    const renderHeader = () => (
        <View style={styles.headerContainer}>
            <View style={styles.statsContainer}>
                <Text style={styles.statsText}>
                    Показано: {paginatedUsers.length} из {totalCount}
                </Text>
                <Text style={styles.statsText}>
                    Всего пользователей: {users.length}
                </Text>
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
        marginBottom: 8,
    },
    statsText: {
        fontSize: 12,
        color: '#666',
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
        padding: 16,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    cardEven: {
        backgroundColor: '#fff',
    },
    cardOdd: {
        backgroundColor: '#fafafa',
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

## 7. Создание расширенной версии с комбинированным хуком

**src/hooks/useTableData.ts:**
```tsx
import { useState, useMemo, useCallback, useEffect } from 'react';
import { useSort, SortConfig } from './useSort';
import { useSearch, SearchConfig } from './useSearch';
import { usePagination, PaginationConfig } from './usePagination';

interface TableDataConfig<T> {
    searchConfig: SearchConfig<T>;
    sortConfig?: SortConfig<T>;
    paginationConfig?: PaginationConfig;
}

export const useTableData = <T extends object>(
    data: T[],
    config: TableDataConfig<T>
) => {
    const [items, setItems] = useState<T[]>(data);

    useEffect(() => {
        setItems(data);
    }, [data]);

    // Поиск
    const {
        searchText,
        filteredData,
        handleSearch,
        clearSearch,
        setSearchText
    } = useSearch(items, config.searchConfig);

    // Сортировка
    const {
        sortedData,
        sortConfig,
        requestSort
    } = useSort(filteredData, config.sortConfig);

    // Пагинация
    const {
        paginatedData,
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
        hasPrevPage
    } = usePagination(sortedData, config.paginationConfig);

    // Сброс пагинации при поиске или сортировке
    useEffect(() => {
        resetPagination();
    }, [searchText, sortConfig.key, sortConfig.direction]);

    return {
        // Данные
        items,
        filteredData,
        sortedData,
        paginatedData,
        totalCount,
        
        // Поиск
        searchText,
        handleSearch,
        clearSearch,
        setSearchText,
        
        // Сортировка
        sortConfig,
        requestSort,
        
        // Пагинация
        page,
        rowsPerPage,
        rowsPerPageOptions,
        handleChangePage,
        handleChangeRowsPerPage,
        resetPagination,
        totalPages,
        from,
        to,
        hasNextPage,
        hasPrevPage,
        
        // Метаданные
        filteredCount: filteredData.length,
        originalCount: items.length
    };
};
```

## 8. Создание расширенной версии экрана Users

**src/screens/UsersAdvancedScreen.tsx:**
```tsx
import React, { useEffect, useState } from 'react';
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
import { useAuth } from '../contexts/AuthContext';
import { AuthGuard } from '../components/guards/AuthGuard';
import { LoadingSpinner } from '../components/LoadingSpinner';
import { SearchBar } from '../components/SearchBar';
import { SortHeader } from '../components/SortHeader';
import { Pagination } from '../components/Pagination';
import { useTableData } from '../hooks/useTableData';
import User from '../models/user.entity';

interface UsersAdvancedScreenProps {
    navigation: any;
}

const UsersAdvancedContent: React.FC<UsersAdvancedScreenProps> = ({ navigation }) => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState(true);
    const [refreshing, setRefreshing] = useState(false);
    const [error, setError] = useState<string | null>(null);
    const { currentUser } = useAuth();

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
                    navigation.replace('Auth', { returnUrl: 'UsersAdvanced' });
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

    // Используем комбинированный хук
    const {
        paginatedData,
        searchText,
        handleSearch,
        clearSearch,
        sortConfig,
        requestSort,
        page,
        rowsPerPage,
        rowsPerPageOptions,
        handleChangePage,
        handleChangeRowsPerPage,
        from,
        to,
        totalCount,
        filteredCount,
        originalCount
    } = useTableData(users, {
        searchConfig: {
            searchableFields: ['login', 'name', 'id']
        },
        sortConfig: {
            key: 'id',
            direction: 'asc'
        },
        paginationConfig: {
            initialRowsPerPage: 5
        }
    });

    const handleUserPress = (user: User) => {
        navigation.navigate('Profile', { userId: user.id });
    };

    const renderUserItem = ({ item, index }: { item: User; index: number }) => (
        <TouchableOpacity
            style={[
                styles.userCard,
                index % 2 === 0 ? styles.cardEven : styles.cardOdd
            ]}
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
            
            <Icon name="chevron-right" size={24} color="#999" />
        </TouchableOpacity>
    );

    const renderHeader = () => (
        <View style={styles.headerContainer}>
            <View style={styles.statsContainer}>
                <Text style={styles.statsText}>
                    Показано: {paginatedData.length} из {filteredCount}
                </Text>
                <Text style={styles.statsText}>
                    Всего: {originalCount}
                </Text>
                {searchText ? (
                    <TouchableOpacity onPress={clearSearch}>
                        <Icon name="close" size={16} color="#999" />
                    </TouchableOpacity>
                ) : null}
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
            totalPages={Math.ceil(filteredCount / rowsPerPage)}
            rowsPerPage={rowsPerPage}
            rowsPerPageOptions={rowsPerPageOptions}
            onPageChange={handleChangePage}
            onRowsPerPageChange={handleChangeRowsPerPage}
            from={from}
            to={to}
            totalCount={filteredCount}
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
                data={paginatedData}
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
        </View>
    );
};

const UsersAdvancedScreen: React.FC<UsersAdvancedScreenProps> = ({ navigation }) => {
    return (
        <AuthGuard navigation={navigation} redirectTo="Auth">
            <UsersAdvancedContent navigation={navigation} />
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
        padding: 16,
        borderBottomWidth: 1,
        borderBottomColor: '#f0f0f0',
    },
    cardEven: {
        backgroundColor: '#fff',
    },
    cardOdd: {
        backgroundColor: '#fafafa',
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

export default UsersAdvancedScreen;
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

## 10. Обновление HomeScreen с ссылками на оба экрана

**src/screens/HomeScreen.tsx:**
```tsx
// Добавить в featuresContainer:
<TouchableOpacity
    style={styles.featureItem}
    onPress={() => navigation.navigate('UsersAdvanced')}
>
    <Icon name="view-list" size={24} color="#3f51b5" />
    <View style={styles.featureTextContainer}>
        <Text style={styles.featureTitle}>Расширенный список</Text>
        <Text style={styles.featureDescription}>
            Сортировка, поиск и пагинация
        </Text>
    </View>
    <Icon name="chevron-right" size={24} color="#999" />
</TouchableOpacity>
```

## Тестирование функциональности

1. **Поиск**:
   - Введите текст в поле поиска
   - Список должен фильтроваться в реальном времени
   - Отображается количество найденных пользователей

2. **Сортировка**:
   - Нажмите на заголовки столбцов
   - Данные должны сортироваться по выбранному полю
   - Иконка показывает направление сортировки

3. **Пагинация**:
   - Используйте кнопки для переключения страниц
   - Измените количество элементов на странице
   - Отображается информация о текущем диапазоне

4. **Интеграция**:
   - Поиск и сортировка работают вместе
   - Пагинация сбрасывается при изменении поиска
   - Все функции оптимизированы с useMemo

## Сравнение Angular vs React Native подходов

| Angular | React Native |
|---------|--------------|
| `MatTableDataSource` | Кастомные хуки + FlatList |
| `@ViewChild(MatSort)` | `useSort` хук |
| `(matSortChange)` | `requestSort` функция |
| `mat-paginator` | Кастомный `Pagination` компонент |
| `[(ngModel)]` для поиска | `SearchBar` компонент |
| Фильтрация через `filter()` | `useSearch` хук с useMemo |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint8
git checkout -b sprint8

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint8: Сортировка, пагинация и поиск"

# Переключение на master
git checkout master

# Ребейз sprint8 в master
git rebase sprint8
```

Эта реализация полностью воспроизводит функциональность Angular на React Native с:
- Поиском с фильтрацией в реальном времени
- Сортировкой по всем столбцам
- Пагинацией с настраиваемым количеством строк
- Отображением статистики
- Оптимизацией производительности через хуки
- Адаптивным интерфейсом для мобильных устройств