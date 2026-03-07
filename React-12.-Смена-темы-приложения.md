# Sprint 11: Смена темы приложения на React

В этом спринте мы реализуем переключение между светлой и темной темой приложения с использованием Material UI и React Context.

## 1. Создание контекста для управления темой

**src/contexts/ThemeContext.tsx:**
```tsx
import React, { createContext, useState, useContext, useEffect, ReactNode } from 'react';
import { ThemeProvider as MuiThemeProvider, createTheme } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';

type ThemeMode = 'light' | 'dark';

interface ThemeContextType {
    mode: ThemeMode;
    toggleTheme: () => void;
    setMode: (mode: ThemeMode) => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export const useTheme = () => {
    const context = useContext(ThemeContext);
    if (!context) {
        throw new Error('useTheme must be used within a ThemeProvider');
    }
    return context;
};

interface ThemeProviderProps {
    children: ReactNode;
}

export const ThemeProvider: React.FC<ThemeProviderProps> = ({ children }) => {
    // Получаем сохраненную тему из localStorage или используем светлую по умолчанию
    const [mode, setMode] = useState<ThemeMode>(() => {
        const savedMode = localStorage.getItem('themeMode');
        return (savedMode as ThemeMode) || 'light';
    });

    // Сохраняем тему в localStorage при изменении
    useEffect(() => {
        localStorage.setItem('themeMode', mode);
    }, [mode]);

    const toggleTheme = () => {
        setMode(prevMode => prevMode === 'light' ? 'dark' : 'light');
    };

    // Создаем тему на основе текущего режима
    const theme = createTheme({
        palette: {
            mode,
            primary: {
                main: mode === 'light' ? '#3f51b5' : '#90caf9',
            },
            secondary: {
                main: mode === 'light' ? '#f50057' : '#f48fb1',
            },
            background: {
                default: mode === 'light' ? '#f5f5f5' : '#121212',
                paper: mode === 'light' ? '#ffffff' : '#1e1e1e',
            },
        },
        typography: {
            fontFamily: 'Roboto, "Helvetica Neue", sans-serif',
        },
        components: {
            MuiAppBar: {
                styleOverrides: {
                    root: {
                        backgroundColor: mode === 'light' ? '#3f51b5' : '#1e1e1e',
                    },
                },
            },
        },
    });

    return (
        <ThemeContext.Provider value={{ mode, toggleTheme, setMode }}>
            <MuiThemeProvider theme={theme}>
                <CssBaseline />
                {children}
            </MuiThemeProvider>
        </ThemeContext.Provider>
    );
};
```

## 2. Обновление App.tsx с использованием ThemeProvider

**src/App.tsx:**
```tsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { Toaster } from 'react-hot-toast';
import { AuthProvider } from './contexts/AuthContext';
import { LoadingProvider } from './contexts/LoadingContext';
import { ThemeProvider } from './contexts/ThemeContext';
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

function App() {
    return (
        <ThemeProvider>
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

## 3. Обновление Header с переключателем темы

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
    Divider,
    Switch,
    FormControlLabel
} from '@mui/material';
import {
    Home as HomeIcon,
    People as PeopleIcon,
    Login as LoginIcon,
    Logout as LogoutIcon,
    AccountCircle as AccountCircleIcon,
    Edit as EditIcon,
    Brightness4 as Brightness4Icon,
    Brightness7 as Brightness7Icon
} from '@mui/icons-material';
import { useAuth } from '../contexts/AuthContext';
import { useTheme } from '../contexts/ThemeContext';
import { useGlobalLoading } from '../hooks/useLoading';
import './Header.css';

const Header: React.FC = () => {
    const navigate = useNavigate();
    const { currentUser, logout } = useAuth();
    const { mode, toggleTheme } = useTheme();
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
        <AppBar position="static" color="primary" className="app-bar">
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
                    {/* Переключатель темы */}
                    <Tooltip title={mode === 'light' ? 'Переключить на темную тему' : 'Переключить на светлую тему'}>
                        <IconButton color="inherit" onClick={toggleTheme} className="theme-toggle">
                            {mode === 'light' ? <Brightness4Icon /> : <Brightness7Icon />}
                        </IconButton>
                    </Tooltip>

                    {currentUser ? (
                        <>
                            <Tooltip title="Профиль">
                                <IconButton
                                    onClick={handleMenuClick}
                                    size="small"
                                    className="avatar-button"
                                    aria-controls={open ? 'account-menu' : undefined}
                                    aria-haspopup="true"
                                    aria-expanded={open ? 'true' : undefined}
                                >
                                    <Avatar 
                                        sx={{ 
                                            width: 32, 
                                            height: 32, 
                                            bgcolor: mode === 'light' ? 'secondary.main' : 'primary.main' 
                                        }}
                                    >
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
                                PaperProps={{
                                    sx: {
                                        mt: 1.5,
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
                                <MenuItem onClick={handleLogout}>
                                    <LogoutIcon fontSize="small" sx={{ mr: 1.5 }} />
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

## 4. Обновление стилей Header

**src/components/Header.css:**
```css
.app-bar {
    transition: background-color 0.3s ease;
}

