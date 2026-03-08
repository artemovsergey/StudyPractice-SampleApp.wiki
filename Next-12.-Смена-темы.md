В этом спринте мы реализуем переключение между светлой и темной темой приложения с сохранением выбора пользователя.

## 1. Создание контекста для управления темой

**src/contexts/ThemeContext.tsx:**
```tsx
'use client';

import React, { createContext, useState, useContext, useEffect, ReactNode } from 'react';
import { ThemeProvider as MuiThemeProvider, createTheme } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';

export type ThemeMode = 'light' | 'dark';

interface ThemeContextType {
    mode: ThemeMode;
    toggleTheme: () => void;
    setMode: (mode: ThemeMode) => void;
    isDark: boolean;
    isLight: boolean;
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

// Функция для создания темы на основе режима
const createAppTheme = (mode: ThemeMode) => {
    return createTheme({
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
            MuiButton: {
                styleOverrides: {
                    root: {
                        textTransform: 'none',
                    },
                },
            },
            MuiPaper: {
                styleOverrides: {
                    root: {
                        backgroundImage: 'none',
                    },
                },
            },
        },
    });
};

export const ThemeProvider: React.FC<ThemeProviderProps> = ({ children }) => {
    // Получаем сохраненную тему из localStorage или используем светлую по умолчанию
    const [mode, setMode] = useState<ThemeMode>('light');
    const [mounted, setMounted] = useState(false);

    // Инициализация темы только на клиенте
    useEffect(() => {
        const savedMode = localStorage.getItem('themeMode') as ThemeMode | null;
        if (savedMode && (savedMode === 'light' || savedMode === 'dark')) {
            setMode(savedMode);
        } else {
            // Проверяем системные настройки
            const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
            setMode(prefersDark ? 'dark' : 'light');
        }
        setMounted(true);
    }, []);

    // Сохраняем тему в localStorage при изменении
    useEffect(() => {
        if (mounted) {
            localStorage.setItem('themeMode', mode);
            
            // Обновляем meta theme-color для мобильных браузеров
            const metaThemeColor = document.querySelector('meta[name="theme-color"]');
            if (metaThemeColor) {
                metaThemeColor.setAttribute(
                    'content',
                    mode === 'light' ? '#3f51b5' : '#1e1e1e'
                );
            }
        }
    }, [mode, mounted]);

    const toggleTheme = () => {
        setMode(prevMode => prevMode === 'light' ? 'dark' : 'light');
    };

    // Создаем тему на основе текущего режима
    const theme = createAppTheme(mode);

    // Предотвращаем Flash of Wrong Theme
    if (!mounted) {
        return null;
    }

    return (
        <ThemeContext.Provider 
            value={{ 
                mode, 
                toggleTheme, 
                setMode,
                isDark: mode === 'dark',
                isLight: mode === 'light'
            }}
        >
            <MuiThemeProvider theme={theme}>
                <CssBaseline />
                {children}
            </MuiThemeProvider>
        </ThemeContext.Provider>
    );
};
```

## 2. Создание компонента ThemeToggle для переключения темы

