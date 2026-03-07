# Переписываем Sprint 2 (sprint5) на React

Вот полная реализация на React:

## Создание компонентов Header и Users

**src/components/Header.tsx:**
```tsx
import React from 'react';
import { useNavigate } from 'react-router-dom';
import {
    AppBar,
    Toolbar,
    Button,
    IconButton,
    Box
} from '@mui/material';
import HomeIcon from '@mui/icons-material/Home';
import PeopleIcon from '@mui/icons-material/People';
import LoginIcon from '@mui/icons-material/Login';
import LogoutIcon from '@mui/icons-material/Logout';
import { useAuth } from '../contexts/AuthContext';
import './Header.css';

const Header: React.FC = () => {
    const navigate = useNavigate();
    const { currentUser, logout } = useAuth();

    const handleLogout = () => {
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
                    >
                        Home
                    </Button>

                    {currentUser && (
                        <Button
                            color="inherit"
                            onClick={() => navigate('/users')}
                            startIcon={<PeopleIcon />}
                        >
                            Пользователи
                        </Button>
                    )}
                </Box>

                <Box>
                    {currentUser ? (
                        <Button
                            color="inherit"
                            onClick={handleLogout}
                            startIcon={<LogoutIcon />}
                        >
                            Выход
                        </Button>
                    ) : (
                        <Button
                            color="inherit"
                            onClick={() => navigate('/auth')}
                            startIcon={<LoginIcon />}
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

**src/components/Header.css:**
```css
.toolbar {
    display: flex;
    justify-content: space-between;
}

.nav-buttons {
    display: flex;
    gap: 0.5rem;
}
```

## Создание AuthContext для управления состоянием пользователя

**src/contexts/AuthContext.tsx:**
```tsx
import React, { createContext, useState, useContext, useEffect } from 'react';
import User from '../models/user.entity';
import { authService } from '../services/auth.service';

interface AuthContextType {
    currentUser: User | null;
    login: (login: string, password: string) => Promise<User | null>;
    register: (userData: any) => Promise<any>;
    logout: () => void;
    loading: boolean;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const useAuth = () => {
    const context = useContext(AuthContext);
    if (!context) {
        throw new Error('useAuth must be used within an AuthProvider');
    }
    return context;
};

export const AuthProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
    const [currentUser, setCurrentUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        // Проверяем localStorage при загрузке
        const storedUser = localStorage.getItem('user');
        if (storedUser) {
            setCurrentUser(JSON.parse(storedUser));
        }
        setLoading(false);
    }, []);

    const login = async (login: string, password: string): Promise<User | null> => {
        try {
            const user = await authService.login({ login, password });
            if (user) {
                localStorage.setItem('user', JSON.stringify(user));
                setCurrentUser(user);
                return user;
            }
            return null;
        } catch (error) {
            console.error('Login error:', error);
            throw error;
        }
    };

    const register = async (userData: any) => {
        try {
            const response = await authService.register(userData);
            return response;
        } catch (error) {
            console.error('Register error:', error);
            throw error;
        }
    };

    const logout = () => {
        localStorage.removeItem('user');
        setCurrentUser(null);
    };

    const value = {
        currentUser,
        login,
        register,
        logout,
        loading
    };

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
};
```

## Обновленный AuthService

**src/services/auth.service.ts:**
```typescript
import api from './axios.config';
import User from '../models/user.entity';

class AuthService {
    async login(credentials: { login: string; password: string }): Promise<User | null> {
        const response = await api.post<User>('/Users/Login', credentials);
        const user = response.data;
        if (user) {
            localStorage.setItem('user', JSON.stringify(user));
        }
        return user;
    }

    async register(userData: any): Promise<any> {
        const response = await api.post('/Users', userData);
        return response.data;
    }

    logout(): void {
        localStorage.removeItem('user');
    }

    getCurrentUser(): User | null {
        const userStr = localStorage.getItem('user');
        if (userStr) {
            return JSON.parse(userStr);
        }
        return null;
    }
}

