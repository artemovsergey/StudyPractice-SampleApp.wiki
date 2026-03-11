# Sprint 10 на React (Серверная пагинация)

Реализуем серверную пагинацию для эффективной работы с большими объемами данных.

## 1. Обновляем типы (src/types.ts)

```typescript
export type User = {
  id: number;
  name: string;
  login: string;
  token?: string;
};

export type PaginatedResponse<T> = {
  data: T[];
  count: number;
  pageNumber: number;
  pageSize: number;
  totalPages: number;
};

export type PaginationParams = {
  pageNumber: number;
  pageSize: number;
};
```

## 2. Обновляем API для пользователей с серверной пагинацией (src/api/users.ts)

```typescript
import { apiClient } from './client';
import { User, PaginatedResponse, PaginationParams } from '../types';

export const getUsers = async (): Promise<User[]> => {
  const response = await apiClient.get<User[]>('/Users');
  return response.data;
};

export const getUsersPaginated = async (
  params: PaginationParams
): Promise<PaginatedResponse<User>> => {
  const { data } = await apiClient.get<PaginatedResponse<User>>('/Users/option', {
    params: {
      PageSize: params.pageSize,
      PageNumber: params.pageNumber,
    },
  });
  return data;
};

export const getUserById = async (id: number): Promise<User> => {
  const response = await apiClient.get<User>(`/Users/${id}`);
  return response.data;
};

export const createUser = async (user: Partial<User>) => {
  const response = await apiClient.post('/Users', user);
  return response.data;
};

export const updateUser = async (id: number, user: Partial<User>) => {
  const response = await apiClient.put(`/Users/${id}`, user);
  return response.data;
};

export const deleteUser = async (id: number) => {
  const response = await apiClient.delete(`/Users/${id}`);
  return response.data;
};
```

## 3. Создаем хук для серверной пагинации (src/hooks/useServerPagination.ts)

```typescript
import { useState, useCallback, useEffect } from 'react';
import { getUsersPaginated } from '../api/users';
import { User, PaginatedResponse } from '../types';
import { useLoading } from '../contexts/LoadingContext';

type UseServerPaginationProps = {
  initialPageSize?: number;
  initialPageNumber?: number;
  autoLoad?: boolean;
};

export const useServerPagination = ({
  initialPageSize = 5,
  initialPageNumber = 1,
  autoLoad = true,
}: UseServerPaginationProps = {}) => {
  const [data, setData] = useState<User[]>([]);
  const [totalCount, setTotalCount] = useState(0);
  const [totalPages, setTotalPages] = useState(0);
  const [pageNumber, setPageNumber] = useState(initialPageNumber);
  const [pageSize, setPageSize] = useState(initialPageSize);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const { withLoading } = useLoading();

  const loadPage = useCallback(async () => {
    try {
      setError(null);
      const response = await withLoading(
        getUsersPaginated({ pageNumber, pageSize })
      ) as PaginatedResponse<User>;
      
      setData(response.data);
      setTotalCount(response.count);
      setTotalPages(response.totalPages);
      return response;
    } catch (err) {
      setError('Не удалось загрузить пользователей');
      console.error(err);
      throw err;
    }
  }, [pageNumber, pageSize, withLoading]);

  useEffect(() => {
    if (autoLoad) {
      loadPage();
    }
  }, [pageNumber, pageSize, autoLoad, loadPage]);

  const goToPage = useCallback((page: number) => {
    setPageNumber(Math.max(1, Math.min(page, totalPages)));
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

  return {
    // Данные
    data,
    totalCount,
    totalPages,
    loading,
    error,
    
    // Параметры
    pageNumber,
    pageSize,
    
    // Методы
    loadPage,
    goToPage,
    nextPage,
    prevPage,
    changePageSize,
    refresh,
    
    // Вспомогательные значения
    hasNextPage: pageNumber < totalPages,
    hasPrevPage: pageNumber > 1,
    isFirstPage: pageNumber === 1,
    isLastPage: pageNumber === totalPages,
    from: (pageNumber - 1) * pageSize + 1,
    to: Math.min(pageNumber * pageSize, totalCount),
  };
};
```

## 4. Создаем компонент ServerPaginationControls (src/components/ServerPaginationControls.tsx)

