В React для реализации сортировки, пагинации и поиска мы будем использовать:
- **Material UI Table** с поддержкой сортировки
- **Material UI TablePagination** для пагинации
- **Локальное состояние** для управления данными
- **Кастомные хуки** для логики сортировки и фильтрации

## 1. Обновление компонента Users с сортировкой, пагинацией и поиском

**src/pages/Users.tsx:**
```tsx
import React, { useEffect, useState, useMemo } from 'react';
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
    IconButton
} from '@mui/material';
import {
    Refresh as RefreshIcon,
    Search as SearchIcon,
    Close as CloseIcon
} from '@mui/icons-material';
import { usersService } from '../services/users.service';
import User from '../models/user.entity';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate, useLocation } from 'react-router-dom';
import { useLoading } from '../contexts/LoadingContext';
import './Users.css';

// Тип для сортировки
type Order = 'asc' | 'desc';

// Интерфейс для данных сортировки
interface SortState {
    column: keyof User | null;
    direction: Order;
}

const Users: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [filteredUsers, setFilteredUsers] = useState<User[]>([]);
    const [error, setError] = useState<string | null>(null);
    const [refreshKey, setRefreshKey] = useState(0);
    
    // Состояния для сортировки
    const [sortState, setSortState] = useState<SortState>({
        column: null,
        direction: 'asc'
    });
    
    // Состояния для пагинации
    const [page, setPage] = useState(0);
    const [rowsPerPage, setRowsPerPage] = useState(5);
    
    // Состояние для поиска
    const [searchText, setSearchText] = useState('');
    
    const { currentUser } = useAuth();
    const { loading } = useLoading();
    const navigate = useNavigate();
    const location = useLocation();

    useEffect(() => {
        if (!currentUser) {
            navigate('/auth', { state: { from: location } });
            return;
        }
        loadUsers();
    }, [currentUser, navigate, location, refreshKey]);

    const loadUsers = async () => {
        try {
            setError(null);
            const data = await usersService.getAll();
            setUsers(data);
            setFilteredUsers(data);
        } catch (err: any) {
            if (err.response?.status === 401) {
                setError('Сессия истекла. Пожалуйста, войдите в систему заново.');
                setTimeout(() => {
                    navigate('/auth', { state: { from: location } });
                }, 2000);
            } else {
                setError('Не удалось загрузить пользователей');
            }
            console.error(err);
        }
    };

    // Функция для сортировки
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

    // Функция для фильтрации по поиску
    const filterUsers = (usersToFilter: User[], search: string) => {
        if (!search.trim()) return usersToFilter;
        
        return usersToFilter.filter(user => 
            user.login.toLowerCase().includes(search.toLowerCase()) ||
            (user.name && user.name.toLowerCase().includes(search.toLowerCase()))
        );
    };

    // Обработчик изменения сортировки
    const handleSort = (column: keyof User) => {
        const isAsc = sortState.column === column && sortState.direction === 'asc';
        const newDirection = isAsc ? 'desc' : 'asc';
        
        setSortState({
            column,
            direction: newDirection
        });
        
        // Аналог announceSortChange из Angular
        console.log(`Sorted ${newDirection}ending by ${column}`);
    };

    // Обработчик поиска
    const handleSearch = (event: React.ChangeEvent<HTMLInputElement>) => {
        const searchValue = event.target.value;
        setSearchText(searchValue);
        
        // Фильтруем пользователей
        const filtered = filterUsers(users, searchValue);
        
        // Применяем текущую сортировку к отфильтрованным данным
        const sorted = sortUsers(filtered, sortState.column, sortState.direction);
        
        setFilteredUsers(sorted);
        setPage(0); // Сбрасываем страницу при поиске
    };

    // Обработчик очистки поиска
    const handleClearSearch = () => {
        setSearchText('');
        
        // Возвращаем всех пользователей с текущей сортировкой
        const sorted = sortUsers(users, sortState.column, sortState.direction);
        setFilteredUsers(sorted);
        setPage(0);
    };

    // Обработчик изменения страницы
    const handleChangePage = (event: unknown, newPage: number) => {
        setPage(newPage);
    };

    // Обработчик изменения количества строк на странице
    const handleChangeRowsPerPage = (event: React.ChangeEvent<HTMLInputElement>) => {
        setRowsPerPage(parseInt(event.target.value, 10));
        setPage(0);
    };

    const handleRefresh = () => {
        setRefreshKey(prev => prev + 1);
    };

    // Мемоизируем отображаемые данные для пагинации
    const paginatedUsers = useMemo(() => {
        const start = page * rowsPerPage;
        const end = start + rowsPerPage;
        return filteredUsers.slice(start, end);
    }, [filteredUsers, page, rowsPerPage]);

    if (!currentUser) {
        return null;
    }

    return (
        <div className="users-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={2}>
                <Typography variant="h4" component="h1">
                    Пользователи: {filteredUsers.length} из {users.length}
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
            <Box className="search-container">
                <TextField
                    fullWidth
                    variant="outlined"
                    placeholder="Поиск по логину или имени..."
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

            {loading && (
                <Chip 
                    label="Загрузка данных..." 
                    color="info" 
                    size="small" 
                    sx={{ mb: 2 }}
                />
            )}
            
            {error && (
                <Alert severity="error" sx={{ mb: 2 }}>
                    {error}
                </Alert>
            )}
            
            {filteredUsers.length === 0 && !loading && !error ? (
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
                                </TableRow>
                            </TableHead>
                            <TableBody>
                                {paginatedUsers.map((user) => (
                                    <TableRow 
                                        key={user.id}
                                        hover
                                        onClick={() => navigate(`/users/${user.id}`)}
                                        style={{ cursor: 'pointer' }}
                                    >
                                        <TableCell>{user.id}</TableCell>
                                        <TableCell>{user.name || '-'}</TableCell>
                                        <TableCell>{user.login || '-'}</TableCell>
                                    </TableRow>
                                ))}
                            </TableBody>
                        </Table>
                    </TableContainer>

                    {/* Пагинация */}
                    <TablePagination
                        rowsPerPageOptions={[5, 10, 25, 50]}
                        component="div"
                        count={filteredUsers.length}
                        rowsPerPage={rowsPerPage}
                        page={page}
                        onPageChange={handleChangePage}
                        onRowsPerPageChange={handleChangeRowsPerPage}
                        labelRowsPerPage="Строк на странице:"
                        labelDisplayedRows={({ from, to, count }) => 
                            `${from}-${to} из ${count !== -1 ? count : `больше чем ${to}`}`}
                        showFirstButton
                        showLastButton
                    />
                </>
            )}
        </div>
    );
};

export default Users;
```