export const authService = new AuthService();
```

## Компонент Users (переносим функционал из Home)

**src/pages/Users.tsx:**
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
    CircularProgress,
    Box
} from '@mui/material';
import { usersService } from '../services/users.service';
import User from '../models/user.entity';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate } from 'react-router-dom';
import './Users.css';

const Users: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(true);
    const [error, setError] = useState<string | null>(null);
    const { currentUser } = useAuth();
    const navigate = useNavigate();

    useEffect(() => {
        // Если пользователь не авторизован, перенаправляем на страницу входа
        if (!currentUser) {
            navigate('/auth');
            return;
        }
        loadUsers();
    }, [currentUser, navigate]);

    const loadUsers = async () => {
        try {
            setLoading(true);
            const data = await usersService.getAll();
            setUsers(data);
            setError(null);
        } catch (err) {
            setError('Не удалось загрузить пользователей');
            console.error(err);
        } finally {
            setLoading(false);
        }
    };

    if (!currentUser) {
        return null; // Перенаправление происходит в useEffect
    }

    if (loading) {
        return (
            <Box className="users-container" display="flex" justifyContent="center" alignItems="center">
                <CircularProgress />
            </Box>
        );
    }

    return (
        <div className="users-container">
            {error && (
                <Alert severity="error" sx={{ mb: 2 }}>
                    {error}
                </Alert>
            )}
            
            {users.length === 0 ? (
                <Alert severity="warning">
                    Сервер API не активен или нет пользователей
                </Alert>
            ) : (
                <>
                    <Typography variant="h4" component="h1" gutterBottom>
                        Пользователи: {users.length}
                    </Typography>

                    <TableContainer component={Paper} elevation={3}>
                        <Table sx={{ minWidth: 650 }} aria-label="simple table">
                            <TableHead>
                                <TableRow>
                                    <TableCell>ID</TableCell>
                                    <TableCell>Имя</TableCell>
                                    <TableCell>Логин</TableCell>
                                </TableRow>
                            </TableHead>
                            <TableBody>
                                {users.map((user) => (
                                    <TableRow key={user.id}>
                                        <TableCell>{user.id}</TableCell>
                                        <TableCell>{user.name}</TableCell>
                                        <TableCell>{user.login || '-'}</TableCell>
                                    </TableRow>
                                ))}
                            </TableBody>
                        </Table>
                    </TableContainer>
                </>
            )}
        </div>
    );
};

export default Users;
```

**src/pages/Users.css:**
```css
.users-container {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 1rem;
    margin: 1rem;
    padding: 1rem;
}
```

## Обновленный компонент Home

**src/pages/Home.tsx:**
```tsx
import React from 'react';
import { Typography, Box } from '@mui/material';
import { useAuth } from '../contexts/AuthContext';
import './Home.css';

const Home: React.FC = () => {
    const { currentUser } = useAuth();

    return (
        <Box className="home-container">
            {currentUser ? (
                <Typography variant="h3" component="h1" align="center">
                    Добро пожаловать, {currentUser.login}!
                </Typography>
            ) : (
                <Typography variant="h3" component="h1" align="center">
                    Добро пожаловать
                </Typography>
            )}
        </Box>
    );
};

export default Home;
```

**src/pages/Home.css:**
```css
.home-container {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 1rem;
    margin: 1rem;
    justify-content: center;
    align-items: center;
    min-height: 80vh;
}
```

## Компонент Auth (авторизация)