.toolbar {
    display: flex;
    justify-content: space-between;
}

.nav-buttons {
    display: flex;
    gap: 0.5rem;
}

.theme-toggle {
    animation: rotate 0.3s ease;
}

.theme-toggle:hover {
    transform: rotate(15deg);
    transition: transform 0.3s ease;
}

.avatar-button {
    transition: transform 0.2s ease;
}

.avatar-button:hover {
    transform: scale(1.1);
}

@keyframes rotate {
    from {
        transform: rotate(0deg);
    }
    to {
        transform: rotate(360deg);
    }
}

/* Адаптивность */
@media (max-width: 600px) {
    .nav-buttons {
        gap: 0.25rem;
    }
    
    .nav-buttons button {
        min-width: 40px;
        padding: 6px 8px;
    }
}
```

## 5. Создание компонента ThemeSettings для демонстрации

**src/components/ThemeSettings.tsx:**
```tsx
import React from 'react';
import {
    Paper,
    Typography,
    Box,
    FormControl,
    FormLabel,
    RadioGroup,
    FormControlLabel,
    Radio,
    Button,
    Divider,
    Chip,
    Card,
    CardContent,
    Alert
} from '@mui/material';
import {
    Brightness4 as DarkIcon,
    Brightness7 as LightIcon,
    RestartAlt as ResetIcon
} from '@mui/icons-material';
import { useTheme } from '../contexts/ThemeContext';
import './ThemeSettings.css';

const ThemeSettings: React.FC = () => {
    const { mode, setMode, toggleTheme } = useTheme();

    return (
        <Paper elevation={3} className="theme-settings">
            <Typography variant="h5" component="h2" gutterBottom>
                Настройки темы
            </Typography>
            
            <Divider className="divider" />
            
            <Box className="theme-preview">
                <Box className={`theme-indicator ${mode}`}>
                    {mode === 'light' ? (
                        <LightIcon fontSize="large" />
                    ) : (
                        <DarkIcon fontSize="large" />
                    )}
                    <Chip 
                        label={mode === 'light' ? 'Светлая тема' : 'Темная тема'}
                        color="primary"
                        variant="outlined"
                    />
                </Box>
            </Box>

            <FormControl component="fieldset" className="theme-control">
                <FormLabel component="legend">Выберите тему</FormLabel>
                <RadioGroup
                    row
                    value={mode}
                    onChange={(e) => setMode(e.target.value as 'light' | 'dark')}
                >
                    <FormControlLabel 
                        value="light" 
                        control={<Radio />} 
                        label={
                            <Box display="flex" alignItems="center" gap={1}>
                                <LightIcon fontSize="small" />
                                Светлая
                            </Box>
                        } 
                    />
                    <FormControlLabel 
                        value="dark" 
                        control={<Radio />} 
                        label={
                            <Box display="flex" alignItems="center" gap={1}>
                                <DarkIcon fontSize="small" />
                                Темная
                            </Box>
                        } 
                    />
                </RadioGroup>
            </FormControl>

            <Box className="action-buttons">
                <Button
                    variant="contained"
                    color="primary"
                    onClick={toggleTheme}
                    startIcon={mode === 'light' ? <DarkIcon /> : <LightIcon />}
                >
                    Переключить на {mode === 'light' ? 'темную' : 'светлую'}
                </Button>
                
                <Button
                    variant="outlined"
                    color="secondary"
                    startIcon={<ResetIcon />}
                    onClick={() => setMode('light')}
                >
                    Сбросить на светлую
                </Button>
            </Box>

            <Alert severity="info" className="info-alert">
                Тема сохраняется в localStorage и восстанавливается при перезагрузке страницы
            </Alert>

            {/* Демонстрация компонентов в разных темах */}
            <Box className="demo-section">
                <Typography variant="h6" gutterBottom>
                    Предпросмотр компонентов
                </Typography>
                
                <Card variant="outlined">
                    <CardContent>
                        <Typography variant="h6" gutterBottom>
                            Карточка демонстрации
                        </Typography>
                        <Typography variant="body2" color="textSecondary" paragraph>
                            Этот текст адаптируется под выбранную тему.
                        </Typography>
                        <Box display="flex" gap={1}>
                            <Chip label="Primary" color="primary" size="small" />
                            <Chip label="Secondary" color="secondary" size="small" />
                            <Chip label="Default" variant="outlined" size="small" />
                        </Box>
                    </CardContent>
                </Card>
            </Box>
        </Paper>
    );
};

