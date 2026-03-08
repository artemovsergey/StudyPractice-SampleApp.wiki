В этом спринте мы реализуем серверную пагинацию для эффективной работы с большими объемами данных.

## 1. Обновление сервиса Users с поддержкой серверной пагинации

**src/services/users.service.ts:**
```typescript
import User from '../models/user.entity';
import api from './axios.config';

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
        const response = await api.get<User[]>('/Users');
        return response.data;
    }

    // Получение пользователей с серверной пагинацией
    async getAllWithPagination(pageSize: number, pageNumber: number): Promise<PaginatedResult<User>> {
        const params = new URLSearchParams();
        params.append('PageSize', pageSize.toString());
        params.append('PageNumber', pageNumber.toString());

        console.log(`Запрос пользователей: pageSize=${pageSize}, pageNumber=${pageNumber}`);
        const response = await api.get<PaginatedResult<User>>(`/Users/option?${params.toString()}`);
        console.log('Получен ответ:', response.data);
        return response.data;
    }

    async get(id: number): Promise<User> {
        const response = await api.get<User>(`/Users/${id}`);
        return response.data;
    }

    async create(user: Partial<User>): Promise<User> {
        const response = await api.post<User>('/Users', user);
        return response.data;
    }

    async update(user: User): Promise<User> {
        const response = await api.put<User>('/Users', user);
        return response.data;
    }

    async del(id: number): Promise<boolean> {
        const response = await api.delete<boolean>(`/Users/${id}`);
        return response.data;
    }
}

export const usersService = new UsersService();
```

## 2. Создание хука для серверной пагинации

**src/hooks/useServerPagination.ts:**
```typescript
'use client';

import { useState, useCallback } from 'react';
import { usersService, PaginatedResult } from '@/services/users.service';
import User from '@/models/user.entity';

interface UseServerPaginationProps {
    initialPageSize?: number;
    initialPageNumber?: number;
    autoLoad?: boolean;
}

export const useServerPagination = (props?: UseServerPaginationProps) => {
    const [pageNumber, setPageNumber] = useState(props?.initialPageNumber || 1);
    const [pageSize, setPageSize] = useState(props?.initialPageSize || 5);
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

    const goToPage = (newPage: number) => {
        if (newPage >= 1 && newPage <= totalPages) {
            setPageNumber(newPage);
        }
    };

    const nextPage = () => {
        if (pageNumber < totalPages) {
            setPageNumber(prev => prev + 1);
        }
    };

    const prevPage = () => {
        if (pageNumber > 1) {
            setPageNumber(prev => prev - 1);
        }
    };

    const changePageSize = (newSize: number) => {
        setPageSize(newSize);
        setPageNumber(1); // Сбрасываем на первую страницу
    };

    const refresh = () => {
        return loadPage();
    };

    const reset = () => {
        setPageNumber(1);
        setPageSize(props?.initialPageSize || 5);
        setData([]);
        setError(null);
    };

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
        
        // Диапазон отображаемых элементов
        from: (pageNumber - 1) * pageSize + 1,
        to: Math.min(pageNumber * pageSize, totalItems)
    };
};
```

## 3. Создание страницы с серверной пагинацией