```typescript
import React from 'react';
import {
  Box,
  IconButton,
  Typography,
  Select,
  MenuItem,
  FormControl,
  InputLabel,
  Paper,
  Tooltip,
} from '@mui/material';
import {
  ChevronLeft,
  ChevronRight,
  ChevronsLeft,
  ChevronsRight,
} from 'lucide-react';

type ServerPaginationControlsProps = {
  pageNumber: number;
  totalPages: number;
  pageSize: number;
  pageSizeOptions?: number[];
  totalCount: number;
  from: number;
  to: number;
  loading?: boolean;
  onPageChange: (page: number) => void;
  onPageSizeChange: (pageSize: number) => void;
  hasNextPage: boolean;
  hasPrevPage: boolean;
};

export const ServerPaginationControls = ({
  pageNumber,
  totalPages,
  pageSize,
  pageSizeOptions = [5, 10, 25, 50],
  totalCount,
  from,
  to,
  loading = false,
  onPageChange,
  onPageSizeChange,
  hasNextPage,
  hasPrevPage,
}: ServerPaginationControlsProps) => {
  return (
    <Paper
      variant="outlined"
      sx={{
        mt: 2,
        p: 2,
        display: 'flex',
        alignItems: 'center',
        justifyContent: 'space-between',
        flexWrap: 'wrap',
        gap: 2,
        bgcolor: 'background.default',
      }}
    >
      {/* Информация о записях */}
      <Typography variant="body2" color="text.secondary">
        Записи {from}-{to} из {totalCount}
      </Typography>

      {/* Навигация по страницам */}
      <Box display="flex" alignItems="center" gap={1}>
        <Tooltip title="Первая страница">
          <span>
            <IconButton
              onClick={() => onPageChange(1)}
              disabled={!hasPrevPage || loading}
              size="small"
            >
              <ChevronsLeft size={20} />
            </IconButton>
          </span>
        </Tooltip>

        <Tooltip title="Предыдущая страница">
          <span>
            <IconButton
              onClick={() => onPageChange(pageNumber - 1)}
              disabled={!hasPrevPage || loading}
              size="small"
            >
              <ChevronLeft size={20} />
            </IconButton>
          </span>
        </Tooltip>

        <Typography variant="body2" sx={{ mx: 1 }}>
          Страница {pageNumber} из {totalPages}
        </Typography>

        <Tooltip title="Следующая страница">
          <span>
            <IconButton
              onClick={() => onPageChange(pageNumber + 1)}
              disabled={!hasNextPage || loading}
              size="small"
            >
              <ChevronRight size={20} />
            </IconButton>
          </span>
        </Tooltip>

        <Tooltip title="Последняя страница">
          <span>
            <IconButton
              onClick={() => onPageChange(totalPages)}
              disabled={!hasNextPage || loading}
              size="small"
            >
              <ChevronsRight size={20} />
            </IconButton>
          </span>
        </Tooltip>
      </Box>

      {/* Выбор количества записей на странице */}
      <FormControl size="small" sx={{ minWidth: 120 }}>
        <InputLabel id="page-size-label">На странице</InputLabel>
        <Select
          labelId="page-size-label"
          value={pageSize}
          label="На странице"
          onChange={(e) => onPageSizeChange(Number(e.target.value))}
          disabled={loading}
        >
          {pageSizeOptions.map((option) => (
            <MenuItem key={option} value={option}>
              {option} записей
            </MenuItem>
          ))}
        </Select>
      </FormControl>
    </Paper>
  );
};
```

## 5. Создаем компонент StatsCards (src/components/StatsCards.tsx)