**src/pages/Auth.tsx:**
```tsx
import React, { useState } from 'react';
import {
    Container,
    Paper,
    Typography,
    TextField,
    Button,
    Box,
    IconButton,
    InputAdornment
} from '@mui/material';
import { Visibility, VisibilityOff, Login as LoginIcon } from '@mui/icons-material';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate } from 'react-router-dom';
import toast from 'react-hot-toast';
import './Auth.css';

const Auth: React.FC = () => {
    const [model, setModel] = useState({ login: '', password: '' });
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const { login } = useAuth();
    const navigate = useNavigate();

    const handleSubmit = async (e: React.FormEvent) => {
        e.preventDefault();
        
        if (!model.login || !model.password) {
            toast.error('Заполните все поля');
            return;
        }

        try {
            setLoading(true);
            const user = await login(model.login, model.password);
            if (user) {
                toast.success('Успешная авторизация!');
                navigate('/');
            }
        } catch (error: any) {
            toast.error(error.response?.data?.message || 'Ошибка авторизации');
        } finally {
            setLoading(false);
        }
    };

    const isFormValid = model.login && model.password;

    return (
        <Container maxWidth="sm" className="auth-container">
            <Paper elevation={3} className="auth-paper">
                <Typography variant="h4" component="h1" gutterBottom align="center">
                    Авторизация
                </Typography>
                
                <form onSubmit={handleSubmit} className="auth-form">
                    <TextField
                        fullWidth
                        label="Login"
                        variant="outlined"
                        value={model.login}
                        onChange={(e) => setModel({ ...model, login: e.target.value })}
                        disabled={loading}
                        autoComplete="off"
                    />
                    
                    <TextField
                        fullWidth
                        label="Password"
                        type={showPassword ? 'text' : 'password'}
                        variant="outlined"
                        value={model.password}
                        onChange={(e) => setModel({ ...model, password: e.target.value })}
                        disabled={loading}
                        autoComplete="off"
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
                    
                    <Button
                        fullWidth
                        type="submit"
                        variant="contained"
                        color="primary"
                        size="large"
                        disabled={!isFormValid || loading}
                        startIcon={<LoginIcon />}
                        className="submit-button"
                    >
                        {loading ? 'Вход...' : 'Войти'}
                    </Button>

                    <Button
                        fullWidth
                        variant="text"
                        onClick={() => navigate('/sign')}
                        disabled={loading}
                    >
                        Нет аккаунта? Зарегистрироваться
                    </Button>
                </form>
            </Paper>
        </Container>
    );
};

export default Auth;
```

**src/pages/Auth.css:**
```css
.auth-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 80vh;
}

.auth-paper {
    padding: 2rem;
    width: 100%;
    max-width: 400px;
}

.auth-form {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
    margin-top: 1rem;
}

.submit-button {
    margin-top: 0.5rem;
}

/* Стиль для disabled кнопки */
button[disabled] {
    background-color: #b7b7b7 !important;
    color: rgba(0, 0, 0, 0.26) !important;
}
```

## Компонент Sign (регистрация)

**src/pages/Sign.tsx:**
```tsx
import React, { useState } from 'react';
import {
    Container,
    Paper,
    Typography,
    TextField,
    Button,
    Box,
    IconButton,
    InputAdornment
} from '@mui/material';
import { Visibility, VisibilityOff, PersonAdd } from '@mui/icons-material';
import { useAuth } from '../contexts/AuthContext';
import { useNavigate } from 'react-router-dom';
import toast from 'react-hot-toast';
import './Sign.css';

const Sign: React.FC = () => {
    const [model, setModel] = useState({ login: '', password: '', name: '' });
    const [showPassword, setShowPassword] = useState(false);
    const [loading, setLoading] = useState(false);
    const { register } = useAuth();
    const navigate = useNavigate();

    const handleSubmit = async (e: React.FormEvent) => {
        e.preventDefault();
        
        if (!model.login || !model.password) {
            toast.error('Заполните все поля');
            return;
        }

        try {
            setLoading(true);
            await register(model);
            toast.success('Регистрация успешна! Теперь войдите в систему');
            navigate('/auth');
        } catch (error: any) {
            const errors = error.response?.data?.errors;
            if (errors) {
                Object.values(errors).forEach((err: any) => {
                    toast.error(err[0]);
                });
            } else {
                toast.error(error.response?.data?.message || 'Ошибка регистрации');
            }
        } finally {
            setLoading(false);
        }
    };

    const isFormValid = model.login && model.password;

    return (
        <Container maxWidth="sm" className="sign-container">
            <Paper elevation={3} className="sign-paper">
                <Typography variant="h4" component="h1" gutterBottom align="center">
                    Регистрация
                </Typography>
                
                <form onSubmit={handleSubmit} className="sign-form">
                    <TextField
                        fullWidth
                        label="Имя"
                        variant="outlined"
                        value={model.name}
                        onChange={(e) => setModel({ ...model, name: e.target.value })}
                        disabled={loading}
                        autoComplete="off"
                    />
                    
                    <TextField
                        fullWidth
                        label="Login"
                        variant="outlined"
                        value={model.login}
                        onChange={(e) => setModel({ ...model, login: e.target.value })}
                        disabled={loading}
                        autoComplete="off"
                    />
                    
                    <TextField
                        fullWidth
                        label="Password"
                        type={showPassword ? 'text' : 'password'}
                        variant="outlined"
                        value={model.password}
                        onChange={(e) => setModel({ ...model, password: e.target.value })}
                        disabled={loading}
                        autoComplete="off"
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
                    
                    <Button
                        fullWidth
                        type="submit"
                        variant="contained"
                        color="primary"
                        size="large"
                        disabled={!isFormValid || loading}
                        startIcon={<PersonAdd />}
                        className="submit-button"
                    >
                        {loading ? 'Регистрация...' : 'Создать аккаунт'}
                    </Button>

                    <Button
                        fullWidth
                        variant="text"
                        onClick={() => navigate('/auth')}
                        disabled={loading}
                    >
                        Уже есть аккаунт? Войти
                    </Button>
                </form>
            </Paper>
        </Container>
    );
};

export default Sign;
```

