В этом спринте мы добавим полноценные CRUD операции: создание, удаление и обновление пользователей.

## 1. Установка необходимых зависимостей

```bash
npm install @mui/material @emotion/react @emotion/styled @mui/icons-material react-hot-toast
```

## 2. Создание сервиса для уведомлений (MessageService)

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

## 3. Создание компонента AddUserDialog (модальное окно для добавления пользователя)

**src/components/AddUserDialog.tsx:**
```tsx
'use client';

import React, { useState } from 'react';
import {
    Dialog,
    DialogTitle,
    DialogContent,
    DialogActions,
    TextField,
    Button,
    Box,
    IconButton,
    InputAdornment,
    Alert
} from '@mui/material';
import {
    Visibility,
    VisibilityOff,
    PersonAdd
} from '@mui/icons-material';
import User from '@/models/user.entity';
import './AddUserDialog.css';

interface AddUserDialogProps {
    open: boolean;
    onClose: () => void;
    onSave: (user: Partial<User>) => void;
}

const AddUserDialog: React.FC<AddUserDialogProps> = ({ open, onClose, onSave }) => {
    const [user, setUser] = useState<Partial<User>>({
        login: '',
        password: '',
        name: ''
    });
    const [showPassword, setShowPassword] = useState(false);
    const [errors, setErrors] = useState<{ [key: string]: string }>({});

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
            onSave(user);
            // Сброс формы
            setUser({ login: '', password: '', name: '' });
            setErrors({});
        }
    };

    const handleCancel = () => {
        setUser({ login: '', password: '', name: '' });
        setErrors({});
        onClose();
    };

    const handleChange = (field: keyof User) => (
        event: React.ChangeEvent<HTMLInputElement>
    ) => {
        setUser(prev => ({ ...prev, [field]: event.target.value }));
        // Очищаем ошибку для этого поля при изменении
        if (errors[field]) {
            setErrors(prev => ({ ...prev, [field]: '' }));
        }
    };

    const isValid = user.login?.trim() && user.password?.trim() && user.password.length >= 3;

    return (
        <Dialog 
            open={open} 
            onClose={handleCancel}
            maxWidth="sm"
            fullWidth
            className="add-user-dialog"
        >
            <DialogTitle className="dialog-title">
                <Box display="flex" alignItems="center" gap={1}>
                    <PersonAdd color="primary" />
                    <Typography variant="h6">Создание пользователя</Typography>
                </Box>
            </DialogTitle>
            
            <DialogContent className="dialog-content">
                <Box className="form-container">
                    <TextField
                        fullWidth
                        label="Логин"
                        variant="outlined"
                        value={user.login}
                        onChange={handleChange('login')}
                        error={!!errors.login}
                        helperText={errors.login}
                        autoComplete="off"
                        required
                        margin="normal"
                        autoFocus
                    />

                    <TextField
                        fullWidth
                        label="Пароль"
                        type={showPassword ? 'text' : 'password'}
                        variant="outlined"
                        value={user.password}
                        onChange={handleChange('password')}
                        error={!!errors.password}
                        helperText={errors.password}
                        autoComplete="off"
                        required
                        margin="normal"
                        InputProps={{
                            endAdornment: (
                                <InputAdornment position="end">
                                    <IconButton
                                        onClick={() => setShowPassword(!showPassword)}
                                        edge="end"
                                    >
                                        {showPassword ? <VisibilityOff /> : <Visibility />}
                                    </IconButton>
                                </InputAdornment>
                            )
                        }}
                    />

                    <TextField
                        fullWidth
                        label="Имя"
                        variant="outlined"
                        value={user.name}
                        onChange={handleChange('name')}
                        autoComplete="off"
                        margin="normal"
                    />
                </Box>
            </DialogContent>

            <DialogActions className="dialog-actions">
                <Button 
                    variant="outlined" 
                    color="primary" 
                    onClick={handleCancel}
                >
                    Отмена
                </Button>
                <Button 
                    variant="contained" 
                    color="primary" 
                    onClick={handleSave}
                    disabled={!isValid}
                >
                    Создать
                </Button>
            </DialogActions>
        </Dialog>
    );
};

export default AddUserDialog;
```