```typescript
import React from 'react';
import { Grid, Paper, Typography, Box } from '@mui/material';
import { Users, Files, Activity } from 'lucide-react';

type StatsCardsProps = {
  totalCount: number;
  totalPages: number;
  currentPage: number;
  pageSize: number;
};

export const StatsCards = ({
  totalCount,
  totalPages,
  currentPage,
  pageSize,
}: StatsCardsProps) => {
  const cards = [
    {
      title: 'Всего записей',
      value: totalCount,
      icon: <Files size={24} />,
      color: '#3f51b5',
    },
    {
      title: 'Всего страниц',
      value: totalPages,
      icon: <Activity size={24} />,
      color: '#f50057',
    },
    {
      title: 'На текущей странице',
      value: Math.min(pageSize, totalCount - (currentPage - 1) * pageSize),
      icon: <Users size={24} />,
      color: '#4caf50',
    },
  ];

  return (
    <Grid container spacing={2} sx={{ mb: 3 }}>
      {cards.map((card, index) => (
        <Grid item xs={12} sm={6} md={4} key={index}>
          <Paper
            sx={{
              p: 2,
              display: 'flex',
              alignItems: 'center',
              gap: 2,
              borderLeft: `4px solid ${card.color}`,
            }}
          >
            <Box
              sx={{
                width: 48,
                height: 48,
                borderRadius: '50%',
                bgcolor: `${card.color}20`,
                display: 'flex',
                alignItems: 'center',
                justifyContent: 'center',
                color: card.color,
              }}
            >
              {card.icon}
            </Box>
            <Box>
              <Typography variant="h5" fontWeight="bold">
                {card.value}
              </Typography>
              <Typography variant="body2" color="text.secondary">
                {card.title}
              </Typography>
            </Box>
          </Paper>
        </Grid>
      ))}
    </Grid>
  );
};
```

## 6. Создаем страницу с серверной пагинацией (src/pages/UsersServerPage.tsx)

```typescript
import React, { useState, useEffect } from 'react';
import {
  Container,
  Typography,
  Box,
  Button,
  Paper,
  Chip,
  Alert,
  LinearProgress,
} from '@mui/material';
import { RefreshCw, Server, Plus } from 'lucide-react';
import { useServerPagination } from '../hooks/useServerPagination';
import { useAuth } from '../contexts/AuthContext';
import { UsersTable } from '../components/UsersTable';
import { SearchBar } from '../components/SearchBar';
import { ServerPaginationControls } from '../components/ServerPaginationControls';
import { StatsCards } from '../components/StatsCards';
import { AddUserModal } from '../components/AddUserModal';
import { ConfirmDialog } from '../components/guards/ConfirmDialog';
import { ErrorMessage } from '../components/ErrorMessage';
import { deleteUser, createUser } from '../api/users';

export const UsersServerPage = () => {
  const { token } = useAuth();
  const [searchText, setSearchText] = useState('');
  const [filteredData, setFilteredData] = useState<User[]>([]);
  const [addModalOpen, setAddModalOpen] = useState(false);
  const [deleteDialogOpen, setDeleteDialogOpen] = useState(false);
  const [userToDelete, setUserToDelete] = useState<User | null>(null);

  const {
    data,
    totalCount,
    totalPages,
    loading,
    error,
    pageNumber,
    pageSize,
    goToPage,
    changePageSize,
    refresh,
    hasNextPage,
    hasPrevPage,
    from,
    to,
  } = useServerPagination({
    initialPageSize: 5,
    initialPageNumber: 1,
    autoLoad: true,
  });

  // Локальный поиск по текущей странице
  useEffect(() => {
    if (!searchText.trim()) {
      setFilteredData(data);
    } else {
      const searchLower = searchText.toLowerCase();
      const filtered = data.filter(
        (user) =>
          user.login.toLowerCase().includes(searchLower) ||
          user.name?.toLowerCase().includes(searchLower) ||
          user.id.toString().includes(searchLower)
      );
      setFilteredData(filtered);
    }
  }, [data, searchText]);

  const handleAddUser = async (userData: {
    login: string;
    password: string;
    name?: string;
  }) => {
    await createUser(userData);
    await refresh();
  };

  const handleDeleteClick = (user: User) => {
    setUserToDelete(user);
    setDeleteDialogOpen(true);
  };

  const handleDeleteConfirm = async () => {
    if (!userToDelete) return;

    try {
      await deleteUser(userToDelete.id);
      await refresh();
      setDeleteDialogOpen(false);
      setUserToDelete(null);
    } catch (error) {
      console.error('Error deleting user:', error);
    }
  };

  const handleDeleteCancel = () => {
    setDeleteDialogOpen(false);
    setUserToDelete(null);
  };

  return (
    <Container maxWidth="lg" sx={{ py: 4 }}>
      {/* Заголовок */}
      <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
        <Box display="flex" alignItems="center" gap={2}>
          <Server size={32} color="#3f51b5" />
          <Typography variant="h4">Серверная пагинация</Typography>
          <Chip
            label={`Страница ${pageNumber} из ${totalPages}`}
            color="primary"
            size="small"
          />
        </Box>

        <Box display="flex" gap={2}>
          <Button
            variant="contained"
            color="success"
            startIcon={<Plus size={18} />}
            onClick={() => setAddModalOpen(true)}
            disabled={loading}
          >
            Создать
          </Button>
          <Button
            variant="contained"
            startIcon={<RefreshCw size={18} />}
            onClick={refresh}
            disabled={loading}
          >
            Обновить
          </Button>
        </Box>
      </Box>

      {/* Статистика */}
      <StatsCards
        totalCount={totalCount}
        totalPages={totalPages}
        currentPage={pageNumber}
        pageSize={pageSize}
      />

      {/* Индикатор загрузки */}
      {loading && <LinearProgress sx={{ mb: 2 }} />}

      {/* Поиск */}
      <Paper sx={{ p: 2, mb: 2 }}>
        <SearchBar
          value={searchText}
          onChange={setSearchText}
          placeholder="Поиск по текущей странице (ID, логин, имя)..."
          disabled={loading}
        />
        {searchText && (
          <Box display="flex" justifyContent="space-between" alignItems="center" mt={1}>
            <Typography variant="caption" color="text.secondary">
              Найдено на странице: {filteredData.length} из {data.length}
            </Typography>
            <Button size="small" onClick={() => setSearchText('')}>
              Очистить
            </Button>
          </Box>
        )}
      </Paper>

      {/* Ошибка */}
      {error && <ErrorMessage message={error} onRetry={refresh} />}

      {/* Таблица */}
      <Paper sx={{ p: 2 }}>
        <UsersTable
          users={filteredData}
          sortConfig={{ key: null, direction: 'asc' }}
          onSort={() => {}}
          onDelete={handleDeleteClick}
        />

        {filteredData.length === 0 && !loading && !error && (
          <Alert severity="info" sx={{ mt: 2 }}>
            {searchText
              ? 'Ничего не найдено на текущей странице'
              : 'Нет данных для отображения'}
          </Alert>
        )}
      </Paper>

      {/* Пагинация */}
      {totalCount > 0 && (
        <ServerPaginationControls
          pageNumber={pageNumber}
          totalPages={totalPages}
          pageSize={pageSize}
          pageSizeOptions={[5, 10, 25, 50]}
          totalCount={totalCount}
          from={from}
          to={to}
          loading={loading}
          onPageChange={goToPage}
          onPageSizeChange={changePageSize}
          hasNextPage={hasNextPage}
          hasPrevPage={hasPrevPage}
        />
      )}

      {/* Модальное окно добавления */}
      <AddUserModal
        open={addModalOpen}
        onClose={() => setAddModalOpen(false)}
        onSave={handleAddUser}
      />

      {/* Диалог подтверждения удаления */}
      <ConfirmDialog
        open={deleteDialogOpen}
        title="Подтверждение удаления"
        message={`Вы действительно хотите удалить пользователя ${userToDelete?.login}?`}
        confirmText="Удалить"
        cancelText="Отмена"
        onConfirm={handleDeleteConfirm}
        onCancel={handleDeleteCancel}
        severity="error"
      />
    </Container>
  );
};
```

