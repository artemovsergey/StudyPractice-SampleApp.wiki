В этом спринте мы добавим сортировку, пагинацию и поиск в таблицу пользователей.

## 1. Установка необходимых зависимостей

```bash
npm install @mui/material @emotion/react @emotion/styled @mui/icons-material
```

## 2. Создание кастомных хуков для сортировки и пагинации

**src/hooks/useSort.ts:**
```typescript
'use client';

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
        
        // Аналог announceSortChange из Angular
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
'use client';

import { useState, useMemo } from 'react';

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

    const handleChangePage = (event: unknown, newPage: number) => {
        setPage(newPage);
    };

    const handleChangeRowsPerPage = (event: React.ChangeEvent<HTMLInputElement>) => {
        setRowsPerPage(parseInt(event.target.value, 10));
        setPage(0);
    };

    const resetPagination = () => {
        setPage(0);
    };

    return {
        paginatedData,
        page,
        rowsPerPage,
        rowsPerPageOptions,
        handleChangePage,
        handleChangeRowsPerPage,
        resetPagination,
        totalCount: data.length
    };
};
```

**src/hooks/useSearch.ts:**
```typescript
'use client';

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

        return data.filter(item => {
            return config.searchableFields.some(field => {
                const value = item[field]?.toString().toLowerCase() || '';
                return value.includes(searchText.toLowerCase());
            });
        });
    }, [data, searchText, config.searchableFields]);

    const handleSearch = useCallback((value: string) => {
        setSearchText(value);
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

## 3. Обновление страницы Users с сортировкой, пагинацией и поиском

**src/app/users/page.tsx:**
```tsx
'use client';

