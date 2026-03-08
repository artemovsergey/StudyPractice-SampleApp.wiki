В этом спринте мы создадим профиль пользователя с меню в хедере и динамическим маршрутом для просмотра профиля.

## 1. Обновление модели User

**src/models/user.entity.ts:**
```typescript
export default interface User {
    id: number;
    name: string;
    login: string;
    token?: string;
    password?: string;
}
```

## 2. Обновление компонента Header с меню профиля

**src/components/Header.tsx:**
```tsx
'use client';

import React, { useState } from 'react';
import Link from 'next/link';
import { usePathname, useRouter } from 'next/navigation';
import {
    AppBar,
    Toolbar,
    Button,
    Box,
    IconButton,
    Menu,
    MenuItem,
    Avatar,
    Typography,
    Divider,
    Chip
} from '@mui/material';
import {
    Home as HomeIcon,
    People as PeopleIcon,
    Login as LoginIcon,
    Logout as LogoutIcon,
    AccountCircle as AccountCircleIcon,
    Edit as EditIcon,
    VpnKey as VpnKeyIcon
} from '@mui/icons-material';
import { useAuth } from '@/contexts/AuthContext';
import './Header.css';

const Header: React.FC = () => {
    const pathname = usePathname();
    const router = useRouter();
    const { currentUser, logout, token } = useAuth();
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
            router.push(`/users/${currentUser.id}`);
        }
    };

    const handleEditClick = () => {
        handleMenuClose();
        if (currentUser) {
            router.push(`/edit/${currentUser.id}`);
        }
    };

    const handleLogout = () => {
        handleMenuClose();
        logout();
    };

    return (
        <AppBar position="static" color="primary" className="header">
            <Toolbar className="toolbar">
                <Box className="nav-buttons">
                    <Button
                        component={Link}
                        href="/"
                        color="inherit"
                        startIcon={<HomeIcon />}
                        className={pathname === '/' ? 'active' : ''}
                    >
                        Home
                    </Button>

                    {currentUser && (
                        <Button
                            component={Link}
                            href="/users"
                            color="inherit"
                            startIcon={<PeopleIcon />}
                            className={pathname === '/users' ? 'active' : ''}
                        >
                            Пользователи
                        </Button>
                    )}
                </Box>

                <Box className="user-section">
                    {currentUser ? (
                        <>
                            <Typography variant="body2" className="user-login" sx={{ mr: 1 }}>
                                {currentUser.login}
                            </Typography>
                            
                            <IconButton
                                onClick={handleMenuClick}
                                size="small"
                                className="avatar-button"
                                aria-controls={open ? 'account-menu' : undefined}
                                aria-haspopup="true"
                                aria-expanded={open ? 'true' : undefined}
                            >
                                <Avatar className="avatar">
                                    {currentUser.login?.charAt(0).toUpperCase() || 'U'}
                                </Avatar>
                            </IconButton>
                            
                            <Menu
                                id="account-menu"
                                anchorEl={anchorEl}
                                open={open}
                                onClose={handleMenuClose}
                                onClick={handleMenuClose}
                                transformOrigin={{ horizontal: 'right', vertical: 'top' }}
                                anchorOrigin={{ horizontal: 'right', vertical: 'bottom' }}
                                PaperProps={{
                                    sx: {
                                        mt: 1.5,
                                        minWidth: 200,
                                        '& .MuiMenuItem-root': {
                                            px: 2,
                                            py: 1,
                                        },
                                    },
                                }}
                            >
                                <MenuItem disabled>
                                    <Typography variant="body2" color="textSecondary">
                                        {currentUser.login}
                                    </Typography>
                                </MenuItem>
                                <Divider />
                                <MenuItem onClick={handleProfileClick}>
                                    <AccountCircleIcon fontSize="small" sx={{ mr: 1.5 }} />
                                    Профиль
                                </MenuItem>
                                <MenuItem onClick={handleEditClick}>
                                    <EditIcon fontSize="small" sx={{ mr: 1.5 }} />
                                    Обновление
                                </MenuItem>
                                <Divider />
                                <MenuItem onClick={handleLogout}>
                                    <LogoutIcon fontSize="small" sx={{ mr: 1.5 }} />
                                    Выход
                                </MenuItem>
                            </Menu>
                        </>
                    ) : (
                        <Button
                            component={Link}
                            href="/auth"
                            color="inherit"
                            startIcon={<LoginIcon />}
                            className={pathname === '/auth' ? 'active' : ''}
                        >
                            Вход
                        </Button>
                    )}
                </Box>
            </Toolbar>
        </AppBar>
    );
};

export default Header;
```