**src/components/AddUserDialog.css:**
```css
.add-user-dialog .dialog-title {
    padding: 16px 24px;
    border-bottom: 1px solid rgba(0, 0, 0, 0.12);
}

.add-user-dialog .dialog-content {
    padding: 24px;
    min-width: 400px;
}

.add-user-dialog .form-container {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-top: 8px;
}

.add-user-dialog .dialog-actions {
    padding: 16px 24px;
    gap: 8px;
    border-top: 1px solid rgba(0, 0, 0, 0.12);
}

@media (max-width: 600px) {
    .add-user-dialog .dialog-content {
        min-width: 300px;
        padding: 16px;
    }
}
```

## 4. Создание компонента ConfirmDialog (диалог подтверждения удаления)

**src/components/ConfirmDialog.tsx:**
```tsx
'use client';

import React from 'react';
import {
    Dialog,
    DialogTitle,
    DialogContent,
    DialogContentText,
    DialogActions,
    Button,
    Box,
    Typography
} from '@mui/material';
import {
    Warning as WarningIcon,
    Delete as DeleteIcon
} from '@mui/icons-material';

interface ConfirmDialogProps {
    open: boolean;
    title?: string;
    message: string;
    confirmText?: string;
    cancelText?: string;
    onConfirm: () => void;
    onCancel: () => void;
    severity?: 'error' | 'warning' | 'info';
}

const ConfirmDialog: React.FC<ConfirmDialogProps> = ({
    open,
    title = 'Подтверждение',
    message,
    confirmText = 'Удалить',
    cancelText = 'Отмена',
    onConfirm,
    onCancel,
    severity = 'error'
}) => {
    const getColor = () => {
        switch (severity) {
            case 'error': return 'error';
            case 'warning': return 'warning';
            case 'info': return 'info';
            default: return 'primary';
        }
    };

    const getIcon = () => {
        switch (severity) {
            case 'error': return <DeleteIcon color="error" fontSize="large" />;
            case 'warning': return <WarningIcon color="warning" fontSize="large" />;
            default: return null;
        }
    };

    return (
        <Dialog
            open={open}
            onClose={onCancel}
            aria-labelledby="confirm-dialog-title"
            aria-describedby="confirm-dialog-description"
        >
            <DialogTitle id="confirm-dialog-title">
                <Box display="flex" alignItems="center" gap={2}>
                    {getIcon()}
                    <Typography variant="h6">{title}</Typography>
                </Box>
            </DialogTitle>
            <DialogContent>
                <DialogContentText id="confirm-dialog-description">
                    {message}
                </DialogContentText>
            </DialogContent>
            <DialogActions>
                <Button onClick={onCancel} color="primary">
                    {cancelText}
                </Button>
                <Button 
                    onClick={onConfirm} 
                    color={getColor()} 
                    variant="contained"
                    autoFocus
                >
                    {confirmText}
                </Button>
            </DialogActions>
        </Dialog>
    );
};

export default ConfirmDialog;
```