import React, { useEffect, useState } from 'react';
import { useRouter } from 'next/navigation';
import {
    Container,
    Typography,
    Paper,
    Table,
    TableBody,
    TableCell,
    TableContainer,
    TableHead,
    TableRow,
    TableSortLabel,
    TablePagination,
    Alert,
    CircularProgress,
    Box,
    Button,
    Chip,
    IconButton,
    Tooltip,
    TextField,
    InputAdornment
} from '@mui/material';
import {
    Refresh as RefreshIcon,
    Search as SearchIcon,
    Close as CloseIcon,
    Visibility as VisibilityIcon,
    Edit as EditIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import { useSort, Order } from '@/hooks/useSort';
import { usePagination } from '@/hooks/usePagination';
import { useSearch } from '@/hooks/useSearch';
import User from '@/models/user.entity';
import './users.css';

const UsersContent: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(false);
    const [error, setError] = useState<string | null>(null);
    const [refreshKey, setRefreshKey] = useState(0);
    const { currentUser } = useAuth();
    const router = useRouter();

    // Загрузка данных
    useEffect(() => {
        loadUsers();
    }, [refreshKey]);

    const loadUsers = async () => {
        try {
            setLoading(true);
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
        totalCount
    } = usePagination(sortedUsers, { initialRowsPerPage: 5 });

    // Сброс пагинации при поиске
    useEffect(() => {
        resetPagination();
    }, [searchText, resetPagination]);

    const handleViewProfile = (userId: number) => {
        router.push(`/users/${userId}`);
    };

    const handleEditUser = (userId: number) => {
        router.push(`/edit/${userId}`);
    };

    const handleRefresh = () => {
        setRefreshKey(prev => prev + 1);
    };

    // Функция для получения класса сортировки (аналог announceSortChange)
    const getSortLabel = (column: keyof User) => {
        return sortConfig.key === column ? sortConfig.direction : undefined;
    };

    return (
        <Container maxWidth="lg" className="users-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
                <Typography variant="h4" component="h1">
                    Пользователи: {searchedUsers.length} из {users.length}
                </Typography>
                <Button
                    variant="contained"
                    color="primary"
                    startIcon={<RefreshIcon />}
                    onClick={handleRefresh}
                    disabled={loading}
                >
                    Обновить
                </Button>
            </Box>

            {/* Поле поиска */}
            <Box className="search-container" mb={3}>
                <TextField
                    fullWidth
                    variant="outlined"
                    placeholder="Поиск по ID, логину или имени..."
                    value={searchText}
                    onChange={(e) => handleSearch(e.target.value)}
                    disabled={loading}
                    className="search-input"
                    InputProps={{
                        startAdornment: (
                            <InputAdornment position="start">
                                <SearchIcon color="action" />
                            </InputAdornment>
                        ),
                        endAdornment: searchText && (
                            <InputAdornment position="end">
                                <IconButton
                                    aria-label="clear search"
                                    onClick={clearSearch}
                                    edge="end"
                                    size="small"
                                >
                                    <CloseIcon />
                                </IconButton>
                            </InputAdornment>
                        )
                    }}
                />
            </Box>

            {loading && (
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="200px">
                    <CircularProgress />
                </Box>
            )}

            {error && (
                <Alert severity="error" sx={{ mb: 2 }}>
                    {error}
                </Alert>
            )}
            
            {!loading && searchedUsers.length === 0 ? (
                <Alert severity="warning">
                    {users.length === 0 
                        ? 'Сервер API не активен или нет пользователей'
                        : 'Пользователи не найдены'}
                </Alert>
            ) : (
                <>
                    <TableContainer component={Paper} elevation={3}>
                        <Table sx={{ minWidth: 650 }} aria-label="users table with sorting">
                            <TableHead>
                                <TableRow>
                                    <TableCell sortDirection={getSortLabel('id')}>
                                        <TableSortLabel
                                            active={sortConfig.key === 'id'}
                                            direction={sortConfig.key === 'id' ? sortConfig.direction : 'asc'}
                                            onClick={() => requestSort('id')}
                                        >
                                            ID
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell sortDirection={getSortLabel('name')}>
                                        <TableSortLabel
                                            active={sortConfig.key === 'name'}
                                            direction={sortConfig.key === 'name' ? sortConfig.direction : 'asc'}
                                            onClick={() => requestSort('name')}
                                        >
                                            Имя
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell sortDirection={getSortLabel('login')}>
                                        <TableSortLabel
                                            active={sortConfig.key === 'login'}
                                            direction={sortConfig.key === 'login' ? sortConfig.direction : 'asc'}
                                            onClick={() => requestSort('login')}
                                        >
                                            Логин
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell align="center">Действия</TableCell>
                                </TableRow>
                            </TableHead>
                            <TableBody>
                                {paginatedUsers.map((user) => (
                                    <TableRow 
                                        key={user.id}
                                        hover
                                        className="user-row"
                                    >
                                        <TableCell>{user.id}</TableCell>
                                        <TableCell>{user.name || '-'}</TableCell>
                                        <TableCell>{user.login}</TableCell>
                                        <TableCell align="center">
                                            <Box display="flex" gap={1} justifyContent="center">
                                                <Tooltip title="Просмотреть профиль">
                                                    <IconButton
                                                        color="primary"
                                                        size="small"
                                                        onClick={() => handleViewProfile(user.id)}
                                                    >
                                                        <VisibilityIcon />
                                                    </IconButton>
                                                </Tooltip>
                                                {currentUser?.id === user.id && (
                                                    <Tooltip title="Редактировать">
                                                        <IconButton
                                                            color="secondary"
                                                            size="small"
                                                            onClick={() => handleEditUser(user.id)}
                                                        >
                                                            <EditIcon />
                                                        </IconButton>
                                                    </Tooltip>
                                                )}
                                            </Box>
                                        </TableCell>
                                    </TableRow>
                                ))}
                            </TableBody>
                        </Table>
                    </TableContainer>

                    {/* Информация о текущих пользователях */}
                    <Box className="pagination-info" mt={2}>
                        <Chip 
                            label={`Показано: ${paginatedUsers.length} из ${searchedUsers.length}`}
                            color="primary"
                            variant="outlined"
                            size="small"
                        />
                    </Box>

                    {/* Пагинация */}
                    <TablePagination
                        rowsPerPageOptions={rowsPerPageOptions}
                        component="div"
                        count={searchedUsers.length}
                        rowsPerPage={rowsPerPage}
                        page={page}
                        onPageChange={handleChangePage}
                        onRowsPerPageChange={handleChangeRowsPerPage}
                        labelRowsPerPage="Строк на странице:"
                        labelDisplayedRows={({ from, to, count }) => 
                            `${from}-${to} из ${count !== -1 ? count : `больше чем ${to}`}`}
                        showFirstButton
                        showLastButton
                        className="pagination"
                    />
                </>
            )}
        </Container>
    );
};

const UsersPage: React.FC = () => {
    return (
        <AuthGuard>
            <UsersContent />
        </AuthGuard>
    );
};

export default UsersPage;
```

## 4. Создание кастомного хука для комбинированной обработки данных

**src/hooks/useTableData.ts:**
```typescript
'use client';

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
        totalCount
    } = usePagination(sortedData, config.paginationConfig);

    // Сброс пагинации при поиске или сортировке
    useEffect(() => {
        resetPagination();
    }, [searchText, sortConfig.key, sortConfig.direction, resetPagination]);

    return {
        // Данные
        items,
        filteredData,
        sortedData,
        paginatedData,
        totalCount: filteredData.length,
        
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
        
        // Метаданные
        from: page * rowsPerPage + 1,
        to: Math.min((page + 1) * rowsPerPage, filteredData.length)
    };
};
```

## 5. Альтернативная версия Users с комбинированным хуком

**src/app/users/advanced/page.tsx:**
```tsx
'use client';