**src/components/ThemeToggle.tsx:**
```tsx
'use client';

import React from 'react';
import {
    IconButton,
    Tooltip,
    Switch,
    FormControlLabel,
    Box,
    Zoom
} from '@mui/material';
import {
    Brightness4 as DarkIcon,
    Brightness7 as LightIcon,
    SettingsBrightness as SystemIcon
} from '@mui/icons-material';
import { useTheme } from '@/contexts/ThemeContext';
import './ThemeToggle.css';

interface ThemeToggleProps {
    variant?: 'icon' | 'switch' | 'both';
    showLabel?: boolean;
}

export const ThemeToggle: React.FC<ThemeToggleProps> = ({ 
    variant = 'icon',
    showLabel = false 
}) => {
    const { mode, toggleTheme, isDark } = useTheme();

    if (variant === 'switch') {
        return (
            <FormControlLabel
                control={
                    <Switch
                        checked={isDark}
                        onChange={toggleTheme}
                        color="default"
                        icon={<LightIcon fontSize="small" />}
                        checkedIcon={<DarkIcon fontSize="small" />}
                    />
                }
                label={showLabel ? (isDark ? 'Темная тема' : 'Светлая тема') : ''}
            />
        );
    }

    if (variant === 'both') {
        return (
            <Box display="flex" alignItems="center" gap={1}>
                <Tooltip title={isDark ? 'Светлая тема' : 'Темная тема'}>
                    <IconButton onClick={toggleTheme} color="inherit" className="theme-toggle-icon">
                        {isDark ? <LightIcon /> : <DarkIcon />}
                    </IconButton>
                </Tooltip>
                <FormControlLabel
                    control={
                        <Switch
                            checked={isDark}
                            onChange={toggleTheme}
                            color="default"
                        />
                    }
                    label=""
                />
            </Box>
        );
    }

    return (
        <Tooltip title={isDark ? 'Переключить на светлую тему' : 'Переключить на темную тему'}>
            <IconButton 
                onClick={toggleTheme} 
                color="inherit" 
                className="theme-toggle-icon"
                sx={{ ml: 1 }}
            >
                <Zoom in={true} key={mode}>
                    {isDark ? <LightIcon /> : <DarkIcon />}
                </Zoom>
            </IconButton>
        </Tooltip>
    );
};
```

**src/components/ThemeToggle.css:**
```css
.theme-toggle-icon {
    transition: transform 0.3s ease !important;
}

.theme-toggle-icon:hover {
    transform: rotate(180deg);
}

.theme-toggle-icon svg {
    transition: transform 0.3s ease;
}
```

## 3. Создание компонента ThemeSettings для настройки темы