## 7. Обновляем UsersTable с поддержкой удаления (src/components/UsersTable.tsx)

```typescript
import React from 'react';
import {
  Table,
  TableBody,
  TableCell,
  TableContainer,
  TableHead,
  TableRow,
  Paper,
  Typography,
  IconButton,
  Tooltip,
  Avatar,
  Box,
  Chip,
} from '@mui/material';
import { Eye, Edit2, Trash2, User as UserIcon } from 'lucide-react';
import { useNavigate } from 'react-router-dom';
import { User } from '../types';
import { useAuth } from '../contexts/AuthContext';
import { SortableTableHeader } from './SortableTableHeader';
import { SortConfig } from '../hooks/useSort';

type UsersTableProps = {
  users: User[];
  sortConfig: SortConfig<User>;
  onSort: (field: keyof User) => void;
  onDelete?: (user: User) => void;
};

export const UsersTable = ({ users, sortConfig, onSort, onDelete }: UsersTableProps) => {
  const navigate = useNavigate();
  const { user: currentUser } = useAuth();

  if (users.length === 0) {
    return (
      <Typography color="text.secondary" align="center" py={4}>
        Нет пользователей
      </Typography>
    );
  }

  return (
    <TableContainer component={Paper} variant="outlined">
      <Table>
        <TableHead>
          <TableRow>
            <TableCell>Пользователь</TableCell>
            <SortableTableHeader<User>
              field="id"
              label="ID"
              currentSort={sortConfig.key}
              direction={sortConfig.direction}
              onSort={onSort}
              width={80}
            />
            <SortableTableHeader<User>
              field="login"
              label="Логин"
              currentSort={sortConfig.key}
              direction={sortConfig.direction}
              onSort={onSort}
            />
            <TableCell align="center" width={160}>Действия</TableCell>
          </TableRow>
        </TableHead>
        <TableBody>
          {users.map((user) => (
            <TableRow key={user.id} hover>
              <TableCell>
                <Box display="flex" alignItems="center" gap={2}>
                  <Avatar
                    sx={{
                      width: 32,
                      height: 32,
                      bgcolor: currentUser?.id === user.id ? 'primary.main' : 'secondary.main',
                    }}
                  >
                    {user.login.charAt(0).toUpperCase()}
                  </Avatar>
                  <Box>
                    <Typography variant="body1">
                      {user.name || user.login}
                    </Typography>
                    {user.name && (
                      <Typography variant="caption" color="text.secondary">
                        @{user.login}
                      </Typography>
                    )}
                  </Box>
                  {currentUser?.id === user.id && (
                    <Chip
                      label="Это вы"
                      size="small"
                      color="primary"
                      variant="outlined"
                    />
                  )}
                </Box>
              </TableCell>
              <TableCell>{user.id}</TableCell>
              <TableCell>{user.login}</TableCell>
              <TableCell align="center">
                <Tooltip title="Просмотреть профиль">
                  <IconButton
                    size="small"
                    onClick={() => navigate(`/profile/${user.id}`)}
                    sx={{ mr: 1 }}
                  >
                    <Eye size={18} />
                  </IconButton>
                </Tooltip>
                
                {currentUser?.id === user.id && (
                  <Tooltip title="Редактировать">
                    <IconButton
                      size="small"
                      onClick={() => navigate(`/profile/${user.id}/edit`)}
                      sx={{ mr: 1 }}
                    >
                      <Edit2 size={18} />
                    </IconButton>
                  </Tooltip>
                )}

                {currentUser?.id !== user.id && onDelete && (
                  <Tooltip title="Удалить">
                    <IconButton
                      size="small"
                      onClick={() => onDelete(user)}
                      color="error"
                    >
                      <Trash2 size={18} />
                    </IconButton>
                  </Tooltip>
                )}
              </TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </TableContainer>
  );
};
```