## 3. Обновление компонента Profile

**src/app/users/[id]/page.tsx:**
```tsx
'use client';

import React, { useEffect, useState } from 'react';
import { useParams, useRouter } from 'next/navigation';
import {
    Container,
    Paper,
    Typography,
    Avatar,
    Box,
    Chip,
    CircularProgress,
    Alert,
    Button,
    Card,
    CardContent,
    Divider,
    Grid
} from '@mui/material';
import {
    Person as PersonIcon,
    Email as EmailIcon,
    Badge as BadgeIcon,
    ArrowBack as ArrowBackIcon,
    Edit as EditIcon,
    VpnKey as VpnKeyIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import User from '@/models/user.entity';
import './profile.css';

const ProfileContent: React.FC = () => {
    const { id } = useParams();
    const router = useRouter();
    const { currentUser } = useAuth();
    
    const [profileUser, setProfileUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        if (id) {
            loadUserProfile(parseInt(id as string));
        }
    }, [id]);

    const loadUserProfile = async (userId: number) => {
        try {
            setLoading(true);
            setError(null);
            console.log('Загрузка профиля пользователя с ID:', userId);
            const user = await usersService.get(userId);
            console.log('Получен пользователь:', user);
            setProfileUser(user);
        } catch (err: any) {
            console.error('Ошибка загрузки профиля:', err);
            setError('Не удалось загрузить профиль пользователя');
        } finally {
            setLoading(false);
        }
    };

    const handleBack = () => {
        router.back();
    };

    const handleEdit = () => {
        if (profileUser) {
            router.push(`/edit/${profileUser.id}`);
        }
    };

    if (loading) {
        return (
            <Container className="profile-container">
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="60vh">
                    <CircularProgress />
                </Box>
            </Container>
        );
    }

    if (error || !profileUser) {
        return (
            <Container className="profile-container">
                <Alert severity="error" className="profile-error">
                    {error || 'Нет пользователя по идентификатору'}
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

    const isOwnProfile = currentUser?.id === profileUser.id;

    return (
        <Container maxWidth="md" className="profile-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={2}>
                <Button
                    startIcon={<ArrowBackIcon />}
                    onClick={handleBack}
                    variant="text"
                >
                    Назад
                </Button>
                {isOwnProfile && (
                    <Button
                        startIcon={<EditIcon />}
                        onClick={handleEdit}
                        variant="contained"
                        color="primary"
                    >
                        Редактировать
                    </Button>
                )}
            </Box>

            <Paper elevation={3} className="profile-paper">
                <Box className="profile-header">
                    <Avatar 
                        className="profile-avatar"
                        sx={{ 
                            width: 120, 
                            height: 120,
                            bgcolor: isOwnProfile ? 'primary.main' : 'secondary.main',
                            fontSize: '3rem'
                        }}
                    >
                        {profileUser.login?.charAt(0).toUpperCase() || 'U'}
                    </Avatar>
                    
                    <Typography variant="h4" component="h1" className="profile-name">
                        {profileUser.name || profileUser.login}
                    </Typography>
                    
                    {isOwnProfile && (
                        <Chip 
                            label="Это вы" 
                            color="primary" 
                            icon={<PersonIcon />}
                            className="profile-chip"
                        />
                    )}
                </Box>

                <Divider className="profile-divider" />

                <Grid container spacing={3} className="profile-info">
                    <Grid item xs={12} md={6}>
                        <Card variant="outlined">
                            <CardContent>
                                <Box display="flex" alignItems="center" gap={1} mb={2}>
                                    <BadgeIcon color="primary" />
                                    <Typography variant="h6">
                                        Основная информация
                                    </Typography>
                                </Box>
                                
                                <Box className="info-row">
                                    <Typography variant="body2" color="textSecondary">
                                        ID:
                                    </Typography>
                                    <Typography variant="body1">
                                        {profileUser.id}
                                    </Typography>
                                </Box>
                                
                                <Box className="info-row">
                                    <Typography variant="body2" color="textSecondary">
                                        Логин:
                                    </Typography>
                                    <Typography variant="body1">
                                        {profileUser.login}
                                    </Typography>
                                </Box>
                                
                                <Box className="info-row">
                                    <Typography variant="body2" color="textSecondary">
                                        Имя:
                                    </Typography>
                                    <Typography variant="body1">
                                        {profileUser.name || 'Не указано'}
                                    </Typography>
                                </Box>
                            </CardContent>
                        </Card>
                    </Grid>

                    <Grid item xs={12} md={6}>
                        <Card variant="outlined">
                            <CardContent>
                                <Box display="flex" alignItems="center" gap={1} mb={2}>
                                    <VpnKeyIcon color="primary" />
                                    <Typography variant="h6">
                                        Дополнительно
                                    </Typography>
                                </Box>
                                
                                {profileUser.token && (
                                    <Box className="info-row token-info">
                                        <Typography variant="body2" color="textSecondary">
                                            Токен:
                                        </Typography>
                                        <Typography variant="caption" className="token-value">
                                            {profileUser.token.substring(0, 20)}...
                                        </Typography>
                                    </Box>
                                )}
                                
                                <Box className="info-row">
                                    <Typography variant="body2" color="textSecondary">
                                        Статус:
                                    </Typography>
                                    <Chip 
                                        size="small"
                                        label={profileUser.token ? "Активен" : "Не активен"}
                                        color={profileUser.token ? "success" : "default"}
                                    />
                                </Box>
                            </CardContent>
                        </Card>
                    </Grid>
                </Grid>

                {isOwnProfile && currentUser?.token && (
                    <Box mt={3}>
                        <Alert severity="info" className="token-alert">
                            <Typography variant="body2">
                                <strong>Ваш JWT токен:</strong> {currentUser.token.substring(0, 50)}...
                            </Typography>
                        </Alert>
                    </Box>
                )}
            </Paper>
        </Container>
    );
};

const ProfilePage: React.FC = () => {
    return (
        <AuthGuard>
            <ProfileContent />
        </AuthGuard>
    );
};

export default ProfilePage;
```