## 5. Обновление страницы Users с CRUD операциями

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
    Add as AddIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { messageService } from '@/services/message.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import { useSort, Order } from '@/hooks/useSort';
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

    // Функция для получения класса сортировки
    const getSortLabel = (column: keyof User) => {
        return sortConfig.key === column ? sortConfig.direction : undefined;
    };

    return (
        <Container maxWidth="lg" className="users-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
                <Typography variant="h4" component="h1">
                    Управление пользователями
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

                    {/* Информация о пагинации */}
                    <Box className="pagination-info" mt={2} display="flex" justifyContent="space-between" alignItems="center">
                        <Typography variant="body2" color="textSecondary">
                            Показаны записи {page * rowsPerPage + 1}-{Math.min((page + 1) * rowsPerPage, totalCount)} из {totalCount}
                        </Typography>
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

## 6. Обновление страницы Edit (редактирование пользователя)

**src/app/edit/[id]/page.tsx:**
```tsx
'use client';

import React, { useEffect, useState } from 'react';
import { useParams, useRouter } from 'next/navigation';
import {
    Container,
    Paper,
    Typography,
    TextField,
    Button,
    Box,
    CircularProgress,
    Alert,
    Card,
    CardContent,
    Avatar,
    Divider
} from '@mui/material';
import {
    Save as SaveIcon,
    ArrowBack as ArrowBackIcon,
    Person as PersonIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { messageService } from '@/services/message.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import User from '@/models/user.entity';
import './edit.css';

const EditContent: React.FC = () => {
    const { id } = useParams();
    const router = useRouter();
    const { currentUser } = useAuth();
    
    const [user, setUser] = useState<Partial<User>>({
        id: 0,
        name: '',
        login: '',
    });
    const [loading, setLoading] = useState(true);
    const [saving, setSaving] = useState(false);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        // Проверяем, что пользователь редактирует свой профиль
        if (currentUser && id && parseInt(id as string) !== currentUser.id) {
            messageService.error('Вы можете редактировать только свой профиль');
            router.push('/users');
            return;
        }

        if (id) {
            loadUser(parseInt(id as string));
        }
    }, [id, currentUser, router]);

    const loadUser = async (userId: number) => {
        try {
            setLoading(true);
            setError(null);
            console.log('Загрузка пользователя для редактирования, ID:', userId);
            const data = await usersService.get(userId);
            console.log('Получен пользователь:', data);
            setUser(data);
        } catch (err: any) {
            console.error('Ошибка загрузки пользователя:', err);
            setError('Не удалось загрузить данные пользователя');
        } finally {
            setLoading(false);
        }
    };

    const handleChange = (field: keyof User) => (
        event: React.ChangeEvent<HTMLInputElement>
    ) => {
        setUser(prev => ({ ...prev, [field]: event.target.value }));
    };

    const handleSubmit = async (event: React.FormEvent) => {
        event.preventDefault();
        
        if (!user.login?.trim() || !user.name?.trim()) {
            messageService.warning('Заполните все обязательные поля');
            return;
        }

        try {
            setSaving(true);
            await usersService.update(user as User);
            messageService.message('Профиль успешно обновлен', 3000, '#3F51B5');
            router.push(`/users/${user.id}`);
        } catch (err: any) {
            console.error('Ошибка обновления пользователя:', err);
            
            const errors = err.response?.data?.errors;
            if (errors) {
                Object.values(errors).forEach((err: any) => {
                    messageService.error(err[0]);
                });
            } else {
                messageService.error(err.response?.data?.message || 'Ошибка при обновлении профиля');
            }
        } finally {
            setSaving(false);
        }
    };

    const handleBack = () => {
        router.back();
    };

    if (loading) {
        return (
            <Container className="edit-container">
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="60vh">
                    <CircularProgress />
                </Box>
            </Container>
        );
    }

    if (error) {
        return (
            <Container className="edit-container">
                <Alert severity="error" className="edit-error">
                    {error}
                </Alert>
                <Button
                    startIcon={<ArrowBackIcon />}
                    onClick={handleBack}
                    variant="contained"
                    sx={{ mt: 2 }}
                >
                    Назад
                </Button>
            </Container>
        );
    }

    const isValid = user.login?.trim() && user.name?.trim();

    return (
        <Container maxWidth="sm" className="edit-container">
            <Button
                startIcon={<ArrowBackIcon />}
                onClick={handleBack}
                className="back-button"
                variant="text"
            >
                Назад
            </Button>

            <Paper elevation={3} className="edit-paper">
                <Box display="flex" alignItems="center" gap={2} mb={3}>
                    <Avatar sx={{ bgcolor: 'primary.main', width: 56, height: 56 }}>
                        {user.login?.charAt(0).toUpperCase() || 'U'}
                    </Avatar>
                    <Box>
                        <Typography variant="h4" component="h1">
                            Редактирование профиля
                        </Typography>
                        <Typography variant="body2" color="textSecondary">
                            ID: {user.id}
                        </Typography>
                    </Box>
                </Box>

                <Divider sx={{ mb: 3 }} />

                <Card variant="outlined" className="edit-card">
                    <CardContent>
                        <form onSubmit={handleSubmit} className="edit-form">
                            <TextField
                                fullWidth
                                label="Имя"
                                variant="outlined"
                                value={user.name || ''}
                                onChange={handleChange('name')}
                                disabled={saving}
                                autoComplete="off"
                                required
                                margin="normal"
                            />

                            <TextField
                                fullWidth
                                label="Логин"
                                variant="outlined"
                                value={user.login || ''}
                                onChange={handleChange('login')}
                                disabled={saving}
                                autoComplete="off"
                                required
                                margin="normal"
                            />

                            <TextField
                                fullWidth
                                label="Пароль (оставьте пустым, если не хотите менять)"
                                type="password"
                                variant="outlined"
                                value={user.password || ''}
                                onChange={handleChange('password')}
                                disabled={saving}
                                autoComplete="off"
                                margin="normal"
                            />

                            <Box className="form-actions" mt={3}>
                                <Button
                                    type="submit"
                                    variant="contained"
                                    color="primary"
                                    size="large"
                                    disabled={!isValid || saving}
                                    startIcon={<SaveIcon />}
                                    fullWidth
                                >
                                    {saving ? 'Сохранение...' : 'Сохранить изменения'}
                                </Button>
                            </Box>
                        </form>
                    </CardContent>
                </Card>
            </Paper>
        </Container>
    );
};

const EditPage: React.FC = () => {
    return (
        <AuthGuard>
            <EditContent />
        </AuthGuard>
    );
};

export default EditPage;
```

## 7. Обновление стилей для страницы редактирования

**src/app/edit/[id]/edit.css:**
```css
.edit-container {
    flex: 1;
    display: flex;
    flex-direction: column;
    padding: 2rem 1rem;
    max-width: 600px;
    margin: 0 auto;
}

.back-button {
    align-self: flex-start;
    margin-bottom: 1rem !important;
}

.edit-paper {
    padding: 2rem;
    border-radius: 16px !important;
}

.edit-card {
    margin-top: 1rem;
}

.edit-form {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
}

.form-actions {
    margin-top: 1rem;
}

.edit-error {
    margin-top: 2rem;
}

/* Адаптивность */
@media (max-width: 600px) {
    .edit-container {
        padding: 1rem 0.5rem;
    }
    
    .edit-paper {
        padding: 1.5rem;
    }
}
```

## 8. Обновление стилей для страницы пользователей

**src/app/users/users.css:**
```css
.users-container {
    flex: 1;
    padding: 2rem 1rem;
    min-height: calc(100vh - 64px);
}

/* Стили для строк таблицы */
.user-row {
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

/* Цвета для действий */
.action-cell {
    white-space: nowrap;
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
    
    .action-cell button {
        padding: 4px;
    }
}

@media (prefers-color-scheme: dark) {
    .pagination-info {
        background-color: rgba(255, 255, 255, 0.05);
    }
    
    .pagination {
        background-color: #2d2d2d;
    }
    
    .user-row:hover {
        background-color: rgba(144, 202, 249, 0.08) !important;
    }
}
```

## 9. Обновление страницы Home с ссылками на CRUD операции

**src/app/home/page.tsx:**
```tsx
'use client';

import React from 'react';
import Link from 'next/link';
import { Container, Typography, Box, Paper, Button, Avatar, Chip, Divider, Grid } from '@mui/material';
import { useAuth } from '@/contexts/AuthContext';
import { 
    Person as PersonIcon, 
    TableChart as TableIcon,
    Add as AddIcon,
    Edit as EditIcon,
    Delete as DeleteIcon,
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

                        <Divider sx={{ my: 3 }} />

                        <Typography variant="h5" gutterBottom align="center">
                            CRUD операции с пользователями
                        </Typography>

                        <Grid container spacing={2} mt={2}>
                            <Grid item xs={12} sm={6} md={3}>
                                <Button
                                    fullWidth
                                    variant="contained"
                                    color="primary"
                                    startIcon={<PersonIcon />}
                                    component={Link}
                                    href={`/users/${currentUser.id}`}
                                    sx={{ py: 1.5 }}
                                >
                                    Мой профиль
                                </Button>
                            </Grid>
                            <Grid item xs={12} sm={6} md={3}>
                                <Button
                                    fullWidth
                                    variant="contained"
                                    color="success"
                                    startIcon={<AddIcon />}
                                    onClick={() => window.location.href = '/users?action=create'}
                                    sx={{ py: 1.5 }}
                                >
                                    Создать
                                </Button>
                            </Grid>
                            <Grid item xs={12} sm={6} md={3}>
                                <Button
                                    fullWidth
                                    variant="contained"
                                    color="info"
                                    startIcon={<EditIcon />}
                                    component={Link}
                                    href={`/edit/${currentUser.id}`}
                                    sx={{ py: 1.5 }}
                                >
                                    Редактировать
                                </Button>
                            </Grid>
                            <Grid item xs={12} sm={6} md={3}>
                                <Button
                                    fullWidth
                                    variant="outlined"
                                    color="primary"
                                    startIcon={<TableIcon />}
                                    component={Link}
                                    href="/users"
                                    sx={{ py: 1.5 }}
                                >
                                    Все пользователи
                                </Button>
                            </Grid>
                        </Grid>

                        <Box mt={4} p={2} bgcolor="rgba(63, 81, 181, 0.04)" borderRadius={2}>
                            <Typography variant="body2" color="textSecondary">
                                <strong>Доступные операции:</strong>
                                <ul style={{ marginTop: '0.5rem', marginLeft: '1.5rem' }}>
                                    <li>Создание новых пользователей (кнопка "Создать" на странице пользователей)</li>
                                    <li>Просмотр профиля любого пользователя</li>
                                    <li>Редактирование только своего профиля</li>
                                    <li>Удаление других пользователей (кроме себя)</li>
                                </ul>
                            </Typography>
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

1. **Создание пользователя**:
   - Нажмите кнопку "Создать"
   - Заполните форму в модальном окне
   - Нажмите "Создать" - появится уведомление об успехе
   - Новый пользователь появится в таблице

2. **Удаление пользователя**:
   - Нажмите иконку корзины у любого пользователя (кроме себя)
   - Появится диалог подтверждения
   - Подтвердите удаление - появится уведомление
   - Пользователь исчезнет из таблицы

3. **Редактирование пользователя**:
   - Нажмите иконку карандаша у своего профиля
   - Перейдите на страницу редактирования
   - Измените данные и нажмите "Сохранить"
   - Появится уведомление об успехе

4. **Просмотр профиля**:
   - Нажмите иконку глаза у любого пользователя
   - Откроется страница с детальной информацией

5. **Защита операций**:
   - Нельзя удалить самого себя
   - Нельзя редактировать чужой профиль
   - Неавторизованные пользователи не имеют доступа

## Сравнение Angular vs Next.js подходов для CRUD

| Angular | Next.js |
|---------|---------|
| `MatDialog` для модальных окон | Material UI `Dialog` |
| `MatSnackBar` для уведомлений | `messageService` с `react-hot-toast` |
| `(click)="delete(element)"` | `onClick` обработчик |
| `matTooltip` для подсказок | `Tooltip` компонент |
| `confirm()` для подтверждения | Кастомный `ConfirmDialog` |
| Отдельные компоненты для каждого действия | Единый компонент с состоянием |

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

Эта реализация полностью воспроизводит функциональность Angular на Next.js с:
- Модальным окном для создания пользователя
- Подтверждением перед удалением
- Страницей редактирования пользователя
- Уведомлениями об успешных операциях
- Защитой от удаления самого себя
- Интеграцией всех CRUD операций