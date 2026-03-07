В React для реализации CRUD операций мы будем использовать:
- **Material UI Dialog** для модальных окон
- **React Router** для страницы редактирования
- **Кастомный сервис** для уведомлений
- **Подтверждение** перед удалением

## 1. Создание сервиса для уведомлений (аналог MessageService)

**src/services/message.service.ts:**
```typescript
import toast from 'react-hot-toast';

class MessageService {
    message(text: string, duration: number = 3000) {
        toast.success(text, { duration });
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

## 2. Создание компонента AddUserDialog

**src/components/AddUserDialog.tsx:**
```tsx
import React, { useState } from 'react';
import {
    Dialog,
    DialogTitle,
    DialogContent,
    DialogActions,
    TextField,
    Button,
    Box
} from '@mui/material';
import User from '../models/user.entity';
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
                Создание пользователя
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
                        type="password"
                        variant="outlined"
                        value={user.password}
                        onChange={handleChange('password')}
                        error={!!errors.password}
                        helperText={errors.password}
                        autoComplete="off"
                        required
                        margin="normal"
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
    background-color: #3f51b5;
    color: white;
    padding: 16px 24px;
}

.add-user-dialog .dialog-content {
    padding: 24px;
    min-width: 400px;
}

.add-user-dialog .form-container {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.add-user-dialog .dialog-actions {
    padding: 16px 24px;
    gap: 8px;
}
```

## 3. Обновление компонента Users с CRUD операциями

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
    IconButton,
    Tooltip,
    Dialog,
    DialogTitle,
    DialogContent,
    DialogContentText,
    DialogActions
} from '@mui/material';
import {
    Refresh as RefreshIcon,
    Search as SearchIcon,
    Close as CloseIcon,
    Add as AddIcon,
    Delete as DeleteIcon,
    Edit as EditIcon
} from '@mui/icons-material';
import { usersService } from '../services/users.service';
import { messageService } from '../services/message.service';
import User from '../models/user.entity';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate, useLocation } from 'react-router-dom';
import { useLoading } from '../contexts/LoadingContext';
import AddUserDialog from '../components/AddUserDialog';
import './Users.css';

type Order = 'asc' | 'desc';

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
    
    // Состояние для диалога добавления
    const [addDialogOpen, setAddDialogOpen] = useState(false);
    
    // Состояние для диалога подтверждения удаления
    const [deleteDialogOpen, setDeleteDialogOpen] = useState(false);
    const [userToDelete, setUserToDelete] = useState<User | null>(null);
    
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
    };

    const handleSearch = (event: React.ChangeEvent<HTMLInputElement>) => {
        const searchValue = event.target.value;
        setSearchText(searchValue);
        
        const filtered = filterUsers(users, searchValue);
        const sorted = sortUsers(filtered, sortState.column, sortState.direction);
        
        setFilteredUsers(sorted);
        setPage(0);
    };

    const handleClearSearch = () => {
        setSearchText('');
        const sorted = sortUsers(users, sortState.column, sortState.direction);
        setFilteredUsers(sorted);
        setPage(0);
    };

    const handleChangePage = (event: unknown, newPage: number) => {
        setPage(newPage);
    };

    const handleChangeRowsPerPage = (event: React.ChangeEvent<HTMLInputElement>) => {
        setRowsPerPage(parseInt(event.target.value, 10));
        setPage(0);
    };

    // CRUD операции
    const handleAddUser = async (newUser: Partial<User>) => {
        try {
            setAddDialogOpen(false);
            
            // Создаем пользователя
            await usersService.create(newUser as User);
            messageService.message('Пользователь успешно создан');
            
            // Перезагружаем список пользователей
            await loadUsers();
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
            messageService.message(`Пользователь ${userToDelete.login} удален`);
            
            // Перезагружаем список пользователей
            await loadUsers();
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
                        onClick={() => setRefreshKey(prev => prev + 1)}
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
                                {paginatedUsers.map((user) => (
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
                                                    >
                                                        <EditIcon />
                                                    </IconButton>
                                                </Tooltip>
                                                <Tooltip title="Удалить">
                                                    <IconButton
                                                        color="error"
                                                        size="small"
                                                        onClick={() => handleDeleteClick(user)}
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
                aria-describedby="delete-dialog-description"
            >
                <DialogTitle id="delete-dialog-title">
                    Подтверждение удаления
                </DialogTitle>
                <DialogContent>
                    <DialogContentText id="delete-dialog-description">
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

## 4. Создание компонента EditUser

**src/pages/EditUser.tsx:**
```tsx
import React, { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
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
    CardContent
} from '@mui/material';
import {
    Save as SaveIcon,
    ArrowBack as ArrowBackIcon
} from '@mui/icons-material';
import { usersService } from '../services/users.service';
import { messageService } from '../services/message.service';
import User from '../models/user.entity';
import { useAuth } from '../contexts/AuthContext';
import './EditUser.css';

const EditUser: React.FC = () => {
    const { id } = useParams<{ id: string }>();
    const navigate = useNavigate();
    const { currentUser } = useAuth();
    
    const [user, setUser] = useState<Partial<User>>({
        id: 0,
        name: '',
        login: '',
        password: '',
        token: ''
    });
    const [loading, setLoading] = useState(true);
    const [saving, setSaving] = useState(false);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        if (!currentUser) {
            navigate('/auth');
            return;
        }
        if (id) {
            loadUser(parseInt(id));
        }
    }, [id, currentUser, navigate]);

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
            messageService.message('Пользователь успешно обновлен');
            navigate('/users');
        } catch (err: any) {
            console.error('Ошибка обновления пользователя:', err);
            messageService.error(err.response?.data?.message || 'Ошибка при обновлении пользователя');
        } finally {
            setSaving(false);
        }
    };

    const handleBack = () => {
        navigate(-1);
    };

    if (loading) {
        return (
            <Container className="edit-user-container">
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="60vh">
                    <CircularProgress />
                </Box>
            </Container>
        );
    }

    if (error) {
        return (
            <Container className="edit-user-container">
                <Alert severity="error" className="edit-user-error">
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
        <Container maxWidth="sm" className="edit-user-container">
            <Button
                startIcon={<ArrowBackIcon />}
                onClick={handleBack}
                className="back-button"
                variant="text"
            >
                Назад
            </Button>

            <Paper elevation={3} className="edit-user-paper">
                <Typography 
                    variant="h4" 
                    component="h1" 
                    gutterBottom 
                    align="center"
                    style={{ color: '#3F51B5', fontWeight: 500 }}
                >
                    Редактирование пользователя
                </Typography>

                <Card variant="outlined" className="edit-user-card">
                    <CardContent>
                        <form onSubmit={handleSubmit} className="edit-user-form">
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
                                label="ID"
                                variant="outlined"
                                value={user.id}
                                disabled
                                margin="normal"
                                InputProps={{
                                    readOnly: true,
                                }}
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

export default EditUser;
```

**src/pages/EditUser.css:**
```css
.edit-user-container {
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

.edit-user-paper {
    padding: 2rem;
    border-radius: 16px !important;
}

.edit-user-card {
    margin-top: 1.5rem;
}

.edit-user-form {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

.form-actions {
    margin-top: 1rem;
}

.edit-user-error {
    margin-top: 2rem;
}

/* Адаптивность */
@media (max-width: 600px) {
    .edit-user-container {
        padding: 1rem 0.5rem;
    }
    
    .edit-user-paper {
        padding: 1.5rem;
    }
}
```

## 5. Обновление Header с ссылкой на редактирование

**src/components/Header.tsx:**
```tsx
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import {
    AppBar,
    Toolbar,
    Button,
    Box,
    Menu,
    MenuItem,
    Avatar,
    IconButton,
    Tooltip,
    Typography,
    Divider
} from '@mui/material';
import HomeIcon from '@mui/icons-material/Home';
import PeopleIcon from '@mui/icons-material/People';
import LoginIcon from '@mui/icons-material/Login';
import LogoutIcon from '@mui/icons-material/Logout';
import AccountCircleIcon from '@mui/icons-material/AccountCircle';
import EditIcon from '@mui/icons-material/Edit';
import { useAuth } from '../contexts/AuthContext';
import { useGlobalLoading } from '../hooks/useLoading';
import './Header.css';

const Header: React.FC = () => {
    const navigate = useNavigate();
    const { currentUser, logout } = useAuth();
    const isLoading = useGlobalLoading();
    
    const [anchorEl, setAnchorEl] = useState<null | HTMLElement>(null);
    const open = Boolean(anchorEl);

    const handleMenuClick = (event: React.MouseEvent<HTMLElement>) => {
        setAnchorEl(event.currentTarget);
    };

    const handleMenuClose = () => {
        setAnchorEl(null);
    };

    const handleProfileClick = () => {
        handleMenuClose();
        if (currentUser) {
            navigate(`/users/${currentUser.id}`);
        }
    };

    const handleEditClick = () => {
        handleMenuClose();
        if (currentUser) {
            navigate(`/edit/${currentUser.id}`);
        }
    };

    const handleLogout = () => {
        handleMenuClose();
        logout();
        navigate('/auth');
    };

    return (
        <AppBar position="static" color="primary">
            <Toolbar className="toolbar">
                <Box className="nav-buttons">
                    <Button
                        color="inherit"
                        onClick={() => navigate('/')}
                        startIcon={<HomeIcon />}
                        disabled={isLoading}
                    >
                        Home
                    </Button>

                    {currentUser && (
                        <Button
                            color="inherit"
                            onClick={() => navigate('/users')}
                            startIcon={<PeopleIcon />}
                            disabled={isLoading}
                        >
                            Пользователи
                        </Button>
                    )}
                </Box>

                <Box display="flex" alignItems="center" gap={2}>
                    {currentUser ? (
                        <>
                            <Tooltip title="Профиль">
                                <IconButton
                                    onClick={handleMenuClick}
                                    size="small"
                                    sx={{ ml: 2 }}
                                    aria-controls={open ? 'account-menu' : undefined}
                                    aria-haspopup="true"
                                    aria-expanded={open ? 'true' : undefined}
                                >
                                    <Avatar sx={{ width: 32, height: 32, bgcolor: 'secondary.main' }}>
                                        {currentUser.login?.charAt(0).toUpperCase() || 'U'}
                                    </Avatar>
                                </IconButton>
                            </Tooltip>
                            
                            <Menu
                                id="account-menu"
                                anchorEl={anchorEl}
                                open={open}
                                onClose={handleMenuClose}
                                onClick={handleMenuClose}
                                transformOrigin={{ horizontal: 'right', vertical: 'top' }}
                                anchorOrigin={{ horizontal: 'right', vertical: 'bottom' }}
                            >
                                <MenuItem disabled>
                                    <Typography variant="body2" color="textSecondary">
                                        {currentUser.login}
                                    </Typography>
                                </MenuItem>
                                <Divider />
                                <MenuItem onClick={handleProfileClick}>
                                    <AccountCircleIcon fontSize="small" sx={{ mr: 1 }} />
                                    Профиль
                                </MenuItem>
                                <MenuItem onClick={handleEditClick}>
                                    <EditIcon fontSize="small" sx={{ mr: 1 }} />
                                    Обновление
                                </MenuItem>
                                <MenuItem onClick={handleLogout}>
                                    <LogoutIcon fontSize="small" sx={{ mr: 1 }} />
                                    Выход
                                </MenuItem>
                            </Menu>
                        </>
                    ) : (
                        <Button
                            color="inherit"
                            onClick={() => navigate('/auth')}
                            startIcon={<LoginIcon />}
                            disabled={isLoading}
                        >
                            Авторизация
                        </Button>
                    )}
                </Box>
            </Toolbar>
        </AppBar>
    );
};

export default Header;
```

## 6. Обновление маршрутизации в App.tsx

**src/App.tsx:**
```tsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { ThemeProvider, createTheme } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { Toaster } from 'react-hot-toast';
import { AuthProvider } from './contexts/AuthContext';
import { LoadingProvider } from './contexts/LoadingContext';
import Header from './components/Header';
import LoadingSpinner from './components/LoadingSpinner';
import Home from './pages/Home';
import Users from './pages/Users';
import Profile from './pages/Profile';
import EditUser from './pages/EditUser';
import Auth from './pages/Auth';
import Sign from './pages/Sign';
import NotFound from './pages/NotFound';
import ErrorServer from './pages/ErrorServer';
import { AuthGuard } from './guards/AuthGuard';
import '@fontsource/roboto/300.css';
import '@fontsource/roboto/400.css';
import '@fontsource/roboto/500.css';
import '@fontsource/roboto/700.css';
import './App.css';

const theme = createTheme({
    palette: {
        primary: {
            main: '#3f51b5',
        },
        secondary: {
            main: '#f50057',
        },
        success: {
            main: '#4caf50',
        },
    },
    typography: {
        fontFamily: 'Roboto, "Helvetica Neue", sans-serif',
    },
});

function App() {
    return (
        <ThemeProvider theme={theme}>
            <CssBaseline />
            <Toaster
                position="bottom-center"
                toastOptions={{
                    duration: 3000,
                    style: {
                        background: '#363636',
                        color: '#fff',
                    },
                }}
            />
            <LoadingProvider>
                <AuthProvider>
                    <Router>
                        <div className="app">
                            <LoadingSpinner />
                            <Header />
                            <main className="main-content">
                                <Routes>
                                    {/* Публичные маршруты */}
                                    <Route path="/" element={<Home />} />
                                    <Route path="/home" element={<Navigate to="/" replace />} />
                                    <Route path="/auth" element={<Auth />} />
                                    <Route path="/sign" element={<Sign />} />
                                    
                                    {/* Защищенные маршруты */}
                                    <Route path="/users" element={
                                        <AuthGuard>
                                            <Users />
                                        </AuthGuard>
                                    } />
                                    
                                    <Route path="/users/:id" element={
                                        <AuthGuard>
                                            <Profile />
                                        </AuthGuard>
                                    } />
                                    
                                    <Route path="/edit/:id" element={
                                        <AuthGuard>
                                            <EditUser />
                                        </AuthGuard>
                                    } />
                                    
                                    {/* Маршруты ошибок */}
                                    <Route path="/not-found" element={<NotFound />} />
                                    <Route path="/error-server" element={<ErrorServer />} />
                                    <Route path="*" element={<Navigate to="/not-found" replace />} />
                                </Routes>
                            </main>
                        </div>
                    </Router>
                </AuthProvider>
            </LoadingProvider>
        </ThemeProvider>
    );
}

export default App;
```

## Тестирование функциональности

1. **Добавление пользователя**:
   - Нажмите кнопку "Создать"
   - Заполните форму в модальном окне
   - Нажмите "Создать" - появится уведомление об успехе
   - Новый пользователь появится в таблице

2. **Удаление пользователя**:
   - Нажмите иконку корзины у любого пользователя
   - Появится диалог подтверждения
   - Подтвердите удаление - появится уведомление
   - Пользователь исчезнет из таблицы

3. **Редактирование пользователя**:
   - Нажмите иконку карандаша у пользователя
   - Перейдите на страницу редактирования
   - Измените данные и нажмите "Сохранить"
   - Появится уведомление об успехе

4. **Редактирование через меню профиля**:
   - Нажмите на аватар в хедере
   - Выберите пункт "Обновление"
   - Откроется страница редактирования текущего пользователя

## Сравнение Angular vs React подходов

| Angular | React |
|---------|-------|
| `MatDialog` для модальных окон | Material UI `Dialog` |
| `MatSnackBar` для уведомлений | `messageService` с `react-hot-toast` |
| `(click)="delete(element)"` | `onClick` обработчик |
| `matTooltip` для подсказок | `Tooltip` компонент |
| `confirm()` для подтверждения | Кастомный `Dialog` подтверждения |
| Отдельные компоненты для каждого действия | Единый компонент с состоянием |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint13
git switch -c sprint13

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint13: Добавление, удаление и обновление"

# Переключение на master
git switch master

# Ребейз sprint13 в master
git rebase sprint13
```

Эта реализация полностью повторяет функциональность Angular с:
- Модальным окном для создания пользователя
- Подтверждением перед удалением
- Страницей редактирования пользователя
- Уведомлениями об успешных операциях
- Интеграцией всех CRUD операций