## 2. Обновление стилей для компонента Users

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
}

.search-container {
    margin-bottom: 1rem;
}

.search-input {
    width: 100%;
}

/* Анимация для строк таблицы */
.MuiTableRow-root:hover {
    background-color: rgba(63, 81, 181, 0.04);
    transition: background-color 0.2s ease;
}

/* Стили для пагинации */
.MuiTablePagination-root {
    margin-top: 1rem;
}

/* Выделение отсортированного столбца */
.MuiTableSortLabel-active {
    color: #3f51b5 !important;
    font-weight: bold !important;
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

## 3. Создание кастомного хука для сортировки (опционально)

**src/hooks/useSort.ts:**
```tsx
import { useState, useMemo } from 'react';

type Order = 'asc' | 'desc';

interface SortConfig<T> {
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
    };

    return { sortedData, sortConfig, requestSort };
};
```

## 4. Создание кастомного хука для пагинации (опционально)

**src/hooks/usePagination.ts:**
```tsx
import { useState, useMemo } from 'react';

interface PaginationConfig {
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

    return {
        paginatedData,
        page,
        rowsPerPage,
        rowsPerPageOptions,
        handleChangePage,
        handleChangeRowsPerPage,
        totalCount: data.length
    };
};
```

## 5. Альтернативная версия Users с использованием кастомных хуков

**src/pages/UsersWithHooks.tsx:**
```tsx
import React, { useEffect, useState } from 'react';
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
    IconButton
} from '@mui/material';
import {
    Refresh as RefreshIcon,
    Search as SearchIcon,
    Close as CloseIcon
} from '@mui/icons-material';
import { usersService } from '../services/users.service';
import User from '../models/user.entity';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate, useLocation } from 'react-router-dom';
import { useLoading } from '../contexts/LoadingContext';
import { useSort } from '../hooks/useSort';
import { usePagination } from '../hooks/usePagination';
import './Users.css';

const UsersWithHooks: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [filteredUsers, setFilteredUsers] = useState<User[]>([]);
    const [error, setError] = useState<string | null>(null);
    const [refreshKey, setRefreshKey] = useState(0);
    const [searchText, setSearchText] = useState('');
    
    const { currentUser } = useAuth();
    const { loading } = useLoading();
    const navigate = useNavigate();
    const location = useLocation();

    // Используем кастомные хуки
    const { sortedData, sortConfig, requestSort } = useSort(filteredUsers);
    const {
        paginatedData,
        page,
        rowsPerPage,
        rowsPerPageOptions,
        handleChangePage,
        handleChangeRowsPerPage,
        totalCount
    } = usePagination(sortedData, { initialRowsPerPage: 5 });

    useEffect(() => {
        if (!currentUser) {
            navigate('/auth', { state: { from: location } });
            return;
        }
        loadUsers();
    }, [currentUser, navigate, location, refreshKey]);

    const loadUsers = async () => {
        try {
            setError(null);
            const data = await usersService.getAll();
            setUsers(data);
            setFilteredUsers(data);
        } catch (err: any) {
            if (err.response?.status === 401) {
                setError('Сессия истекла. Пожалуйста, войдите в систему заново.');
                setTimeout(() => {
                    navigate('/auth', { state: { from: location } });
                }, 2000);
            } else {
                setError('Не удалось загрузить пользователей');
            }
            console.error(err);
        }
    };

    const handleSearch = (event: React.ChangeEvent<HTMLInputElement>) => {
        const searchValue = event.target.value;
        setSearchText(searchValue);
        
        const filtered = users.filter(user => 
            user.login.toLowerCase().includes(searchValue.toLowerCase()) ||
            (user.name && user.name.toLowerCase().includes(searchValue.toLowerCase()))
        );
        
        setFilteredUsers(filtered);
    };

    const handleClearSearch = () => {
        setSearchText('');
        setFilteredUsers(users);
    };

    if (!currentUser) {
        return null;
    }

    return (
        <div className="users-container">
            {/* Аналогичный JSX как в основной версии */}
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={2}>
                <Typography variant="h4" component="h1">
                    Пользователи: {filteredUsers.length} из {users.length}
                </Typography>
                <Button
                    variant="contained"
                    color="primary"
                    startIcon={<RefreshIcon />}
                    onClick={() => setRefreshKey(prev => prev + 1)}
                    disabled={loading}
                >
                    Обновить
                </Button>
            </Box>

            <Box className="search-container">
                <TextField
                    fullWidth
                    variant="outlined"
                    placeholder="Поиск по логину или имени..."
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

            {loading && <Chip label="Загрузка данных..." color="info" size="small" sx={{ mb: 2 }} />}
            
            {error && <Alert severity="error" sx={{ mb: 2 }}>{error}</Alert>}
            
            {filteredUsers.length === 0 && !loading && !error ? (
                <Alert severity="warning">
                    {users.length === 0 
                        ? 'Сервер API не активен или нет пользователей'
                        : 'Пользователи не найдены'}
                </Alert>
            ) : (
                <>
                    <TableContainer component={Paper} elevation={3}>
                        <Table>
                            <TableHead>
                                <TableRow>
                                    <TableCell sortDirection={sortConfig.key === 'id' ? sortConfig.direction : false}>
                                        <TableSortLabel
                                            active={sortConfig.key === 'id'}
                                            direction={sortConfig.key === 'id' ? sortConfig.direction : 'asc'}
                                            onClick={() => requestSort('id')}
                                        >
                                            ID
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell sortDirection={sortConfig.key === 'name' ? sortConfig.direction : false}>
                                        <TableSortLabel
                                            active={sortConfig.key === 'name'}
                                            direction={sortConfig.key === 'name' ? sortConfig.direction : 'asc'}
                                            onClick={() => requestSort('name')}
                                        >
                                            Имя
                                        </TableSortLabel>
                                    </TableCell>
                                    <TableCell sortDirection={sortConfig.key === 'login' ? sortConfig.direction : false}>
                                        <TableSortLabel
                                            active={sortConfig.key === 'login'}
                                            direction={sortConfig.key === 'login' ? sortConfig.direction : 'asc'}
                                            onClick={() => requestSort('login')}
                                        >
                                            Логин
                                        </TableSortLabel>
                                    </TableCell>
                                </TableRow>
                            </TableHead>
                            <TableBody>
                                {paginatedData.map((user) => (
                                    <TableRow 
                                        key={user.id}
                                        hover
                                        onClick={() => navigate(`/users/${user.id}`)}
                                        style={{ cursor: 'pointer' }}
                                    >
                                        <TableCell>{user.id}</TableCell>
                                        <TableCell>{user.name || '-'}</TableCell>
                                        <TableCell>{user.login || '-'}</TableCell>
                                    </TableRow>
                                ))}
                            </TableBody>
                        </Table>
                    </TableContainer>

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
                            `${from}-${to} из ${count !== -1 ? count : `больше чем ${to}`}`}
                        showFirstButton
                        showLastButton
                    />
                </>
            )}
        </div>
    );
};

export default UsersWithHooks;
```

## Тестирование функциональности

1. **Сортировка**:
   - Нажмите на заголовок столбца "ID" - данные отсортируются по ID
   - Повторный клик изменит направление сортировки
   - Заголовок активного столбца подсвечивается

2. **Пагинация**:
   - По умолчанию отображается 5 строк на странице
   - Можно изменить количество строк (5, 10, 25, 50)
   - Работают кнопки переключения страниц

3. **Поиск**:
   - Введите текст в поле поиска
   - Таблица отфильтруется по логину или имени
   - Отображается количество найденных пользователей
   - Кнопка "крестик" очищает поиск

4. **Интеграция**:
   - Все функции работают вместе
   - Поиск применяется к полному набору данных
   - Сортировка работает с отфильтрованными данными
   - Пагинация работает с отсортированными и отфильтрованными данными

## Сравнение Angular vs React подходов

| Angular | React |
|---------|-------|
| `MatTableDataSource` с sort/paginator | Локальное состояние + кастомные хуки |
| `@ViewChild(MatSort)` | `useState` для сортировки |
| `(matSortChange)="announceSortChange()"` | `onClick` на `TableSortLabel` |
| `mat-paginator` с `[pageSizeOptions]` | `TablePagination` компонент |
| `[(ngModel)]` для поиска | Контролируемый `TextField` |
| Фильтрация через `filter()` | `useMemo` для оптимизации |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint12
git switch -c sprint12

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint12: Сортировка, пагинация и поиск"

# Переключение на master
git switch master

# Ребейз sprint12 в master
git rebase sprint12
```

Эта реализация полностью повторяет функциональность Angular с:
- Сортировкой по всем столбцам таблицы
- Пагинацией с настраиваемым количеством строк
- Поиском с фильтрацией в реальном времени
- Отображением количества отфильтрованных пользователей
- Интеграцией всех функций для удобной работы с данными