**src/components/ThemeSettings.tsx:**
```tsx
'use client';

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
    Alert,
    Slider,
    Stack,
    Switch
} from '@mui/material';
import {
    Brightness4 as DarkIcon,
    Brightness7 as LightIcon,
    RestartAlt as ResetIcon,
    Palette as PaletteIcon,
    AutoAwesome as AutoAwesomeIcon
} from '@mui/icons-material';
import { useTheme, ThemeMode } from '@/contexts/ThemeContext';
import './ThemeSettings.css';

export const ThemeSettings: React.FC = () => {
    const { mode, setMode, toggleTheme, isDark } = useTheme();
    const [autoTheme, setAutoTheme] = React.useState(false);

    React.useEffect(() => {
        if (autoTheme) {
            const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
            setMode(prefersDark ? 'dark' : 'light');
        }
    }, [autoTheme, setMode]);

    const handleModeChange = (event: React.ChangeEvent<HTMLInputElement>) => {
        const newMode = event.target.value as ThemeMode;
        setMode(newMode);
        setAutoTheme(false);
    };

    const handleReset = () => {
        setMode('light');
        setAutoTheme(false);
    };

    return (
        <Paper elevation={3} className="theme-settings">
            <Box display="flex" alignItems="center" gap={1} mb={2}>
                <PaletteIcon color="primary" fontSize="large" />
                <Typography variant="h5" component="h2">
                    Настройки темы
                </Typography>
            </Box>
            
            <Divider className="divider" />
            
            {/* Превью темы */}
            <Box className="theme-preview">
                <Card variant="outlined" className={`preview-card ${mode}`}>
                    <CardContent>
                        <Box display="flex" alignItems="center" gap={2}>
                            {mode === 'light' ? (
                                <LightIcon fontSize="large" className="preview-icon light" />
                            ) : (
                                <DarkIcon fontSize="large" className="preview-icon dark" />
                            )}
                            <Box>
                                <Typography variant="h6">
                                    {mode === 'light' ? 'Светлая тема' : 'Темная тема'}
                                </Typography>
                                <Typography variant="body2" color="textSecondary">
                                    Текущий режим: {mode === 'light' ? '☀️ Светлый' : '🌙 Темный'}
                                </Typography>
                            </Box>
                        </Box>

                        <Box className="preview-colors" mt={2}>
                            <Chip 
                                label="Primary" 
                                color="primary" 
                                size="small" 
                                className="color-chip"
                            />
                            <Chip 
                                label="Secondary" 
                                color="secondary" 
                                size="small"
                                className="color-chip"
                            />
                            <Chip 
                                label="Default" 
                                variant="outlined" 
                                size="small"
                                className="color-chip"
                            />
                        </Box>
                    </CardContent>
                </Card>
            </Box>

            {/* Управление темой */}
            <FormControl component="fieldset" className="theme-control">
                <FormLabel component="legend">Выберите тему</FormLabel>
                <RadioGroup
                    value={mode}
                    onChange={handleModeChange}
                    className="theme-radio-group"
                >
                    <FormControlLabel 
                        value="light" 
                        control={<Radio />} 
                        label={
                            <Box display="flex" alignItems="center" gap={1}>
                                <LightIcon fontSize="small" />
                                <span>Светлая</span>
                            </Box>
                        } 
                    />
                    <FormControlLabel 
                        value="dark" 
                        control={<Radio />} 
                        label={
                            <Box display="flex" alignItems="center" gap={1}>
                                <DarkIcon fontSize="small" />
                                <span>Темная</span>
                            </Box>
                        } 
                    />
                </RadioGroup>
            </FormControl>

            {/* Автоматическая тема */}
            <Box className="auto-theme-control">
                <FormControlLabel
                    control={
                        <Switch
                            checked={autoTheme}
                            onChange={(e) => setAutoTheme(e.target.checked)}
                            color="primary"
                        />
                    }
                    label={
                        <Box display="flex" alignItems="center" gap={1}>
                            <AutoAwesomeIcon fontSize="small" />
                            <span>Автоматически (следовать системе)</span>
                        </Box>
                    }
                />
            </Box>

            {/* Кнопки действий */}
            <Box className="action-buttons">
                <Button
                    variant="contained"
                    color="primary"
                    onClick={toggleTheme}
                    startIcon={mode === 'light' ? <DarkIcon /> : <LightIcon />}
                    fullWidth
                >
                    Переключить на {mode === 'light' ? 'темную' : 'светлую'}
                </Button>
                
                <Button
                    variant="outlined"
                    color="secondary"
                    startIcon={<ResetIcon />}
                    onClick={handleReset}
                    fullWidth
                >
                    Сбросить на светлую
                </Button>
            </Box>

            {/* Информация */}
            <Alert severity="info" className="info-alert">
                <Typography variant="body2">
                    <strong>Тема сохраняется</strong> в localStorage и восстанавливается при перезагрузке страницы.
                    {autoTheme && ' Сейчас используется системная тема.'}
                </Typography>
            </Alert>

            {/* Демонстрация компонентов */}
            <Box className="demo-section">
                <Typography variant="h6" gutterBottom>
                    Предпросмотр компонентов
                </Typography>
                
                <Stack spacing={2}>
                    <Button variant="contained" color="primary">
                        Primary Button
                    </Button>
                    <Button variant="contained" color="secondary">
                        Secondary Button
                    </Button>
                    <Button variant="outlined">
                        Outlined Button
                    </Button>
                </Stack>
            </Box>
        </Paper>
    );
};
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
    margin-bottom: 2rem;
}

.preview-card {
    padding: 1rem;
    transition: all 0.3s ease;
}

.preview-card.light {
    background: linear-gradient(135deg, #ffffff, #f5f5f5);
}

.preview-card.dark {
    background: linear-gradient(135deg, #1e1e1e, #2d2d2d);
}

.preview-icon.light {
    color: #ffb74d;
    animation: rotateLight 4s linear infinite;
}

.preview-icon.dark {
    color: #7986cb;
    animation: rotateDark 4s linear infinite;
}

@keyframes rotateLight {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

@keyframes rotateDark {
    from { transform: rotate(360deg); }
    to { transform: rotate(0deg); }
}

.preview-colors {
    display: flex;
    gap: 0.5rem;
    flex-wrap: wrap;
}

.color-chip {
    transition: transform 0.2s ease;
}

.color-chip:hover {
    transform: scale(1.05);
}

.theme-control {
    width: 100%;
    margin-bottom: 1.5rem !important;
}

.theme-radio-group {
    display: flex !important;
    flex-direction: row !important;
    gap: 2rem;
    justify-content: center;
    margin-top: 1rem;
}

.auto-theme-control {
    margin-bottom: 1.5rem;
    padding: 1rem;
    background-color: rgba(63, 81, 181, 0.04);
    border-radius: 8px;
}

.action-buttons {
    display: flex;
    gap: 1rem;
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

.demo-section .MuiButton-root {
    margin-right: 1rem;
}

@media (max-width: 600px) {
    .theme-settings {
        padding: 1rem;
        margin: 1rem;
    }
    
    .theme-radio-group {
        flex-direction: column !important;
        gap: 0.5rem;
        align-items: flex-start;
    }
    
    .action-buttons {
        flex-direction: column;
    }
}
```