import React, { useEffect, useState } from 'react';
import { useRouter } from 'next/navigation';
import {
    Container,
    Typography,
    Paper,
    Table,
    TableBody,
    TableCell,
    TableContainer,
    TableHead,
    TableRow,
    TableSortLabel,
    TablePagination,
    Alert,
    CircularProgress,
    Box,
    Button,
    Chip,
    IconButton,
    Tooltip,
    TextField,
    InputAdornment,
    Badge
} from '@mui/material';
import {
    Refresh as RefreshIcon,
    Search as SearchIcon,
    Close as CloseIcon,
    Visibility as VisibilityIcon,
    Edit as EditIcon,
    FilterList as FilterIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import { useTableData } from '@/hooks/useTableData';
import User from '@/models/user.entity';
import '../users.css';

const AdvancedUsersContent: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(false);
    const [error, setError] = useState<string | null>(null);
    const [refreshKey, setRefreshKey] = useState(0);
    const { currentUser } = useAuth();
    const router = useRouter();

    useEffect(() => {
        loadUsers();
    }, [refreshKey]);

    const loadUsers = async () => {
        try {
            setLoading(true);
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
        totalCount,
        from,
        to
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

    const handleViewProfile = (userId: number) => {
        router.push(`/users/${userId}`);
    };

    const handleEditUser = (userId: number) => {
        router.push(`/edit/${userId}`);
    };

    const handleRefresh = () => {
        setRefreshKey(prev => prev + 1);
    };

    return (
        <Container maxWidth="lg" className="users-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
                <Typography variant="h4" component="h1">
                    Пользователи
                </Typography>
                <Button
                    variant="contained"
                    color="primary"
                    startIcon={<RefreshIcon />}
                    onClick={handleRefresh}
                    disabled={loading}
                >
                    Обновить
                </Button>
            </Box>

            {/* Статистика и поиск */}
            <Box className="stats-bar" mb={2}>
                <Chip 
                    label={`Всего: ${users.length}`}
                    color="primary"
                    size="small"
                />
                <Chip 
                    label={`Отфильтровано: ${totalCount}`}
                    color={totalCount !== users.length ? "secondary" : "default"}
                    size="small"
                />
                <Chip 
                    label={`На странице: ${paginatedData.length}`}
                    variant="outlined"
                    size="small"
                />
            </Box>

            {/* Поле поиска */}
            <Box className="search-container" mb={3}>
                <TextField
                    fullWidth
                    variant="outlined"
                    placeholder="Поиск по ID, логину или имени..."
                    value={searchText}
                    onChange={(e) => handleSearch(e.target.value)}
                    disabled={loading}
                    className="search-input"
                    InputProps={{
                        startAdornment: (
                            <InputAdornment position="start">
                                <SearchIcon color="action" />
                            </InputAdornment>
                        ),
                        endAdornment: searchText && (
                            <InputAdornment position="end">
                                <IconButton
                                    aria-label="clear search"
                                    onClick={clearSearch}
                                    edge="end"
                                    size="small"
                                >
                                    <CloseIcon />
                                </IconButton>
                            </InputAdornment>
                        )
                    }}
                />
            </Box>

            {loading && (
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="200px">
                    <CircularProgress />
                </Box>
            )}

            {error && (
                <Alert severity="error" sx={{ mb: 2 }}>
                    {error}
                </Alert>
            )}
            
            {!loading && totalCount === 0 ? (
                <Alert severity="warning">
                    {users.length === 0 
                        ? 'Сервер API не активен или нет пользователей'
                        : 'Пользователи не найдены'}
                </Alert>
            ) : (
                <>
                    <TableContainer component={Paper} elevation={3}>
                        <Table sx={{ minWidth: 650 }} aria-label="users table">
                            <TableHead>
                                <TableRow>
                                    <TableCell>
                                        <TableSortLabel
                                            active={sortConfig.key === 'id'}
                                            direction={sortConfig.key === 'id' ? sortConfig.direction : 'asc'}
                                            onClick={() => requestSort('id')}
                                        >
                                            ID
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell>
                                        <TableSortLabel
                                            active={sortConfig.key === 'name'}
                                            direction={sortConfig.key === 'name' ? sortConfig.direction : 'asc'}
                                            onClick={() => requestSort('name')}
                                        >
                                            Имя
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell>
                                        <TableSortLabel
                                            active={sortConfig.key === 'login'}
                                            direction={sortConfig.key === 'login' ? sortConfig.direction : 'asc'}
                                            onClick={() => requestSort('login')}
                                        >
                                            Логин
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell align="center">Действия</TableCell>
                                </TableRow>
                            </TableHead>
                            <TableBody>
                                {paginatedData.map((user) => (
                                    <TableRow 
                                        key={user.id}
                                        hover
                                        className="user-row"
                                    >
                                        <TableCell>
                                            <Badge 
                                                color="primary" 
                                                variant="dot" 
                                                invisible={currentUser?.id !== user.id}
                                            >
                                                {user.id}
                                            </Badge>
                                        </TableCell>
                                        <TableCell>{user.name || '-'}</TableCell>
                                        <TableCell>{user.login}</TableCell>
                                        <TableCell align="center">
                                            <Box display="flex" gap={1} justifyContent="center">
                                                <Tooltip title="Просмотреть профиль">
                                                    <IconButton
                                                        color="primary"
                                                        size="small"
                                                        onClick={() => handleViewProfile(user.id)}
                                                    >
                                                        <VisibilityIcon />
                                                    </IconButton>
                                                </Tooltip>
                                                {currentUser?.id === user.id && (
                                                    <Tooltip title="Редактировать">
                                                        <IconButton
                                                            color="secondary"
                                                            size="small"
                                                            onClick={() => handleEditUser(user.id)}
                                                        >
                                                            <EditIcon />
                                                        </IconButton>
                                                    </Tooltip>
                                                )}
                                            </Box>
                                        </TableCell>
                                    </TableRow>
                                ))}
                            </TableBody>
                        </Table>
                    </TableContainer>

                    {/* Информация о пагинации */}
                    <Box className="pagination-info" mt={2} display="flex" justifyContent="space-between" alignItems="center">
                        <Typography variant="body2" color="textSecondary">
                            Показаны записи {from}-{to} из {totalCount}
                        </Typography>
                        {searchText && (
                            <Chip
                                icon={<FilterIcon />}
                                label={`Фильтр: "${searchText}"`}
                                onDelete={clearSearch}
                                size="small"
                                color="info"
                            />
                        )}
                    </Box>

                    {/* Пагинация */}
                    <TablePagination
                        rowsPerPageOptions={rowsPerPageOptions}
                        component="div"
                        count={totalCount}
                        rowsPerPage={rowsPerPage}
                        page={page}
                        onPageChange={handleChangePage}
                        onRowsPerPageChange={handleChangeRowsPerPage}
                        labelRowsPerPage="Строк на странице:"
                        labelDisplayedRows={({ from, to, count }) => 
                            `${from}-${to} из ${count}`}
                        showFirstButton
                        showLastButton
                        className="pagination"
                    />
                </>
            )}
        </Container>
    );
};

const AdvancedUsersPage: React.FC = () => {
    return (
        <AuthGuard>
            <AdvancedUsersContent />
        </AuthGuard>
    );
};

export default AdvancedUsersPage;
```

## 6. Обновление стилей

**src/app/users/users.css:**
```css
.users-container {
    flex: 1;
    padding: 2rem 1rem;
    min-height: calc(100vh - 64px);
}

/* Стили для строк таблицы */
.user-row {
    cursor: pointer;
    transition: background-color 0.2s ease !important;
}

.user-row:hover {
    background-color: rgba(63, 81, 181, 0.04) !important;
}

/* Статистика */
.stats-bar {
    display: flex;
    gap: 0.5rem;
    flex-wrap: wrap;
}

/* Поиск */
.search-container {
    margin-bottom: 1rem;
}

.search-input {
    width: 100%;
}

/* Пагинация */
.pagination-info {
    margin-top: 1rem;
    padding: 0.5rem;
    background-color: rgba(0, 0, 0, 0.02);
    border-radius: 4px;
}

.pagination {
    margin-top: 1rem;
    background-color: #f5f5f5;
    border-radius: 4px;
}

/* Активный сортировщик */
.MuiTableSortLabel-active {
    color: #3f51b5 !important;
    font-weight: bold !important;
}

/* Адаптивность */
@media (max-width: 600px) {
    .users-container {
        padding: 1rem 0.5rem;
    }
    
    .MuiTableCell-root {
        padding: 8px !important;
    }
    
    .stats-bar {
        justify-content: center;
    }
}

@media (prefers-color-scheme: dark) {
    .pagination-info {
        background-color: rgba(255, 255, 255, 0.05);
    }
    
    .pagination {
        background-color: #2d2d2d;
    }
}
```

## 7. Добавление навигации к расширенной версии

**src/app/page.tsx:**
```tsx
'use client';

import { useEffect } from 'react';
import { useRouter } from 'next/navigation';

export default function Home() {
    const router = useRouter();

    useEffect(() => {
        router.push('/home');
    }, [router]);

    return null;
}
```

**src/app/home/page.tsx:**
```tsx
'use client';

import React from 'react';
import Link from 'next/link';
import { Container, Typography, Box, Paper, Button, Avatar, Chip, Divider } from '@mui/material';
import { useAuth } from '@/contexts/AuthContext';
import { 
    Person as PersonIcon, 
    TableChart as TableIcon,
    Storage as StorageIcon 
} from '@mui/icons-material';
import './home.css';

const HomePage: React.FC = () => {
    const { currentUser } = useAuth();

    return (
        <Container maxWidth="lg" className="home-container">
            <Paper elevation={3} className="home-paper">
                {currentUser ? (
                    <>
                        <Box display="flex" alignItems="center" justifyContent="center" gap={2} mb={3}>
                            <Avatar 
                                sx={{ 
                                    width: 80, 
                                    height: 80, 
                                    bgcolor: 'primary.main',
                                    fontSize: '2rem'
                                }}
                            >
                                {currentUser.login?.charAt(0).toUpperCase() || 'U'}
                            </Avatar>
                            <Box textAlign="left">
                                <Typography variant="h3" component="h1">
                                    Добро пожаловать, {currentUser.login}!
                                </Typography>
                                <Typography variant="subtitle1" color="textSecondary">
                                    ID: {currentUser.id} • {currentUser.name || 'Без имени'}
                                </Typography>
                            </Box>
                        </Box>

                        <Box mt={4}>
                            <Typography variant="h5" gutterBottom>
                                Навигация
                            </Typography>
                            <Divider sx={{ mb: 3 }} />
                            
                            <Box display="flex" gap={2} flexWrap="wrap" justifyContent="center">
                                <Button
                                    variant="contained"
                                    color="primary"
                                    startIcon={<PersonIcon />}
                                    component={Link}
                                    href={`/users/${currentUser.id}`}
                                    size="large"
                                >
                                    Мой профиль
                                </Button>
                                <Button
                                    variant="outlined"
                                    color="primary"
                                    startIcon={<TableIcon />}
                                    component={Link}
                                    href="/users"
                                    size="large"
                                >
                                    Список пользователей
                                </Button>
                                <Button
                                    variant="outlined"
                                    color="secondary"
                                    startIcon={<StorageIcon />}
                                    component={Link}
                                    href="/users/advanced"
                                    size="large"
                                >
                                    Расширенная таблица
                                </Button>
                            </Box>
                        </Box>
                    </>
                ) : (
                    <>
                        <Typography variant="h2" component="h1" gutterBottom align="center">
                            Добро пожаловать
                        </Typography>
                        <Typography variant="h5" component="p" align="center" color="textSecondary" paragraph>
                            Войдите или зарегистрируйтесь чтобы продолжить
                        </Typography>
                        <Box mt={4} display="flex" gap={2} justifyContent="center">
                            <Button
                                component={Link}
                                href="/auth"
                                variant="contained"
                                color="primary"
                                size="large"
                            >
                                Войти
                            </Button>
                            <Button
                                component={Link}
                                href="/sign"
                                variant="outlined"
                                color="primary"
                                size="large"
                            >
                                Регистрация
                            </Button>
                        </Box>
                    </>
                )}
            </Paper>
        </Container>
    );
};

export default HomePage;
```

## Тестирование функциональности

1. **Сортировка**:
   - Нажмите на заголовок столбца "ID" - данные отсортируются по ID
   - Повторный клик изменит направление сортировки
   - Активный столбец подсвечивается

2. **Пагинация**:
   - По умолчанию отображается 5 строк на странице
   - Можно изменить количество строк (5, 10, 25, 50)
   - Работают кнопки переключения страниц

3. **Поиск**:
   - Введите текст в поле поиска
   - Таблица отфильтруется по ID, логину или имени
   - Отображается количество найденных пользователей
   - Кнопка "крестик" очищает поиск

4. **Интеграция**:
   - Все функции работают вместе
   - Поиск применяется к полному набору данных
   - Сортировка работает с отфильтрованными данными
   - Пагинация работает с отсортированными и отфильтрованными данными

5. **Статистика**:
   - Отображается общее количество пользователей
   - Количество отфильтрованных пользователей
   - Количество на текущей странице

## Сравнение Angular vs Next.js подходов

| Angular | Next.js |
|---------|---------|
| `MatTableDataSource` с sort/paginator | Кастомные хуки `useSort`, `usePagination`, `useSearch` |
| `@ViewChild(MatSort)` | `useState` для сортировки |
| `(matSortChange)="announceSortChange()"` | `requestSort` с логированием |
| `mat-paginator` с `[pageSizeOptions]` | `TablePagination` компонент |
| `[(ngModel)]` для поиска | Контролируемый `TextField` |
| Фильтрация через `filter()` | `useMemo` для оптимизации |
| `{{currentUsers().length}} из {{ users().length }}` | `{searchedUsers.length} из {users.length}` |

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

Эта реализация полностью воспроизводит функциональность Angular на Next.js с:
- Сортировкой по всем столбцам таблицы
- Пагинацией с настраиваемым количеством строк
- Поиском с фильтрацией в реальном времени
- Отображением количества отфильтрованных пользователей
- Интеграцией всех функций для удобной работы с данными
- Расширенной версией с комбинированным хуком