## 8. Обновляем App.tsx с новым маршрутом

```typescript
// Добавить импорт
import { UsersServerPage } from './pages/UsersServerPage';

// Добавить маршрут в Routes
<Route path="/users-server" element={
  <AuthGuard>
    <UsersServerPage />
  </AuthGuard>
} />
```

## 9. Добавляем ссылку на страницу в HomePage

```typescript
// Добавить кнопку
<Button
  variant="outlined"
  startIcon={<Server size={20} />}
  onClick={() => navigate('/users-server')}
>
  Серверная пагинация
</Button>
```

## Тестирование функциональности

1. **Серверная пагинация**:
   - При загрузке страницы отправляется запрос с `pageSize=5&pageNumber=1`
   - При переключении страницы отправляется новый запрос
   - Общее количество элементов отображается корректно

2. **Статистика**:
   - Карточки показывают общее количество записей, страниц и записей на текущей странице
   - Обновляются при изменении параметров

3. **Поиск**:
   - Поиск работает только по текущей загруженной странице
   - Показывает количество найденных записей на странице

4. **CRUD операции**:
   - При создании/удалении пользователя данные перезагружаются
   - Текущая страница обновляется с новыми данными

5. **Навигация**:
   - Кнопки первой/последней страницы работают корректно
   - Можно изменить количество записей на странице

## Что получилось:

✅ **Серверная пагинация** - данные загружаются постранично
✅ **Статистика** - карточки с информацией о данных
✅ **Поиск по странице** - локальный поиск по загруженным данным
✅ **CRUD интеграция** - перезагрузка после операций
✅ **Удобная навигация** - кнопки и выбор размера страницы
✅ **Оптимизация** - загружаются только нужные данные