## 4. Обновление компонента Header с переключателем темы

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
    Chip,
    Tooltip
} from '@mui/material';
import {
    Home as HomeIcon,
    People as PeopleIcon,
    Login as LoginIcon,
    Logout as LogoutIcon,
    AccountCircle as AccountCircleIcon,
    Edit as EditIcon,
    BugReport as BugReportIcon,
    Palette as PaletteIcon
} from '@mui/icons-material';
import { useAuth } from '@/contexts/AuthContext';
import { useTheme } from '@/contexts/ThemeContext';
import { ThemeToggle } from '@/components/ThemeToggle';
import './Header.css';

const Header: React.FC = () => {
    const pathname = usePathname();
    const router = useRouter();
    const { currentUser, logout } = useAuth();
    const { isDark } = useTheme();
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

    const handleThemeSettings = () => {
        router.push('/theme-settings');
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

                    <Button
                        component={Link}
                        href="/error-demo"
                        color="inherit"
                        startIcon={<BugReportIcon />}
                        className={pathname === '/error-demo' ? 'active' : ''}
                    >
                        Ошибки
                    </Button>

                    <Button
                        component={Link}
                        href="/theme-settings"
                        color="inherit"
                        startIcon={<PaletteIcon />}
                        className={pathname === '/theme-settings' ? 'active' : ''}
                    >
                        Тема
                    </Button>
                </Box>

                <Box className="user-section">
                    {/* Переключатель темы */}
                    <ThemeToggle variant="icon" />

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
                                <MenuItem onClick={handleThemeSettings}>
                                    <PaletteIcon fontSize="small" sx={{ mr: 1.5 }} />
                                    Настройки темы
                                </MenuItem>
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

## 5. Создание страницы настроек темы

**src/app/theme-settings/page.tsx:**
```tsx
'use client';

import React from 'react';
import {
    Container,
    Typography,
    Box,
    Paper,
    Grid,
    Card,
    CardContent,
    Button
} from '@mui/material';
import Link from 'next/link';
import {
    ArrowBack as ArrowBackIcon,
    Palette as PaletteIcon
} from '@mui/icons-material';
import { ThemeSettings } from '@/components/ThemeSettings';
import { useTheme } from '@/contexts/ThemeContext';
import './theme-settings.css';

const ThemeSettingsPage: React.FC = () => {
    const { mode, isDark } = useTheme();

    return (
        <Container maxWidth="lg" className="theme-settings-page">
            <Box display="flex" alignItems="center" gap={2} mb={3}>
                <Button
                    component={Link}
                    href="/"
                    startIcon={<ArrowBackIcon />}
                    variant="outlined"
                >
                    Назад
                </Button>
                <Typography variant="h4" component="h1">
                    Настройки темы
                </Typography>
            </Box>

            <Grid container spacing={3}>
                <Grid item xs={12} md={8}>
                    <ThemeSettings />
                </Grid>

                <Grid item xs={12} md={4}>
                    <Paper elevation={3} className="info-panel">
                        <Typography variant="h6" gutterBottom>
                            <PaletteIcon sx={{ mr: 1, verticalAlign: 'middle' }} />
                            Информация
                        </Typography>
                        
                        <Card variant="outlined" className="info-card">
                            <CardContent>
                                <Typography variant="body2" paragraph>
                                    <strong>Текущая тема:</strong>{' '}
                                    <Chip 
                                        label={mode === 'light' ? 'Светлая' : 'Темная'}
                                        color={isDark ? 'secondary' : 'primary'}
                                        size="small"
                                    />
                                </Typography>
                                
                                <Typography variant="body2" paragraph>
                                    <strong>Особенности:</strong>
                                </Typography>
                                
                                <ul className="features-list">
                                    <li>Автоматическое сохранение в localStorage</li>
                                    <li>Следование системным настройкам</li>
                                    <li>Плавные анимации перехода</li>
                                    <li>Адаптация всех компонентов Material UI</li>
                                    <li>Поддержка светлой и темной темы</li>
                                </ul>

                                <Typography variant="body2" color="textSecondary" sx={{ mt: 2 }}>
                                    Тема применяется ко всем страницам и компонентам приложения.
                                </Typography>
                            </CardContent>
                        </Card>

                        <Box className="theme-preview-mini" mt={2}>
                            <Typography variant="subtitle2" gutterBottom>
                                Предпросмотр:
                            </Typography>
                            <Box 
                                className={`mini-preview ${mode}`}
                                sx={{
                                    bgcolor: 'background.paper',
                                    color: 'text.primary',
                                    p: 2,
                                    borderRadius: 1
                                }}
                            >
                                <Box display="flex" gap={1}>
                                    <Box className="preview-dot primary" />
                                    <Box className="preview-dot secondary" />
                                    <Box className="preview-dot text" />
                                </Box>
                                <Typography variant="caption" display="block" sx={{ mt: 1 }}>
                                    Пример текста в выбранной теме
                                </Typography>
                            </Box>
                        </Box>
                    </Paper>
                </Grid>
            </Grid>
        </Container>
    );
};

export default ThemeSettingsPage;
```

**src/app/theme-settings/theme-settings.css:**
```css
.theme-settings-page {
    flex: 1;
    padding: 2rem 1rem;
    min-height: calc(100vh - 64px);
}

.info-panel {
    padding: 1.5rem;
    border-radius: 16px !important;
    position: sticky;
    top: 2rem;
}

.info-card {
    margin-top: 1rem;
}

.features-list {
    margin: 0.5rem 0 0 1.2rem;
    padding: 0;
}

.features-list li {
    margin: 0.25rem 0;
    font-size: 0.9rem;
    color: #666;
}

.theme-preview-mini {
    margin-top: 1.5rem;
}

.mini-preview {
    transition: all 0.3s ease;
    border: 1px solid rgba(0, 0, 0, 0.12);
}

.mini-preview.light {
    background-color: #ffffff;
}

.mini-preview.dark {
    background-color: #1e1e1e;
}

.preview-dot {
    width: 24px;
    height: 24px;
    border-radius: 50%;
}

.preview-dot.primary {
    background-color: #3f51b5;
}

.preview-dot.secondary {
    background-color: #f50057;
}

.preview-dot.text {
    background-color: #666;
}

.mini-preview.dark .preview-dot.primary {
    background-color: #90caf9;
}

.mini-preview.dark .preview-dot.secondary {
    background-color: #f48fb1;
}

.mini-preview.dark .preview-dot.text {
    background-color: #999;
}

@media (max-width: 600px) {
    .theme-settings-page {
        padding: 1rem 0.5rem;
    }
    
    .info-panel {
        position: static;
        margin-top: 1rem;
    }
}
```

## 6. Обновление корневого макета с ThemeProvider

**src/app/layout.tsx:**
```tsx
import type { Metadata } from 'next';
import { Roboto } from 'next/font/google';
import { AppRouterCacheProvider } from '@mui/material-nextjs/v14-appRouter';
import { Toaster } from 'react-hot-toast';
import { ThemeProvider } from '@/contexts/ThemeContext';
import { AuthProvider } from '@/contexts/AuthContext';
import { LoadingProvider } from '@/contexts/LoadingContext';
import { ErrorBoundary } from '@/components/ErrorBoundary';
import Header from '@/components/Header';
import LoadingSpinner from '@/components/LoadingSpinner';
import './globals.css';

const roboto = Roboto({
    weight: ['300', '400', '500', '700'],
    subsets: ['latin', 'cyrillic'],
    display: 'swap',
    variable: '--font-roboto',
});

export const metadata: Metadata = {
    title: 'SampleApp Next.js',
    description: 'Демонстрационное приложение на Next.js',
};

export default function RootLayout({
    children,
}: {
    children: React.ReactNode;
}) {
    return (
        <html lang="ru" className={roboto.variable}>
            <head>
                <meta name="theme-color" content="#3f51b5" />
            </head>
            <body>
                <AppRouterCacheProvider>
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
                                <ErrorBoundary>
                                    <div className="app">
                                        <LoadingSpinner />
                                        <Header />
                                        <main className="main-content">
                                            {children}
                                        </main>
                                    </div>
                                </ErrorBoundary>
                            </AuthProvider>
                        </LoadingProvider>
                    </ThemeProvider>
                </AppRouterCacheProvider>
            </body>
        </html>
    );
}
```

## 7. Обновление глобальных стилей

**src/app/globals.css:**
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html,
body {
    height: 100%;
    font-family: var(--font-roboto), sans-serif;
    transition: background-color 0.3s ease, color 0.3s ease;
}

.app {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.main-content {
    flex: 1;
    display: flex;
    flex-direction: column;
    transition: background-color 0.3s ease;
}

/* Плавные переходы для всех элементов */
* {
    transition: background-color 0.3s ease,
                border-color 0.3s ease,
                color 0.3s ease,
                fill 0.3s ease,
                stroke 0.3s ease,
                box-shadow 0.3s ease;
}

/* Стили для скроллбара в светлой теме */
:root {
    --scrollbar-track: #f1f1f1;
    --scrollbar-thumb: #3f51b5;
    --scrollbar-thumb-hover: #303f9f;
}

/* Стили для скроллбара в темной теме */
[data-theme='dark'] {
    --scrollbar-track: #2d2d2d;
    --scrollbar-thumb: #90caf9;
    --scrollbar-thumb-hover: #64b5f6;
}

::-webkit-scrollbar {
    width: 8px;
    height: 8px;
}

::-webkit-scrollbar-track {
    background: var(--scrollbar-track);
}

::-webkit-scrollbar-thumb {
    background: var(--scrollbar-thumb);
    border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
    background: var(--scrollbar-thumb-hover);
}

/* Анимации */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.fade-in {
    animation: fadeIn 0.3s ease-in-out;
}

@keyframes spin {
    from {
        transform: rotate(0deg);
    }
    to {
        transform: rotate(360deg);
    }
}

.spin {
    animation: spin 1s linear infinite;
}

/* Утилиты */
.no-transition {
    transition: none !important;
}

.text-center {
    text-align: center;
}

.mt-2 {
    margin-top: 1rem;
}

.mb-2 {
    margin-bottom: 1rem;
}

.p-2 {
    padding: 1rem;
}
```

## 8. Создание хука для использования темы в компонентах

**src/hooks/useThemeStyles.ts:**
```tsx
'use client';

import { useTheme } from '@/contexts/ThemeContext';
import { useMemo } from 'react';

export const useThemeStyles = () => {
    const { mode, isDark } = useTheme();

    const styles = useMemo(() => ({
        gradient: isDark 
            ? 'linear-gradient(135deg, #1e1e1e 0%, #2d2d2d 100%)'
            : 'linear-gradient(135deg, #f5f5f5 0%, #ffffff 100%)',
        
        cardStyle: {
            backgroundColor: isDark ? '#1e1e1e' : '#ffffff',
            borderColor: isDark ? '#333333' : '#e0e0e0',
        },
        
        textPrimary: {
            color: isDark ? '#ffffff' : '#000000',
        },
        
        textSecondary: {
            color: isDark ? '#999999' : '#666666',
        },
        
        borderColor: isDark ? '#333333' : '#e0e0e0',
        
        boxShadow: isDark
            ? '0 4px 20px rgba(0, 0, 0, 0.4)'
            : '0 4px 20px rgba(0, 0, 0, 0.1)',
    }), [isDark]);

    return styles;
};
```

## 9. Обновление страницы Home с отображением текущей темы

**src/app/home/page.tsx:**
```tsx
'use client';

import React from 'react';
import Link from 'next/link';
import { Container, Typography, Box, Paper, Button, Avatar, Chip, Divider, Card, CardContent } from '@mui/material';
import { useAuth } from '@/contexts/AuthContext';
import { useTheme } from '@/contexts/ThemeContext';
import { ThemeToggle } from '@/components/ThemeToggle';
import { 
    Person as PersonIcon, 
    TableChart as TableIcon,
    Storage as StorageIcon,
    Palette as PaletteIcon,
    Brightness4 as DarkIcon,
    Brightness7 as LightIcon
} from '@mui/icons-material';
import './home.css';

const HomePage: React.FC = () => {
    const { currentUser } = useAuth();
    const { mode, toggleTheme, isDark } = useTheme();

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

                        <Box display="flex" gap={1} justifyContent="center" mb={3}>
                            <Chip
                                icon={isDark ? <DarkIcon /> : <LightIcon />}
                                label={isDark ? 'Темная тема' : 'Светлая тема'}
                                color="primary"
                                variant="outlined"
                                onClick={toggleTheme}
                                clickable
                            />
                        </Box>

                        <Divider sx={{ my: 3 }} />

                        <Typography variant="h5" gutterBottom align="center">
                            Навигация
                        </Typography>

                        <Box display="flex" gap={2} flexWrap="wrap" justifyContent="center">
                            <Button
                                variant="contained"
                                color="primary"
                                startIcon={<PersonIcon />}
                                component={Link}
                                href={`/users/${currentUser.id}`}
                            >
                                Мой профиль
                            </Button>
                            <Button
                                variant="outlined"
                                color="primary"
                                startIcon={<TableIcon />}
                                component={Link}
                                href="/users"
                            >
                                Пользователи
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
                            <Button
                                variant="outlined"
                                color="info"
                                startIcon={<PaletteIcon />}
                                component={Link}
                                href="/theme-settings"
                            >
                                Настройки темы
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
                        
                        <Box display="flex" gap={1} justifyContent="center" mb={4}>
                            <Chip
                                icon={isDark ? <DarkIcon /> : <LightIcon />}
                                label={isDark ? 'Темная тема' : 'Светлая тема'}
                                color="primary"
                                variant="outlined"
                                onClick={toggleTheme}
                                clickable
                            />
                        </Box>

                        <Box display="flex" gap={2} justifyContent="center">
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

1. **Переключение темы**:
   - Нажмите на иконку темы в хедере
   - Тема должна плавно измениться
   - Все цвета должны адаптироваться

2. **Сохранение темы**:
   - Переключите тему на темную
   - Обновите страницу
   - Тема должна остаться темной

3. **Системная тема**:
   - В настройках включите "Автоматически"
   - Тема будет меняться при изменении системных настроек

4. **Страница настроек**:
   - Перейдите на `/theme-settings`
   - Попробуйте переключать тему радио-кнопками
   - Нажмите кнопки для переключения и сброса

5. **Анимации**:
   - Иконка темы вращается при переключении
   - Все элементы плавно меняют цвета

## Сравнение Angular vs Next.js подходов для смены темы

| Angular | Next.js |
|---------|---------|
| CSS классы для переключения | Material UI `ThemeProvider` |
| `localStorage` для сохранения | `localStorage` + `useEffect` |
| `(click)` обработчик | `onClick` + контекст |
| Динамическая смена темы | `ThemeContext` провайдер |
| `@angular/material` темы | Material UI `createTheme` |
| `Renderer2` для классов | CSS-in-JS через MUI |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint12
git checkout -b sprint12

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint12: Смена темы приложения"

# Переключение на master
git checkout master

# Ребейз sprint12 в master
git rebase sprint12
```

Эта реализация полностью воспроизводит функциональность Angular на Next.js с:
- Переключением между светлой и темной темой
- Сохранением выбранной темы в localStorage
- Плавными анимациями при переключении
- Поддержкой системных настроек
- Страницей настроек с предпросмотром
- Интеграцией со всеми компонентами Material UI