export default ThemeSettings;
```

**src/components/ThemeSettings.css:**
```css
.theme-settings {
    padding: 2rem;
    max-width: 600px;
    margin: 2rem auto;
    border-radius: 16px !important;
}

.divider {
    margin: 1.5rem 0 !important;
}

.theme-preview {
    display: flex;
    justify-content: center;
    margin-bottom: 2rem;
}

.theme-indicator {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    padding: 2rem;
    border-radius: 12px;
    background-color: rgba(0, 0, 0, 0.04);
    transition: all 0.3s ease;
}

.theme-indicator.light {
    background-color: rgba(63, 81, 181, 0.08);
}

.theme-indicator.dark {
    background-color: rgba(144, 202, 249, 0.08);
}

.theme-control {
    width: 100%;
    margin-bottom: 2rem !important;
}

.action-buttons {
    display: flex;
    gap: 1rem;
    justify-content: center;
    margin-bottom: 1.5rem;
    flex-wrap: wrap;
}

.info-alert {
    margin-bottom: 2rem !important;
}

.demo-section {
    margin-top: 2rem;
    padding: 1rem;
    border-radius: 8px;
    background-color: rgba(0, 0, 0, 0.02);
}

/* Адаптивность */
@media (max-width: 600px) {
    .theme-settings {
        padding: 1rem;
        margin: 1rem;
    }
    
    .action-buttons {
        flex-direction: column;
    }
    
    .action-buttons button {
        width: 100%;
    }
}
```

## 6. Создание страницы настроек темы

**src/pages/ThemeDemo.tsx:**
```tsx
import React from 'react';
import { Container, Typography, Box } from '@mui/material';
import ThemeSettings from '../components/ThemeSettings';
import './ThemeDemo.css';

const ThemeDemo: React.FC = () => {
    return (
        <Container maxWidth="lg" className="theme-demo-container">
            <Box className="theme-demo-header">
                <Typography variant="h3" component="h1" gutterBottom>
                    Демонстрация смены темы
                </Typography>
                <Typography variant="subtitle1" color="textSecondary">
                    Нажмите на переключатель в хедере или настройте тему ниже
                </Typography>
            </Box>
            
            <ThemeSettings />
        </Container>
    );
};

export default ThemeDemo;
```

**src/pages/ThemeDemo.css:**
```css
.theme-demo-container {
    flex: 1;
    padding: 2rem 1rem;
}

.theme-demo-header {
    text-align: center;
    margin-bottom: 2rem;
    padding: 2rem 0;
    background: linear-gradient(135deg, rgba(63, 81, 181, 0.1) 0%, rgba(245, 0, 87, 0.1) 100%);
    border-radius: 16px;
}

/* Анимация перехода темы */
* {
    transition: background-color 0.3s ease, color 0.3s ease, border-color 0.3s ease;
}

/* Адаптивность */
@media (max-width: 600px) {
    .theme-demo-container {
        padding: 1rem 0.5rem;
    }
    
    .theme-demo-header {
        padding: 1rem;
    }
    
    .theme-demo-header h1 {
        font-size: 2rem;
    }
}
```

## 7. Добавление маршрута для демонстрации темы

**src/App.tsx (добавить маршрут):**
```tsx
// Добавить импорт
import ThemeDemo from './pages/ThemeDemo';