## 4. Создание стилей для профиля

**src/app/users/[id]/profile.css:**
```css
.profile-container {
    flex: 1;
    padding: 2rem 1rem;
    max-width: 900px;
    margin: 0 auto;
}

.profile-paper {
    padding: 2rem;
    border-radius: 16px !important;
}

.profile-header {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    margin-bottom: 1.5rem;
}

.profile-avatar {
    margin-bottom: 1rem;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.profile-name {
    margin-bottom: 0.5rem !important;
    font-weight: 500 !important;
}

.profile-chip {
    margin-top: 0.5rem;
}

.profile-divider {
    margin: 1.5rem 0 !important;
}

.profile-info {
    margin-top: 1rem;
}

.info-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.5rem 0;
    border-bottom: 1px solid rgba(0, 0, 0, 0.08);
}

.info-row:last-child {
    border-bottom: none;
}

.token-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
}

.token-value {
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    word-break: break-all;
    background-color: #f5f5f5;
    padding: 0.25rem 0.5rem;
    border-radius: 4px;
    font-family: monospace;
}

.token-alert {
    margin-top: 2rem !important;
}

.profile-error {
    margin-top: 2rem;
}

/* Адаптивность */
@media (max-width: 600px) {
    .profile-container {
        padding: 1rem 0.5rem;
    }
    
    .profile-paper {
        padding: 1.5rem;
    }
    
    .profile-avatar {
        width: 80px !important;
        height: 80px !important;
        font-size: 2rem !important;
    }
    
    .profile-name {
        font-size: 1.5rem !important;
    }
}
```

## 5. Обновление страницы Users с ссылками на профиль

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
    Alert,
    CircularProgress,
    Box,
    Button,
    Chip,
    IconButton,
    Tooltip
} from '@mui/material';
import {
    Refresh as RefreshIcon,
    Visibility as VisibilityIcon,
    Edit as EditIcon
} from '@mui/icons-material';
import { usersService } from '@/services/users.service';
import { useAuth } from '@/contexts/AuthContext';
import { AuthGuard } from '@/components/guards/AuthGuard';
import User from '@/models/user.entity';
import './users.css';

