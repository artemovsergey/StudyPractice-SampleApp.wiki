В React для реализации серверной пагинации мы будем использовать:
- **Axios** для запросов с параметрами
- **Состояние** для хранения параметров пагинации
- **Material UI TablePagination** для управления страницами

## 1. Обновление сервиса Users для поддержки серверной пагинации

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
    async getAll(): Promise<User[]> {
        const response = await api.get<User[]>('/Users');
        return response.data;
    }

    async getAllWithPagination(pageSize: number, pageNumber: number): Promise<PaginatedResult<User>> {
        const params = new URLSearchParams();
        params.append('PageSize', pageSize.toString());
        params.append('PageNumber', pageNumber.toString());

        const response = await api.get<PaginatedResult<User>>(`/Users/option?${params.toString()}`);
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

## 2. Обновление компонента Users с серверной пагинацией

**src/pages/Users.tsx:**
```tsx
import React, { useEffect, useState, useCallback } from 'react';
import {
    Table,
    TableBody,
    TableCell,
    TableContainer,
    TableHead,
    TableRow,
    Paper,
    Typography,
    Alert,
    Box,
    Button,
    Chip,
    TableSortLabel,
    TablePagination,
    TextField,
    InputAdornment,
    IconButton,
    Tooltip,
    Dialog,
    DialogTitle,
    DialogContent,
    DialogContentText,
    DialogActions,
    LinearProgress
} from '@mui/material';
import {
    Refresh as RefreshIcon,
    Search as SearchIcon,
    Close as CloseIcon,
    Add as AddIcon,
    Delete as DeleteIcon,
    Edit as EditIcon
} from '@mui/icons-material';
import { usersService, PaginatedResult } from '../services/users.service';
import { messageService } from '../services/message.service';
import User from '../models/user.entity';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate, useLocation } from 'react-router-dom';
import AddUserDialog from '../components/AddUserDialog';
import './Users.css';

type Order = 'asc' | 'desc';

interface SortState {
    column: keyof User | null;
    direction: Order;
}

const Users: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState<string | null>(null);
    
    // Параметры пагинации (в API нумерация с 1)
    const [pageNumber, setPageNumber] = useState(1);
    const [pageSize, setPageSize] = useState(5);
    const [totalItems, setTotalItems] = useState(0);
    
    // Состояния для сортировки
    const [sortState, setSortState] = useState<SortState>({
        column: null,
        direction: 'asc'
    });
    
    // Состояние для поиска (клиентский поиск по загруженной странице)
    const [searchText, setSearchText] = useState('');
    const [filteredUsers, setFilteredUsers] = useState<User[]>([]);
    
    // Состояния для диалогов
    const [addDialogOpen, setAddDialogOpen] = useState(false);
    const [deleteDialogOpen, setDeleteDialogOpen] = useState(false);
    const [userToDelete, setUserToDelete] = useState<User | null>(null);
    
    const { currentUser } = useAuth();
    const navigate = useNavigate();
    const location = useLocation();

    // Загрузка данных с сервера с параметрами пагинации
    const loadData = useCallback(async () => {
        if (!currentUser) return;

        try {
            setLoading(true);
            setError(null);
            
            console.log(`Загрузка страницы ${pageNumber}, размер ${pageSize}`);
            const result = await usersService.getAllWithPagination(pageSize, pageNumber);
            
            console.log('Получены данные:', result);
            setUsers(result.data);
            setFilteredUsers(result.data); // Инициализируем отфильтрованные данные
            setTotalItems(result.count);
            
        } catch (err: any) {
            console.error('Ошибка загрузки:', err);
            if (err.response?.status === 401) {
                setError('Сессия истекла. Пожалуйста, войдите в систему заново.');
                setTimeout(() => {
                    navigate('/auth', { state: { from: location } });
                }, 2000);
            } else {
                setError('Не удалось загрузить пользователей');
            }
        } finally {
            setLoading(false);
        }
    }, [currentUser, pageNumber, pageSize, navigate, location]);

    useEffect(() => {
        if (!currentUser) {
            navigate('/auth', { state: { from: location } });
            return;
        }
        loadData();
    }, [currentUser, navigate, location, pageNumber, pageSize, loadData]);

    // Обработчик изменения страницы
    const handlePageChange = (event: unknown, newPage: number) => {
        // Material UI пагинация с 0, API с 1
        setPageNumber(newPage + 1);
    };

    const handleChangeRowsPerPage = (event: React.ChangeEvent<HTMLInputElement>) => {
        const newSize = parseInt(event.target.value, 10);
        setPageSize(newSize);
        setPageNumber(1); // Сбрасываем на первую страницу
    };

    // Локальная сортировка для текущей страницы
    const sortUsers = (usersToSort: User[], column: keyof User | null, direction: Order) => {
        if (!column) return usersToSort;
        
        return [...usersToSort].sort((a, b) => {
            const aValue = a[column]?.toString() || '';
            const bValue = b[column]?.toString() || '';
            
            if (direction === 'asc') {
                return aValue.localeCompare(bValue);
            } else {
                return bValue.localeCompare(aValue);
            }
        });
    };

    // Локальный поиск по текущей странице
    const filterUsers = (usersToFilter: User[], search: string) => {
        if (!search.trim()) return usersToFilter;
        
        return usersToFilter.filter(user => 
            user.login.toLowerCase().includes(search.toLowerCase()) ||
            (user.name && user.name.toLowerCase().includes(search.toLowerCase()))
        );
    };

    const handleSort = (column: keyof User) => {
        const isAsc = sortState.column === column && sortState.direction === 'asc';
        const newDirection = isAsc ? 'desc' : 'asc';
        
        setSortState({
            column,
            direction: newDirection
        });
        
        // Применяем сортировку к текущим данным
        const sorted = sortUsers(users, column, newDirection);
        setUsers(sorted);
        
        // Также применяем к отфильтрованным
        const filteredSorted = sortUsers(filteredUsers, column, newDirection);
        setFilteredUsers(filteredSorted);
    };

    const handleSearch = (event: React.ChangeEvent<HTMLInputElement>) => {
        const searchValue = event.target.value;
        setSearchText(searchValue);
        
        const filtered = filterUsers(users, searchValue);
        const sorted = sortUsers(filtered, sortState.column, sortState.direction);
        setFilteredUsers(sorted);
    };

    const handleClearSearch = () => {
        setSearchText('');
        const sorted = sortUsers(users, sortState.column, sortState.direction);
        setFilteredUsers(sorted);
    };

    // CRUD операции с перезагрузкой данных
    const handleAddUser = async (newUser: Partial<User>) => {
        try {
            setAddDialogOpen(false);
            
            await usersService.create(newUser as User);
            messageService.message('Пользователь успешно создан', 3000, '#3F51B5');
            
            // Перезагружаем текущую страницу
            await loadData();
        } catch (err: any) {
            console.error('Error creating user:', err);
            messageService.error(err.response?.data?.message || 'Ошибка при создании пользователя');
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
            await loadData();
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

    const handleEditClick = (userId: number) => {
        navigate(`/edit/${userId}`);
    };

    const handleRefresh = () => {
        loadData();
    };

    if (!currentUser) {
        return null;
    }

    return (
        <div className="users-container">
            {/* Индикатор загрузки */}
            {loading && <LinearProgress className="loading-bar" />}

            <Box display="flex" justifyContent="space-between" alignItems="center" mb={2}>
                <Typography variant="h4" component="h1">
                    Пользователи: {filteredUsers.length} из {totalItems}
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
                </Box>
            </Box>

            <Box className="search-container">
                <TextField
                    fullWidth
                    variant="outlined"
                    placeholder="Поиск по логину или имени на текущей странице..."
                    value={searchText}
                    onChange={handleSearch}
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
                                    onClick={handleClearSearch}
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
            
            {!loading && filteredUsers.length === 0 && !error ? (
                <Alert severity="warning">
                    {totalItems === 0 
                        ? 'Сервер API не активен или нет пользователей'
                        : 'Пользователи не найдены на текущей странице'}
                </Alert>
            ) : (
                <>
                    <TableContainer component={Paper} elevation={3}>
                        <Table>
                            <TableHead>
                                <TableRow>
                                    <TableCell sortDirection={sortState.column === 'id' ? sortState.direction : false}>
                                        <TableSortLabel
                                            active={sortState.column === 'id'}
                                            direction={sortState.column === 'id' ? sortState.direction : 'asc'}
                                            onClick={() => handleSort('id')}
                                        >
                                            ID
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell sortDirection={sortState.column === 'name' ? sortState.direction : false}>
                                        <TableSortLabel
                                            active={sortState.column === 'name'}
                                            direction={sortState.column === 'name' ? sortState.direction : 'asc'}
                                            onClick={() => handleSort('name')}
                                        >
                                            Имя
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell sortDirection={sortState.column === 'login' ? sortState.direction : false}>
                                        <TableSortLabel
                                            active={sortState.column === 'login'}
                                            direction={sortState.column === 'login' ? sortState.direction : 'asc'}
                                            onClick={() => handleSort('login')}
                                        >
                                            Логин
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell align="center">Действия</TableCell>
                                </TableRow>
                            </TableHead>
                            <TableBody>
                                {filteredUsers.map((user) => (
                                    <TableRow key={user.id}>
                                        <TableCell>{user.id}</TableCell>
                                        <TableCell>{user.name || '-'}</TableCell>
                                        <TableCell>{user.login || '-'}</TableCell>
                                        <TableCell align="center">
                                            <Box display="flex" gap={1} justifyContent="center">
                                                <Tooltip title="Редактировать">
                                                    <IconButton
                                                        color="primary"
                                                        size="small"
                                                        onClick={() => handleEditClick(user.id)}
                                                        disabled={loading}
                                                    >
                                                        <EditIcon />
                                                    </IconButton>
                                                </Tooltip>
                                                <Tooltip title="Удалить">
                                                    <IconButton
                                                        color="error"
                                                        size="small"
                                                        onClick={() => handleDeleteClick(user)}
                                                        disabled={loading}
                                                    >
                                                        <DeleteIcon />
                                                    </IconButton>
                                                </Tooltip>
                                            </Box>
                                        </TableCell>
                                    </TableRow>
                                ))}
                            </TableBody>
                        </Table>
                    </TableContainer>

                    {/* Пагинация */}
                    <TablePagination
                        rowsPerPageOptions={[5, 10, 25, 50]}
                        component="div"
                        count={totalItems}
                        rowsPerPage={pageSize}
                        page={pageNumber - 1} // Material UI с 0, API с 1
                        onPageChange={handlePageChange}
                        onRowsPerPageChange={handleChangeRowsPerPage}
                        labelRowsPerPage="Строк на странице:"
                        labelDisplayedRows={({ from, to, count }) => 
                            `${from}-${to} из ${count !== -1 ? count : `больше чем ${to}`}`}
                        showFirstButton
                        showLastButton
                        disabled={loading}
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
            <Dialog
                open={deleteDialogOpen}
                onClose={handleDeleteCancel}
                aria-labelledby="delete-dialog-title"
            >
                <DialogTitle id="delete-dialog-title">
                    Подтверждение удаления
                </DialogTitle>
                <DialogContent>
                    <DialogContentText>
                        Вы действительно хотите удалить пользователя {userToDelete?.login}?
                        Это действие нельзя отменить.
                    </DialogContentText>
                </DialogContent>
                <DialogActions>
                    <Button onClick={handleDeleteCancel} color="primary">
                        Отмена
                    </Button>
                    <Button onClick={handleDeleteConfirm} color="error" autoFocus>
                        Удалить
                    </Button>
                </DialogActions>
            </Dialog>
        </div>
    );
};

export default Users;
```

## 3. Обновление сервиса уведомлений с поддержкой кастомизации цвета

**src/services/message.service.ts:**
```typescript
import toast from 'react-hot-toast';

class MessageService {
    message(text: string, duration: number = 3000, backgroundColor?: string) {
        toast.success(text, { 
            duration,
            style: backgroundColor ? {
                background: backgroundColor,
                color: '#fff',
            } : undefined
        });
    }

    error(text: string, duration: number = 3000) {
        toast.error(text, { duration });
    }

    info(text: string, duration: number = 3000) {
        toast(text, { duration });
    }

    warning(text: string, duration: number = 3000) {
        toast(text, {
            duration,
            icon: '⚠️',
            style: {
                background: '#fff3e0',
                color: '#e65100',
            },
        });
    }
}

export const messageService = new MessageService();
```

## 4. Обновление стилей для компонента Users

**src/pages/Users.css:**
```css
.users-container {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 1rem;
    margin: 1rem;
    padding: 1rem;
    min-width: 0;
    position: relative;
}

.loading-bar {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    z-index: 1000;
}

.search-container {
    margin-bottom: 1rem;
}

.search-input {
    width: 100%;
}

.MuiTableRow-root:hover {
    background-color: rgba(63, 81, 181, 0.04);
    transition: background-color 0.2s ease;
}

.MuiTableSortLabel-active {
    color: #3f51b5 !important;
    font-weight: bold !important;
}

/* Стили для пагинации */
.MuiTablePagination-root {
    margin-top: 1rem;
    background-color: #f5f5f5;
    border-radius: 4px;
}

/* Адаптивность */
@media (max-width: 600px) {
    .users-container {
        margin: 0.5rem;
        padding: 0.5rem;
    }
    
    .MuiTableCell-root {
        padding: 8px !important;
    }
}
```

## 5. Альтернативный вариант с кастомным хуком для пагинации

**src/hooks/useServerPagination.ts:**
```tsx
import { useState, useCallback } from 'react';
import { usersService, PaginatedResult } from '../services/users.service';
import User from '../models/user.entity';

interface UseServerPaginationProps {
    initialPageSize?: number;
    initialPageNumber?: number;
}

export const useServerPagination = (props?: UseServerPaginationProps) => {
    const [pageNumber, setPageNumber] = useState(props?.initialPageNumber || 1);
    const [pageSize, setPageSize] = useState(props?.initialPageSize || 5);
    const [totalItems, setTotalItems] = useState(0);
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
            
            return result;
        } catch (err: any) {
            setError(err.message || 'Ошибка загрузки данных');
            throw err;
        } finally {
            setLoading(false);
        }
    }, [pageNumber, pageSize]);

    const goToPage = (newPage: number) => {
        setPageNumber(newPage);
    };

    const changePageSize = (newSize: number) => {
        setPageSize(newSize);
        setPageNumber(1); // Сбрасываем на первую страницу
    };

    const refresh = () => {
        return loadPage();
    };

    return {
        // Данные
        data,
        totalItems,
        loading,
        error,
        
        // Параметры пагинации
        pageNumber,
        pageSize,
        
        // Методы
        loadPage,
        goToPage,
        changePageSize,
        refresh,
        
        // Сеттеры
        setPageNumber,
        setPageSize,
    };
};
```

## Тестирование функциональности

1. **Серверная пагинация**:
   - При загрузке страницы отправляется запрос с параметрами `PageSize=5&PageNumber=1`
   - При изменении страницы отправляется новый запрос
   - Общее количество элементов отображается корректно

2. **CRUD с перезагрузкой**:
   - При создании/удалении пользователя данные перезагружаются
   - Отображаются уведомления с синим фоном (#3F51B5)

3. **Локальные операции**:
   - Поиск работает по текущей загруженной странице
   - Сортировка применяется к данным на текущей странице

## Настройка цвета уведомлений (задание)

Для изменения цвета уведомлений на #3F51B5, мы уже добавили параметр `backgroundColor` в метод `message()` сервиса `messageService`.

Пример использования:
```typescript
messageService.message('Пользователь успешно создан', 3000, '#3F51B5');
```

## Сравнение Angular vs React подходов

| Angular | React |
|---------|-------|
| `HttpParams` для query параметров | `URLSearchParams` |
| `signal<number>(5)` для состояния | `useState(5)` |
| `(page)="onPageChange($event)"` | `onPageChange` обработчик |
| `[pageIndex]="pageNumber() - 1"` | `page={pageNumber - 1}` |
| `MatSnackBar` с кастомизацией | `react-hot-toast` с кастомными стилями |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint15
git switch -c sprint15

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint15: Серверная пагинация"

# Переключение на master
git switch master

# Ребейз sprint15 в master
git rebase sprint15
```

Эта реализация полностью повторяет функциональность Angular с:
- Серверной пагинацией через API параметры
- Корректной синхронизацией индексов страниц (Material UI с 0, API с 1)
- Перезагрузкой данных после CRUD операций
- Кастомизированными уведомлениями с цветом #3F51B5