// Добавить в Routes
<Route path="/theme-demo" element={<ThemeDemo />} />
```

## 8. Обновление компонента Home с информацией о теме

**src/pages/Home.tsx:**
```tsx
import React from 'react';
import { Typography, Box, Paper, Chip, Button } from '@mui/material';
import { useAuth } from '../contexts/AuthContext';
import { useTheme } from '../contexts/ThemeContext';
import { useNavigate } from 'react-router-dom';
import { Brightness4, Brightness7, Palette as PaletteIcon } from '@mui/icons-material';
import './Home.css';

const Home: React.FC = () => {
    const { currentUser } = useAuth();
    const { mode, toggleTheme } = useTheme();
    const navigate = useNavigate();

    return (
        <Box className="home-container">
            <Paper elevation={3} className="home-paper">
                {currentUser ? (
                    <>
                        <Typography variant="h3" component="h1" gutterBottom>
                            Добро пожаловать, {currentUser.login}!
                        </Typography>
                        <Box mt={2} display="flex" gap={2} justifyContent="center" flexWrap="wrap">
                            <Chip 
                                label={`ID: ${currentUser.id}`} 
                                color="primary" 
                                variant="outlined" 
                            />
                            <Chip 
                                label="JWT токен активен" 
                                color="success" 
                                variant="outlined" 
                            />
                            <Chip 
                                icon={mode === 'light' ? <Brightness7 /> : <Brightness4 />}
                                label={mode === 'light' ? 'Светлая тема' : 'Темная тема'} 
                                color="secondary" 
                                variant="outlined"
                                onClick={toggleTheme}
                                clickable
                            />
                        </Box>
                    </>
                ) : (
                    <>
                        <Typography variant="h3" component="h1" align="center" gutterBottom>
                            Добро пожаловать
                        </Typography>
                        <Box mt={3} display="flex" gap={2} justifyContent="center">
                            <Button
                                variant="contained"
                                color="primary"
                                startIcon={<PaletteIcon />}
                                onClick={() => navigate('/theme-demo')}
                            >
                                Посмотреть демо темы
                            </Button>
                            <Button
                                variant="outlined"
                                color="primary"
                                startIcon={mode === 'light' ? <Brightness4 /> : <Brightness7 />}
                                onClick={toggleTheme}
                            >
                                {mode === 'light' ? 'Темная тема' : 'Светлая тема'}
                            </Button>
                        </Box>
                    </>
                )}
            </Paper>
        </Box>
    );
};

export default Home;
```

## Тестирование функциональности

1. **Переключение темы**:
   - Нажмите на иконку солнца/луны в хедере
   - Тема должна плавно измениться
   - Цвета компонентов должны адаптироваться

2. **Сохранение темы**:
   - Переключите тему на темную
   - Обновите страницу
   - Тема должна остаться темной (сохранение в localStorage)

3. **Настройки темы**:
   - Перейдите на страницу `/theme-demo`
   - Попробуйте переключать тему радио-кнопками
   - Нажмите кнопки для переключения и сброса

4. **Адаптивность компонентов**:
   - Текст и фон должны быть читаемы в обеих темах
   - Цвета primary/secondary должны адаптироваться

## Сравнение Angular vs React подходов для смены темы

| Angular | React |
|---------|-------|
| `@angular/material` темы | Material UI `ThemeProvider` |
| CSS классы для переключения | `createTheme` с режимом `mode` |
| `localStorage` для сохранения | `localStorage` + `useEffect` |
| `(click)` обработчик | `onClick` + контекст |
| Динамическая смена темы | `ThemeContext` провайдер |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint11
git switch -c sprint11

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint11: Смена темы приложения"

# Переключение на master
git switch master

# Ребейз sprint11 в master
git rebase sprint11
```

Эта реализация полностью повторяет функциональность смены темы с:
- Переключением между светлой и темной темой
- Сохранением выбранной темы в localStorage
- Плавными анимациями при переключении
- Адаптацией цветов всех компонентов Material UI
- Демонстрационной страницей с настройками темы