**src/app/users/server-pagination/page.tsx:**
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
    LinearProgress,
    Card,
    CardContent,
    Grid
} from '@mui/material';
import {
    Refresh as RefreshIcon,
    Search as SearchIcon,
    Close as CloseIcon,
    Visibility as VisibilityIcon,
    Edit as EditIcon,
    Delete as DeleteIcon,
    Add as AddIcon,
    FirstPage as FirstPageIcon,
    LastPage as LastPageIcon,
    ChevronLeft as ChevronLeftIcon,
    ChevronRight as ChevronRightIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { messageService } from '@/services/message.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import { useServerPagination } from '@/hooks/useServerPagination';
import AddUserDialog from '@/components/AddUserDialog';
import ConfirmDialog from '@/components/ConfirmDialog';
import User from '@/models/user.entity';
import './server-pagination.css';

const ServerPaginationContent: React.FC = () => {
    const [searchText, setSearchText] = useState('');
    const [filteredData, setFilteredData] = useState<User[]>([]);
    const { currentUser } = useAuth();
    const router = useRouter();

    // Состояния для диалогов
    const [addDialogOpen, setAddDialogOpen] = useState(false);
    const [deleteDialogOpen, setDeleteDialogOpen] = useState(false);
    const [userToDelete, setUserToDelete] = useState<User | null>(null);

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
        to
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
            const filtered = data.filter(user => 
                user.login.toLowerCase().includes(searchText.toLowerCase()) ||
                (user.name && user.name.toLowerCase().includes(searchText.toLowerCase())) ||
                user.id.toString().includes(searchText)
            );
            setFilteredData(filtered);
        }
    }, [data, searchText]);

    // Загрузка данных при монтировании
    useEffect(() => {
        loadPage();
    }, []);

    // CRUD операции с перезагрузкой текущей страницы
    const handleAddUser = async (newUser: Partial<User>) => {
        try {
            setAddDialogOpen(false);
            
            await usersService.create(newUser as User);
            messageService.message('Пользователь успешно создан', 3000, '#3F51B5');
            
            // Перезагружаем текущую страницу
            await refresh();
        } catch (err: any) {
            console.error('Error creating user:', err);
            
            const errors = err.response?.data?.errors;
            if (errors) {
                Object.values(errors).forEach((err: any) => {
                    messageService.error(err[0]);
                });
            } else {
                messageService.error(err.response?.data?.message || 'Ошибка при создании пользователя');
            }
        }
    };

    const handleDeleteClick = (user: User) => {
        setUserToDelete(user);
        setDeleteDialogOpen(true);
    };

    const handleDeleteConfirm = async () => {
        if (!userToDelete) return;

        try {
            setDeleteDialogOpen(false);
            console.log(`Удаление пользователя: ${userToDelete.login}`);
            
            await usersService.del(userToDelete.id);
            messageService.message(`Пользователь ${userToDelete.login} удален`, 3000, '#3F51B5');
            
            // Перезагружаем текущую страницу
            await refresh();
        } catch (err: any) {
            console.error('Error deleting user:', err);
            messageService.error(err.response?.data?.message || 'Ошибка при удалении пользователя');
        } finally {
            setUserToDelete(null);
        }
    };

    const handleDeleteCancel = () => {
        setDeleteDialogOpen(false);
        setUserToDelete(null);
    };

    const handleViewProfile = (userId: number) => {
        router.push(`/users/${userId}`);
    };

    const handleEditUser = (userId: number) => {
        router.push(`/edit/${userId}`);
    };

    const handleChangePage = (event: unknown, newPage: number) => {
        // Material UI пагинация с 0, API с 1
        goToPage(newPage + 1);
    };

    const handleChangeRowsPerPage = (event: React.ChangeEvent<HTMLInputElement>) => {
        const newSize = parseInt(event.target.value, 10);
        changePageSize(newSize);
    };

    const clearSearch = () => {
        setSearchText('');
    };

    return (
        <Container maxWidth="lg" className="server-pagination-container">
            {/* Индикатор загрузки */}
            {loading && <LinearProgress className="loading-bar" />}

            <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
                <Typography variant="h4" component="h1">
                    Серверная пагинация
                </Typography>
                <Box display="flex" gap={2}>
                    <Button
                        variant="contained"
                        color="success"
                        startIcon={<AddIcon />}
                        onClick={() => setAddDialogOpen(true)}
                        disabled={loading}
                    >
                        Создать
                    </Button>
                    <Button
                        variant="contained"
                        color="primary"
                        startIcon={<RefreshIcon />}
                        onClick={refresh}
                        disabled={loading}
                    >
                        Обновить
                    </Button>
                </Box>
            </Box>

            {/* Информационные карточки */}
            <Grid container spacing={2} className="info-cards">
                <Grid item xs={12} sm={6} md={3}>
                    <Card>
                        <CardContent>
                            <Typography color="textSecondary" gutterBottom>
                                Всего записей
                            </Typography>
                            <Typography variant="h4">
                                {totalItems}
                            </Typography>
                        </CardContent>
                    </Card>
                </Grid>
                <Grid item xs={12} sm={6} md={3}>
                    <Card>
                        <CardContent>
                            <Typography color="textSecondary" gutterBottom>
                                Страниц
                            </Typography>
                            <Typography variant="h4">
                                {totalPages}
                            </Typography>
                        </CardContent>
                    </Card>
                </Grid>
                <Grid item xs={12} sm={6} md={3}>
                    <Card>
                        <CardContent>
                            <Typography color="textSecondary" gutterBottom>
                                Текущая страница
                            </Typography>
                            <Typography variant="h4">
                                {pageNumber} / {totalPages}
                            </Typography>
                        </CardContent>
                    </Card>
                </Grid>
                <Grid item xs={12} sm={6} md={3}>
                    <Card>
                        <CardContent>
                            <Typography color="textSecondary" gutterBottom>
                                Записей на странице
                            </Typography>
                            <Typography variant="h4">
                                {pageSize}
                            </Typography>
                        </CardContent>
                    </Card>
                </Grid>
            </Grid>

            {/* Поле поиска (локальный поиск) */}
            <Box className="search-container" mb={3}>
                <TextField
                    fullWidth
                    variant="outlined"
                    placeholder="Поиск по загруженной странице..."
                    value={searchText}
                    onChange={(e) => setSearchText(e.target.value)}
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

            {error && (
                <Alert severity="error" sx={{ mb: 2 }}>
                    {error}
                </Alert>
            )}
            
            {!loading && filteredData.length === 0 ? (
                <Alert severity="warning">
                    {totalItems === 0 
                        ? 'Сервер API не активен или нет пользователей'
                        : 'Пользователи не найдены на текущей странице'}
                </Alert>
            ) : (
                <>
                    <TableContainer component={Paper} elevation={3}>
                        <Table sx={{ minWidth: 650 }} aria-label="users table">
                            <TableHead>
                                <TableRow>
                                    <TableCell>ID</TableCell>
                                    <TableCell>Имя</TableCell>
                                    <TableCell>Логин</TableCell>
                                    <TableCell align="center">Действия</TableCell>
                                </TableRow>
                            </TableHead>
                            <TableBody>
                                {filteredData.map((user) => (
                                    <TableRow key={user.id} className="user-row">
                                        <TableCell>{user.id}</TableCell>
                                        <TableCell>{user.name || '-'}</TableCell>
                                        <TableCell>{user.login}</TableCell>
                                        <TableCell align="center">
                                            <Box display="flex" gap={1} justifyContent="center">
                                                <Tooltip title="Просмотреть профиль">
                                                    <IconButton
                                                        color="info"
                                                        size="small"
                                                        onClick={() => handleViewProfile(user.id)}
                                                    >
                                                        <VisibilityIcon />
                                                    </IconButton>
                                                </Tooltip>
                                                
                                                {currentUser?.id === user.id && (
                                                    <Tooltip title="Редактировать">
                                                        <IconButton
                                                            color="primary"
                                                            size="small"
                                                            onClick={() => handleEditUser(user.id)}
                                                        >
                                                            <EditIcon />
                                                        </IconButton>
                                                    </Tooltip>
                                                )}
                                                
                                                {currentUser?.id !== user.id && (
                                                    <Tooltip title="Удалить">
                                                        <IconButton
                                                            color="error"
                                                            size="small"
                                                            onClick={() => handleDeleteClick(user)}
                                                        >
                                                            <DeleteIcon />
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

                    {/* Навигация по страницам */}
                    <Box className="pagination-controls">
                        <Box display="flex" gap={1} alignItems="center">
                            <Tooltip title="Первая страница">
                                <span>
                                    <IconButton
                                        onClick={() => goToPage(1)}
                                        disabled={pageNumber === 1 || loading}
                                    >
                                        <FirstPageIcon />
                                    </IconButton>
                                </span>
                            </Tooltip>
                            <Tooltip title="Предыдущая страница">
                                <span>
                                    <IconButton
                                        onClick={() => goToPage(pageNumber - 1)}
                                        disabled={pageNumber === 1 || loading}
                                    >
                                        <ChevronLeftIcon />
                                    </IconButton>
                                </span>
                            </Tooltip>
                            
                            <Chip 
                                label={`Страница ${pageNumber} из ${totalPages}`}
                                color="primary"
                                variant="outlined"
                            />
                            
                            <Tooltip title="Следующая страница">
                                <span>
                                    <IconButton
                                        onClick={() => goToPage(pageNumber + 1)}
                                        disabled={pageNumber === totalPages || loading}
                                    >
                                        <ChevronRightIcon />
                                    </IconButton>
                                </span>
                            </Tooltip>
                            <Tooltip title="Последняя страница">
                                <span>
                                    <IconButton
                                        onClick={() => goToPage(totalPages)}
                                        disabled={pageNumber === totalPages || loading}
                                    >
                                        <LastPageIcon />
                                    </IconButton>
                                </span>
                            </Tooltip>
                        </Box>
                        
                        <Box display="flex" gap={2} alignItems="center">
                            <Typography variant="body2" color="textSecondary">
                                Показаны записи {from}-{to} из {totalItems}
                            </Typography>
                            
                            <TextField
                                select
                                value={pageSize}
                                onChange={handleChangeRowsPerPage}
                                disabled={loading}
                                size="small"
                                SelectProps={{
                                    native: true,
                                }}
                                sx={{ width: 100 }}
                            >
                                {[5, 10, 25, 50].map((option) => (
                                    <option key={option} value={option}>
                                        {option}
                                    </option>
                                ))}
                            </TextField>
                        </Box>
                    </Box>
                </>
            )}

            {/* Диалог добавления пользователя */}
            <AddUserDialog
                open={addDialogOpen}
                onClose={() => setAddDialogOpen(false)}
                onSave={handleAddUser}
            />

            {/* Диалог подтверждения удаления */}
            <ConfirmDialog
                open={deleteDialogOpen}
                title="Подтверждение удаления"
                message={`Вы действительно хотите удалить пользователя ${userToDelete?.login}? Это действие нельзя отменить.`}
                confirmText="Удалить"
                cancelText="Отмена"
                onConfirm={handleDeleteConfirm}
                onCancel={handleDeleteCancel}
                severity="error"
            />
        </Container>
    );
};

const ServerPaginationPage: React.FC = () => {
    return (
        <AuthGuard>
            <ServerPaginationContent />
        </AuthGuard>
    );
};

export default ServerPaginationPage;
```

## 4. Создание стилей для страницы серверной пагинации

**src/app/users/server-pagination/server-pagination.css:**
```css
.server-pagination-container {
    flex: 1;
    padding: 2rem 1rem;
    min-height: calc(100vh - 64px);
    position: relative;
}

.loading-bar {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    z-index: 1000;
}

.info-cards {
    margin-bottom: 2rem;
}

.info-cards .MuiCard-root {
    background: linear-gradient(135deg, rgba(63, 81, 181, 0.05) 0%, rgba(63, 81, 181, 0.1) 100%);
    border-radius: 12px;
    transition: transform 0.2s ease;
}

.info-cards .MuiCard-root:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
}

.info-cards .MuiCardContent-root {
    text-align: center;
}

/* Поиск */
.search-container {
    margin-bottom: 1rem;
}

.search-input {
    width: 100%;
}

/* Строки таблицы */
.user-row {
    transition: background-color 0.2s ease !important;
}

.user-row:hover {
    background-color: rgba(63, 81, 181, 0.04) !important;
}

/* Пагинация */
.pagination-controls {
    margin-top: 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 1rem;
    padding: 1rem;
    background-color: #f5f5f5;
    border-radius: 8px;
}

/* Адаптивность */
@media (max-width: 600px) {
    .server-pagination-container {
        padding: 1rem 0.5rem;
    }
    
    .MuiTableCell-root {
        padding: 8px !important;
    }
    
    .info-cards .MuiCard-root {
        margin-bottom: 0.5rem;
    }
    
    .pagination-controls {
        flex-direction: column;
        align-items: stretch;
    }
    
    .pagination-controls > div {
        justify-content: center;
    }
}

@media (prefers-color-scheme: dark) {
    .pagination-controls {
        background-color: #2d2d2d;
    }
    
    .user-row:hover {
        background-color: rgba(144, 202, 249, 0.08) !important;
    }
}
```

## 5. Обновление стандартной страницы Users с клиентской пагинацией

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
    Edit as EditIcon,
    Delete as DeleteIcon,
    Add as AddIcon,
    Storage as StorageIcon
} from '@mui/icons-material';
import Link from 'next/link';
import { usersService } from '@/services/users.service';
import { messageService } from '@/services/message.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import { useSort } from '@/hooks/useSort';
import { usePagination } from '@/hooks/usePagination';
import { useSearch } from '@/hooks/useSearch';
import AddUserDialog from '@/components/AddUserDialog';
import ConfirmDialog from '@/components/ConfirmDialog';
import User from '@/models/user.entity';
import './users.css';

const UsersContent: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(false);
    const [error, setError] = useState<string | null>(null);
    const [refreshKey, setRefreshKey] = useState(0);
    const { currentUser } = useAuth();
    const router = useRouter();

    // Состояния для диалогов
    const [addDialogOpen, setAddDialogOpen] = useState(false);
    const [deleteDialogOpen, setDeleteDialogOpen] = useState(false);
    const [userToDelete, setUserToDelete] = useState<User | null>(null);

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

    // Пагинация (клиентская)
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

    // CRUD операции
    const handleAddUser = async (newUser: Partial<User>) => {
        try {
            setAddDialogOpen(false);
            
            await usersService.create(newUser as User);
            messageService.message('Пользователь успешно создан', 3000, '#3F51B5');
            
            // Перезагружаем список
            setRefreshKey(prev => prev + 1);
        } catch (err: any) {
            console.error('Error creating user:', err);
            
            const errors = err.response?.data?.errors;
            if (errors) {
                Object.values(errors).forEach((err: any) => {
                    messageService.error(err[0]);
                });
            } else {
                messageService.error(err.response?.data?.message || 'Ошибка при создании пользователя');
            }
        }
    };

    const handleDeleteClick = (user: User) => {
        setUserToDelete(user);
        setDeleteDialogOpen(true);
    };

    const handleDeleteConfirm = async () => {
        if (!userToDelete) return;

        try {
            setDeleteDialogOpen(false);
            console.log(`Удаление пользователя: ${userToDelete.login}`);
            
            await usersService.del(userToDelete.id);
            messageService.message(`Пользователь ${userToDelete.login} удален`, 3000, '#3F51B5');
            
            // Перезагружаем список
            setRefreshKey(prev => prev + 1);
        } catch (err: any) {
            console.error('Error deleting user:', err);
            messageService.error(err.response?.data?.message || 'Ошибка при удалении пользователя');
        } finally {
            setUserToDelete(null);
        }
    };

    const handleDeleteCancel = () => {
        setDeleteDialogOpen(false);
        setUserToDelete(null);
    };

    const handleViewProfile = (userId: number) => {
        router.push(`/users/${userId}`);
    };

    const handleEditUser = (userId: number) => {
        router.push(`/edit/${userId}`);
    };

    const handleRefresh = () => {
        setRefreshKey(prev => prev + 1);
    };

    const getSortLabel = (column: keyof User) => {
        return sortConfig.key === column ? sortConfig.direction : undefined;
    };

    return (
        <Container maxWidth="lg" className="users-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
                <Typography variant="h4" component="h1">
                    Клиентская пагинация
                </Typography>
                <Box display="flex" gap={2}>
                    <Button
                        variant="contained"
                        color="success"
                        startIcon={<AddIcon />}
                        onClick={() => setAddDialogOpen(true)}
                        disabled={loading}
                    >
                        Создать
                    </Button>
                    <Button
                        variant="contained"
                        color="primary"
                        startIcon={<RefreshIcon />}
                        onClick={handleRefresh}
                        disabled={loading}
                    >
                        Обновить
                    </Button>
                    <Button
                        variant="outlined"
                        color="secondary"
                        startIcon={<StorageIcon />}
                        component={Link}
                        href="/users/server-pagination"
                    >
                        Серверная пагинация
                    </Button>
                </Box>
            </Box>

            {/* Статистика */}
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
                                    <TableRow key={user.id} className="user-row">
                                        <TableCell>{user.id}</TableCell>
                                        <TableCell>{user.name || '-'}</TableCell>
                                        <TableCell>{user.login}</TableCell>
                                        <TableCell align="center">
                                            <Box display="flex" gap={1} justifyContent="center">
                                                <Tooltip title="Просмотреть профиль">
                                                    <IconButton
                                                        color="info"
                                                        size="small"
                                                        onClick={() => handleViewProfile(user.id)}
                                                    >
                                                        <VisibilityIcon />
                                                    </IconButton>
                                                </Tooltip>
                                                
                                                {currentUser?.id === user.id && (
                                                    <Tooltip title="Редактировать">
                                                        <IconButton
                                                            color="primary"
                                                            size="small"
                                                            onClick={() => handleEditUser(user.id)}
                                                        >
                                                            <EditIcon />
                                                        </IconButton>
                                                    </Tooltip>
                                                )}
                                                
                                                {currentUser?.id !== user.id && (
                                                    <Tooltip title="Удалить">
                                                        <IconButton
                                                            color="error"
                                                            size="small"
                                                            onClick={() => handleDeleteClick(user)}
                                                        >
                                                            <DeleteIcon />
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

            {/* Диалог добавления пользователя */}
            <AddUserDialog
                open={addDialogOpen}
                onClose={() => setAddDialogOpen(false)}
                onSave={handleAddUser}
            />

            {/* Диалог подтверждения удаления */}
            <ConfirmDialog
                open={deleteDialogOpen}
                title="Подтверждение удаления"
                message={`Вы действительно хотите удалить пользователя ${userToDelete?.login}? Это действие нельзя отменить.`}
                confirmText="Удалить"
                cancelText="Отмена"
                onConfirm={handleDeleteConfirm}
                onCancel={handleDeleteCancel}
                severity="error"
            />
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

## 6. Обновление страницы Home с информацией о типах пагинации

**src/app/home/page.tsx:**
```tsx
'use client';

import React from 'react';
import Link from 'next/link';
import { Container, Typography, Box, Paper, Button, Avatar, Chip, Divider, Grid, Card, CardContent } from '@mui/material';
import { useAuth } from '@/contexts/AuthContext';
import { 
    Person as PersonIcon, 
    TableChart as TableIcon,
    Storage as StorageIcon,
    Cloud as CloudIcon,
    Add as AddIcon,
    Edit as EditIcon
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

                        <Divider sx={{ my: 3 }} />

                        <Typography variant="h5" gutterBottom align="center">
                            Типы пагинации
                        </Typography>

                        <Grid container spacing={3} mt={2}>
                            <Grid item xs={12} md={6}>
                                <Card className="pagination-card">
                                    <CardContent>
                                        <Box display="flex" alignItems="center" gap={2} mb={2}>
                                            <StorageIcon color="primary" fontSize="large" />
                                            <Typography variant="h6">
                                                Клиентская пагинация
                                            </Typography>
                                        </Box>
                                        <Typography variant="body2" color="textSecondary" paragraph>
                                            Все данные загружаются с сервера один раз. 
                                            Сортировка, поиск и пагинация выполняются на клиенте.
                                        </Typography>
                                        <Typography variant="body2" component="ul" sx={{ pl: 2, mb: 2 }}>
                                            <li>✓ Быстрая навигация после загрузки</li>
                                            <li>✓ Мгновенная сортировка и фильтрация</li>
                                            <li>✗ Не подходит для больших объемов данных</li>
                                            <li>✗ Долгая первоначальная загрузка</li>
                                        </Typography>
                                        <Button
                                            fullWidth
                                            variant="contained"
                                            color="primary"
                                            startIcon={<TableIcon />}
                                            component={Link}
                                            href="/users"
                                        >
                                            Перейти
                                        </Button>
                                    </CardContent>
                                </Card>
                            </Grid>
                            
                            <Grid item xs={12} md={6}>
                                <Card className="pagination-card">
                                    <CardContent>
                                        <Box display="flex" alignItems="center" gap={2} mb={2}>
                                            <CloudIcon color="secondary" fontSize="large" />
                                            <Typography variant="h6">
                                                Серверная пагинация
                                            </Typography>
                                        </Box>
                                        <Typography variant="body2" color="textSecondary" paragraph>
                                            Данные загружаются постранично с сервера. 
                                            Каждая страница запрашивается отдельно.
                                        </Typography>
                                        <Typography variant="body2" component="ul" sx={{ pl: 2, mb: 2 }}>
                                            <li>✓ Подходит для больших объемов данных</li>
                                            <li>✓ Быстрая первоначальная загрузка</li>
                                            <li>✗ Задержка при переходе между страницами</li>
                                            <li>✗ Локальный поиск только по текущей странице</li>
                                        </Typography>
                                        <Button
                                            fullWidth
                                            variant="contained"
                                            color="secondary"
                                            startIcon={<StorageIcon />}
                                            component={Link}
                                            href="/users/server-pagination"
                                        >
                                            Перейти
                                        </Button>
                                    </CardContent>
                                </Card>
                            </Grid>
                        </Grid>

                        <Box mt={4} display="flex" gap={2} justifyContent="center" flexWrap="wrap">
                            <Button
                                variant="outlined"
                                color="primary"
                                startIcon={<PersonIcon />}
                                component={Link}
                                href={`/users/${currentUser.id}`}
                            >
                                Мой профиль
                            </Button>
                            <Button
                                variant="outlined"
                                color="success"
                                startIcon={<AddIcon />}
                                component={Link}
                                href="/users?action=create"
                            >
                                Создать пользователя
                            </Button>
                            <Button
                                variant="outlined"
                                color="info"
                                startIcon={<EditIcon />}
                                component={Link}
                                href={`/edit/${currentUser.id}`}
                            >
                                Редактировать профиль
                            </Button>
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

**src/app/home/home.css:**
```css
.home-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: calc(100vh - 64px);
    padding: 2rem;
}

.home-paper {
    padding: 3rem;
    text-align: center;
    max-width: 1000px;
    width: 100%;
}

.pagination-card {
    height: 100%;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.pagination-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.pagination-card ul {
    text-align: left;
    color: #666;
}

.pagination-card ul li {
    margin-bottom: 0.25rem;
}

@media (max-width: 600px) {
    .home-paper {
        padding: 1.5rem;
    }
    
    .home-paper h1 {
        font-size: 2rem;
    }
}
```

## Тестирование функциональности

1. **Клиентская пагинация**:
   - Все данные загружаются сразу
   - Быстрая сортировка и поиск
   - Подходит для небольших объемов данных

2. **Серверная пагинация**:
   - Данные загружаются постранично
   - Информационные карточки показывают статистику
   - Навигация с кнопками первой/последней страницы
   - Автоматический сброс на первую страницу при изменении размера страницы

3. **CRUD с серверной пагинацией**:
   - При создании/удалении пользователя данные перезагружаются
   - Текущая страница обновляется с новыми данными

4. **Сравнение подходов**:
   - Главная страница показывает оба подхода с пояснениями
   - Можно переключаться между ними для сравнения

## Сравнение Angular vs Next.js подходов для серверной пагинации

| Angular | Next.js |
|---------|---------|
| `HttpParams` для query параметров | `URLSearchParams` |
| `signal<number>(5)` для состояния | `useState(5)` + кастомный хук |
| `(page)="onPageChange($event)"` | `handleChangePage` обработчик |
| `[pageIndex]="pageNumber() - 1"` | `page={pageNumber - 1}` |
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

Эта реализация полностью воспроизводит функциональность Angular на Next.js с:
- Серверной пагинацией через API параметры
- Корректной синхронизацией индексов страниц
- Перезагрузкой данных после CRUD операций
- Информационными карточками со статистикой
- Двумя подходами к пагинации для сравнения