const UsersContent: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(false);
    const [error, setError] = useState<string | null>(null);
    const { currentUser } = useAuth();
    const router = useRouter();

    useEffect(() => {
        loadUsers();
    }, []);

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

    const handleViewProfile = (userId: number) => {
        router.push(`/users/${userId}`);
    };

    const handleEditUser = (userId: number) => {
        router.push(`/edit/${userId}`);
    };

    return (
        <Container maxWidth="lg" className="users-container">
            <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
                <Typography variant="h4" component="h1">
                    Пользователи: {users.length}
                </Typography>
                <Button
                    variant="contained"
                    color="primary"
                    startIcon={<RefreshIcon />}
                    onClick={loadUsers}
                    disabled={loading}
                >
                    Обновить
                </Button>
            </Box>

            {error && (
                <Alert severity="error" sx={{ mb: 2 }}>
                    {error}
                </Alert>
            )}
            
            {loading ? (
                <Box display="flex" justifyContent="center" alignItems="center" minHeight="200px">
                    <CircularProgress />
                </Box>
            ) : users.length === 0 ? (
                <Alert severity="warning">
                    Сервер API не активен или нет пользователей
                </Alert>
            ) : (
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
                            {users.map((user) => (
                                <TableRow key={user.id}>
                                    <TableCell>{user.id}</TableCell>
                                    <TableCell>{user.name}</TableCell>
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

## 6. Обновление страницы Home с приветствием пользователя

**src/app/home/page.tsx:**
```tsx
'use client';

import React from 'react';
import Link from 'next/link';
import { Container, Typography, Box, Paper, Button, Avatar, Chip } from '@mui/material';
import { useAuth } from '@/contexts/AuthContext';
import { Person as PersonIcon } from '@mui/icons-material';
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

                        <Box mt={3} display="flex" gap={2} justifyContent="center" flexWrap="wrap">
                            <Chip 
                                icon={<PersonIcon />}
                                label="Профиль" 
                                color="primary" 
                                variant="outlined"
                                component={Link}
                                href={`/users/${currentUser.id}`}
                                clickable
                            />
                            <Button
                                variant="contained"
                                color="primary"
                                component={Link}
                                href={`/users/${currentUser.id}`}
                            >
                                Мой профиль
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

## 7. Создание страницы редактирования профиля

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
    Avatar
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
            const data = await usersService.get(userId);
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
            messageService.message('Профиль успешно обновлен');
            router.push(`/users/${user.id}`);
        } catch (err: any) {
            console.error('Ошибка обновления пользователя:', err);
            messageService.error(err.response?.data?.message || 'Ошибка при обновлении профиля');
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
                            Редактирование
                        </Typography>
                        <Typography variant="body2" color="textSecondary">
                            ID: {user.id}
                        </Typography>
                    </Box>
                </Box>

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

## 8. Создание стилей для редактирования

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

## 9. Обновление сервиса сообщений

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

## 10. Обновление стилей для Users

**src/app/users/users.css:**
```css
.users-container {
    flex: 1;
    padding: 2rem 1rem;
    min-height: calc(100vh - 64px);
}

/* Стили для строк таблицы */
.MuiTableRow-root:hover {
    background-color: rgba(63, 81, 181, 0.04);
    transition: background-color 0.2s ease;
    cursor: pointer;
}

/* Адаптивность */
@media (max-width: 600px) {
    .users-container {
        padding: 1rem 0.5rem;
    }
    
    .MuiTableCell-root {
        padding: 8px !important;
    }
}
```

## Тестирование функциональности

1. **Меню профиля**:
   - Авторизуйтесь в системе
   - Нажмите на аватар в правом верхнем углу
   - Должно открыться меню с пунктами "Профиль" и "Обновление"

2. **Просмотр профиля**:
   - Нажмите "Профиль" в меню
   - Должна открыться страница с информацией о пользователе
   - В URL должен быть id пользователя (например, `/users/1`)

3. **Редактирование профиля**:
   - Нажмите "Обновление" в меню или кнопку "Редактировать" на странице профиля
   - Измените данные и сохраните
   - Появится уведомление об успехе

4. **Защита маршрутов**:
   - Выйдите из системы
   - Попробуйте перейти напрямую по URL `/users/1`
   - Должен сработать AuthGuard и перенаправить на страницу авторизации

5. **Навигация по пользователям**:
   - На странице пользователей нажмите на иконку глаза у любого пользователя
   - Откроется его профиль

## Сравнение Angular vs Next.js подходов для профиля

| Angular | Next.js |
|---------|---------|
| `ActivatedRoute` для получения параметров | `useParams()` хук |
| `router.navigate()` | `useRouter().push()` |
| `authService.currentUser()` сигнал | `useAuth()` контекст |
| `mat-menu` с `matMenuTriggerFor` | Material UI `Menu` компонент |
| `{{ authService.currentUser()?.login }}` | `{currentUser?.login}` |
| `canActivate: [authGuard]` | `AuthGuard` компонент-обертка |
| `@if` в шаблоне | Тернарные операторы в JSX |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint7
git checkout -b sprint7

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint7: Профиль пользователя"

# Переключение на master
git checkout master

# Ребейз sprint7 в master
git rebase sprint7
```

Эта реализация полностью воспроизводит функциональность Angular профиля пользователя на Next.js с:
- Выпадающим меню профиля в хедере
- Защищенным маршрутом профиля с параметром id
- Загрузкой данных пользователя по ID из API
- Редактированием профиля (только для своего профиля)
- Отображением JWT токена в профиле
- Навигацией между профилями пользователей