**src/pages/Sign.css:**
```css
.sign-container {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 80vh;
}

.sign-paper {
    padding: 2rem;
    width: 100%;
    max-width: 400px;
}

.sign-form {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
    margin-top: 1rem;
}

.submit-button {
    margin-top: 0.5rem;
}
```

## Обновленная маршрутизация

**src/App.tsx:**
```tsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { ThemeProvider, createTheme } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { Toaster } from 'react-hot-toast';
import { AuthProvider } from './contexts/AuthContext';
import Header from './components/Header';
import Home from './pages/Home';
import Users from './pages/Users';
import Auth from './pages/Auth';
import Sign from './pages/Sign';
import NotFound from './pages/NotFound';
import ErrorServer from './pages/ErrorServer';
import '@fontsource/roboto/300.css';
import '@fontsource/roboto/400.css';
import '@fontsource/roboto/500.css';
import '@fontsource/roboto/700.css';
import './App.css';

const theme = createTheme({
    palette: {
        primary: {
            main: '#3f51b5', // Indigo
        },
        secondary: {
            main: '#f50057',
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
            <AuthProvider>
                <Router>
                    <div className="app">
                        <Header />
                        <main className="main-content">
                            <Routes>
                                <Route path="/" element={<Home />} />
                                <Route path="/home" element={<Navigate to="/" replace />} />
                                <Route path="/users" element={<Users />} />
                                <Route path="/auth" element={<Auth />} />
                                <Route path="/sign" element={<Sign />} />
                                <Route path="/not-found" element={<NotFound />} />
                                <Route path="/error-server" element={<ErrorServer />} />
                                <Route path="*" element={<Navigate to="/not-found" replace />} />
                            </Routes>
                        </main>
                    </div>
                </Router>
            </AuthProvider>
        </ThemeProvider>
    );
}

export default App;
```

**src/App.css:**
```css
.app {
    display: flex;
    flex: 1;
    flex-direction: column;
    height: 100vh;
}

.main-content {
    flex: 1;
    display: flex;
    overflow: auto;
}
```

## Настройка темы в index.css

**src/index.css:**
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html, body, #root {
    height: 100%;
    margin: 0;
    padding: 0;
}

body {
    font-family: 'Roboto', 'Helvetica Neue', sans-serif;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
}

/* Стиль для disabled кнопок */
button[disabled] {
    background-color: #b7b7b7 !important;
    color: rgba(0, 0, 0, 0.26) !important;
    cursor: not-allowed !important;
}
```

## Команды Git

```bash
# Проверка статуса
git status

# Создание и переключение на ветку sprint5
git switch -c sprint5

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint5"

# Переключение на master
git switch master

# Ребейз sprint5 в master
git rebase sprint5
```

## Запуск приложения

```bash
# Установка зависимостей
npm install

# Запуск в режиме разработки
npm start

# Сборка для продакшн
npm run build
```

## Основные изменения в React версии:

1. **Контекст вместо сервиса**: Используем `AuthContext` вместо `@Injectable()` сервиса
2. **Хуки вместо сигналов**: `useState`, `useEffect` вместо `signal()`
3. **Условный рендеринг**: Тернарные операторы и `&&` вместо `@if`
4. **Материал-UI компоненты**: Аналоги Angular Material компонентов
5. **Навигация**: `useNavigate()` вместо `Router`
6. **Формы**: Контролируемые компоненты вместо `[(ngModel)]`

Эта реализация полностью повторяет функциональность Angular приложения с использованием React и современных практик разработки.