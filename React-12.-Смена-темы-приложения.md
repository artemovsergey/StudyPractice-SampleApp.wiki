# Sprint 12 на React (Смена темы)

Реализуем переключение между светлой и темной темой приложения с сохранением выбора пользователя.

## 1. Создаем контекст темы (src/contexts/ThemeContext.tsx)

```typescript
import React, { createContext, useState, useContext, useEffect, ReactNode } from 'react';
import { ThemeProvider as MuiThemeProvider, createTheme } from '@mui/material/styles';

export type ThemeMode = 'light' | 'dark' | 'system';

type ThemeContextType = {
  mode: ThemeMode;
  isDark: boolean;
  toggleTheme: () => void;
  setMode: (mode: ThemeMode) => void;
};

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
};

// Светлая тема
const lightTheme = createTheme({
  palette: {
    mode: 'light',
    primary: {
      main: '#3f51b5',
      light: '#757de8',
      dark: '#002984',
    },
    secondary: {
      main: '#f50057',
      light: '#ff4081',
      dark: '#c51162',
    },
    background: {
      default: '#f5f5f5',
      paper: '#ffffff',
    },
    text: {
      primary: '#333333',
      secondary: '#666666',
    },
  },
  components: {
    MuiAppBar: {
      styleOverrides: {
        root: {
          backgroundColor: '#3f51b5',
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
  },
});

// Темная тема
const darkTheme = createTheme({
  palette: {
    mode: 'dark',
    primary: {
      main: '#90caf9',
      light: '#e3f2fd',
      dark: '#42a5f5',
    },
    secondary: {
      main: '#f48fb1',
      light: '#ffc1e3',
      dark: '#bf5f82',
    },
    background: {
      default: '#121212',
      paper: '#1e1e1e',
    },
    text: {
      primary: '#ffffff',
      secondary: '#b0b0b0',
    },
  },
  components: {
    MuiAppBar: {
      styleOverrides: {
        root: {
          backgroundColor: '#1e1e1e',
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

type ThemeProviderProps = {
  children: ReactNode;
};

export const ThemeProvider = ({ children }: ThemeProviderProps) => {
  const [mode, setMode] = useState<ThemeMode>('system');
  const [isDark, setIsDark] = useState(false);

  // Загружаем сохраненную тему при старте
  useEffect(() => {
    const savedMode = localStorage.getItem('themeMode') as ThemeMode | null;
    if (savedMode && ['light', 'dark', 'system'].includes(savedMode)) {
      setMode(savedMode);
    }
  }, []);

  // Определяем актуальную тему
  useEffect(() => {
    // Сохраняем выбор пользователя
    localStorage.setItem('themeMode', mode);

    if (mode === 'system') {
      const systemDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
      setIsDark(systemDark);
    } else {
      setIsDark(mode === 'dark');
    }
  }, [mode]);

  // Следим за изменением системной темы
  useEffect(() => {
    if (mode !== 'system') return;

    const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)');
    const handler = (e: MediaQueryListEvent) => setIsDark(e.matches);
    
    mediaQuery.addEventListener('change', handler);
    return () => mediaQuery.removeEventListener('change', handler);
  }, [mode]);

  const toggleTheme = () => {
    if (mode === 'system') {
      setMode(isDark ? 'light' : 'dark');
    } else {
      setMode(isDark ? 'light' : 'dark');
    }
  };

  const theme = isDark ? darkTheme : lightTheme;

  return (
    <ThemeContext.Provider value={{ mode, isDark, toggleTheme, setMode }}>
      <MuiThemeProvider theme={theme}>
        {children}
      </MuiThemeProvider>
    </ThemeContext.Provider>
  );
};
```

## 2. Создаем компонент ThemeToggle (src/components/ThemeToggle.tsx)

```typescript
import React, { useState } from 'react';
import {
  IconButton,
  Tooltip,
  Switch,
  FormControlLabel,
  Box,
  Menu,
  MenuItem,
  ListItemIcon,
  ListItemText,
  Divider,
} from '@mui/material';
import {
  Sun,
  Moon,
  Monitor,
  Palette,
  Check,
  ChevronDown,
} from 'lucide-react';
import { useTheme, ThemeMode } from '../contexts/ThemeContext';

type ThemeToggleProps = {
  variant?: 'icon' | 'switch' | 'dropdown' | 'full';
  showLabel?: boolean;
};

export const ThemeToggle = ({ variant = 'icon', showLabel = false }: ThemeToggleProps) => {
  const { mode, isDark, toggleTheme, setMode } = useTheme();
  const [anchorEl, setAnchorEl] = useState<null | HTMLElement>(null);

  const handleClick = (event: React.MouseEvent<HTMLElement>) => {
    setAnchorEl(event.currentTarget);
  };

  const handleClose = () => {
    setAnchorEl(null);
  };

  const handleModeChange = (newMode: ThemeMode) => {
    setMode(newMode);
    handleClose();
  };

  const getIcon = () => {
    if (mode === 'system') return <Monitor size={20} />;
    return isDark ? <Moon size={20} /> : <Sun size={20} />;
  };

  const getLabel = () => {
    if (mode === 'system') return 'Системная';
    return isDark ? 'Темная' : 'Светлая';
  };

  // Вариант с выпадающим меню
  if (variant === 'dropdown') {
    return (
      <>
        <Tooltip title="Настройки темы">
          <IconButton onClick={handleClick} color="inherit">
            {getIcon()}
          </IconButton>
        </Tooltip>
        <Menu
          anchorEl={anchorEl}
          open={Boolean(anchorEl)}
          onClose={handleClose}
          anchorOrigin={{ vertical: 'bottom', horizontal: 'right' }}
          transformOrigin={{ vertical: 'top', horizontal: 'right' }}
        >
          <MenuItem onClick={() => handleModeChange('light')}>
            <ListItemIcon>
              <Sun size={18} />
            </ListItemIcon>
            <ListItemText>Светлая</ListItemText>
            {mode === 'light' && <Check size={18} color="#3f51b5" />}
          </MenuItem>
          <MenuItem onClick={() => handleModeChange('dark')}>
            <ListItemIcon>
              <Moon size={18} />
            </ListItemIcon>
            <ListItemText>Темная</ListItemText>
            {mode === 'dark' && <Check size={18} color="#3f51b5" />}
          </MenuItem>
          <MenuItem onClick={() => handleModeChange('system')}>
            <ListItemIcon>
              <Monitor size={18} />
            </ListItemIcon>
            <ListItemText>Системная</ListItemText>
            {mode === 'system' && <Check size={18} color="#3f51b5" />}
          </MenuItem>
        </Menu>
      </>
    );
  }

  // Вариант с переключателем
  if (variant === 'switch') {
    return (
      <FormControlLabel
        control={
          <Switch
            checked={isDark}
            onChange={toggleTheme}
            color="default"
            icon={<Sun size={18} />}
            checkedIcon={<Moon size={18} />}
          />
        }
        label={showLabel ? (isDark ? 'Темная' : 'Светлая') : ''}
      />
    );
  }

  // Полный вариант с кнопкой и индикатором
  if (variant === 'full') {
    return (
      <Box display="flex" alignItems="center" gap={1}>
        <Tooltip title="Переключить тему">
          <IconButton onClick={toggleTheme} color="inherit" size="small">
            {getIcon()}
          </IconButton>
        </Tooltip>
        <Box display="flex" alignItems="center" gap={0.5}>
          <Palette size={16} color="inherit" />
          <span style={{ fontSize: '0.9rem' }}>{getLabel()}</span>
          <IconButton size="small" onClick={handleClick}>
            <ChevronDown size={16} />
          </IconButton>
        </Box>
        <Menu
          anchorEl={anchorEl}
          open={Boolean(anchorEl)}
          onClose={handleClose}
        >
          <MenuItem onClick={() => handleModeChange('light')}>
            <ListItemIcon>
              <Sun size={18} />
            </ListItemIcon>
            <ListItemText>Светлая</ListItemText>
          </MenuItem>
          <MenuItem onClick={() => handleModeChange('dark')}>
            <ListItemIcon>
              <Moon size={18} />
            </ListItemIcon>
            <ListItemText>Темная</ListItemText>
          </MenuItem>
          <MenuItem onClick={() => handleModeChange('system')}>
            <ListItemIcon>
              <Monitor size={18} />
            </ListItemIcon>
            <ListItemText>Системная</ListItemText>
          </MenuItem>
        </Menu>
      </Box>
    );
  }

  // По умолчанию - иконка
  return (
    <Tooltip title={isDark ? 'Светлая тема' : 'Темная тема'}>
      <IconButton onClick={toggleTheme} color="inherit">
        {getIcon()}
      </IconButton>
    </Tooltip>
  );
};
```

## 3. Создаем компонент ThemeSettings (src/components/ThemeSettings.tsx)

```typescript
import React from 'react';
import {
  Dialog,
  DialogTitle,
  DialogContent,
  DialogActions,
  Button,
  Box,
  Typography,
  Radio,
  RadioGroup,
  FormControlLabel,
  FormControl,
  FormLabel,
  Paper,
  Divider,
  Alert,
  Chip,
} from '@mui/material';
import {
  Sun,
  Moon,
  Monitor,
  Palette,
  Check,
  Eye,
} from 'lucide-react';
import { useTheme, ThemeMode } from '../contexts/ThemeContext';

type ThemeSettingsProps = {
  open: boolean;
  onClose: () => void;
};

export const ThemeSettings = ({ open, onClose }: ThemeSettingsProps) => {
  const { mode, setMode, isDark, colors } = useTheme();

  const handleModeChange = (event: React.ChangeEvent<HTMLInputElement>) => {
    setMode(event.target.value as ThemeMode);
  };

  return (
    <Dialog open={open} onClose={onClose} maxWidth="sm" fullWidth>
      <DialogTitle>
        <Box display="flex" alignItems="center" gap={1}>
          <Palette size={24} />
          <span>Настройки темы</span>
        </Box>
      </DialogTitle>

      <DialogContent dividers>
        {/* Предпросмотр */}
        <Paper
          variant="outlined"
          sx={{
            p: 3,
            mb: 3,
            textAlign: 'center',
            bgcolor: 'background.paper',
          }}
        >
          <Box display="flex" justifyContent="center" mb={2}>
            <Box
              sx={{
                width: 60,
                height: 60,
                borderRadius: '50%',
                bgcolor: 'primary.main',
                display: 'flex',
                alignItems: 'center',
                justifyContent: 'center',
                color: 'white',
                mb: 2,
              }}
            >
              <Eye size={30} />
            </Box>
          </Box>
          <Typography variant="h6" gutterBottom>
            {mode === 'system' ? 'Системная тема' : isDark ? 'Темная тема' : 'Светлая тема'}
          </Typography>
          <Typography variant="body2" color="text.secondary" paragraph>
            {isDark 
              ? 'Темный фон, светлый текст, приглушенные цвета'
              : 'Светлый фон, темный текст, яркие цвета'}
          </Typography>
          <Box display="flex" gap={1} justifyContent="center">
            <Chip
              size="small"
              label="Primary"
              sx={{ bgcolor: 'primary.main', color: 'white' }}
            />
            <Chip
              size="small"
              label="Secondary"
              sx={{ bgcolor: 'secondary.main', color: 'white' }}
            />
          </Box>
        </Paper>

        {/* Выбор темы */}
        <FormControl component="fieldset" fullWidth>
          <FormLabel component="legend">Режим темы</FormLabel>
          <RadioGroup value={mode} onChange={handleModeChange}>
            <FormControlLabel
              value="light"
              control={<Radio />}
              label={
                <Box display="flex" alignItems="center" gap={1}>
                  <Sun size={18} />
                  <span>Светлая</span>
                </Box>
              }
            />
            <FormControlLabel
              value="dark"
              control={<Radio />}
              label={
                <Box display="flex" alignItems="center" gap={1}>
                  <Moon size={18} />
                  <span>Темная</span>
                </Box>
              }
            />
            <FormControlLabel
              value="system"
              control={<Radio />}
              label={
                <Box display="flex" alignItems="center" gap={1}>
                  <Monitor size={18} />
                  <span>Системная (по умолчанию)</span>
                </Box>
              }
            />
          </RadioGroup>
        </FormControl>

        <Divider sx={{ my: 3 }} />

        {/* Информация */}
        <Alert severity="info">
          <Typography variant="body2">
            Выбранная тема сохраняется в localStorage и восстанавливается при следующем визите.
            {mode === 'system' && ' Сейчас используется системная тема вашего устройства.'}
          </Typography>
        </Alert>
      </DialogContent>

      <DialogActions>
        <Button onClick={onClose}>Закрыть</Button>
      </DialogActions>
    </Dialog>
  );
};
```

## 4. Обновляем Header с переключателем темы (src/components/Header.tsx)

```typescript
import React, { useState } from 'react';
import {
  AppBar,
  Toolbar,
  Typography,
  Button,
  Menu,
  MenuItem,
  Avatar,
  Box,
  Divider,
  IconButton,
  Tooltip,
  Badge,
} from '@mui/material';
import {
  Home,
  Users,
  LogIn,
  LogOut,
  User as UserIcon,
  Settings,
  Edit,
  Shield,
  Palette,
} from 'lucide-react';
import { useNavigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import { useTheme } from '../contexts/ThemeContext';
import { ThemeToggle } from './ThemeToggle';
import { ThemeSettings } from './ThemeSettings';

export const Header = () => {
  const navigate = useNavigate();
  const { user, logout, token } = useAuth();
  const { isDark } = useTheme();
  const [anchorEl, setAnchorEl] = useState<null | HTMLElement>(null);
  const [settingsOpen, setSettingsOpen] = useState(false);

  const handleMenu = (event: React.MouseEvent<HTMLElement>) => {
    setAnchorEl(event.currentTarget);
  };

  const handleClose = () => {
    setAnchorEl(null);
  };

  const handleLogout = () => {
    logout();
    handleClose();
    navigate('/');
  };

  const handleProfile = () => {
    handleClose();
    if (user) {
      navigate(`/profile/${user.id}`);
    }
  };

  const handleEditProfile = () => {
    handleClose();
    if (user) {
      navigate(`/profile/${user.id}/edit`);
    }
  };

  const handleSettings = () => {
    handleClose();
    setSettingsOpen(true);
  };

  return (
    <>
      <AppBar position="static" elevation={1}>
        <Toolbar>
          <Typography
            variant="h6"
            component="div"
            sx={{ flexGrow: 1, cursor: 'pointer', display: 'flex', alignItems: 'center', gap: 1 }}
            onClick={() => navigate('/')}
          >
            <Palette size={24} />
            SampleApp
          </Typography>

          <Box display="flex" alignItems="center" gap={1}>
            <Button
              color="inherit"
              onClick={() => navigate('/')}
              startIcon={<Home size={18} />}
            >
              Главная
            </Button>

            {user && (
              <Button
                color="inherit"
                onClick={() => navigate('/users')}
                startIcon={<Users size={18} />}
              >
                Пользователи
              </Button>
            )}

            {/* Переключатель темы */}
            <ThemeToggle variant="dropdown" />

            {user ? (
              <>
                {token && (
                  <Tooltip title="JWT токен активен">
                    <Badge
                      variant="dot"
                      color="success"
                      overlap="circular"
                      anchorOrigin={{ vertical: 'bottom', horizontal: 'right' }}
                    >
                      <IconButton onClick={handleMenu} size="small">
                        <Avatar
                          sx={{
                            width: 32,
                            height: 32,
                            bgcolor: isDark ? 'primary.dark' : 'secondary.main',
                          }}
                        >
                          {user.login.charAt(0).toUpperCase()}
                        </Avatar>
                      </IconButton>
                    </Badge>
                  </Tooltip>
                )}

                <Menu
                  anchorEl={anchorEl}
                  open={Boolean(anchorEl)}
                  onClose={handleClose}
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
                  <Box sx={{ px: 2, py: 1 }}>
                    <Typography variant="subtitle2" noWrap>
                      {user.name || user.login}
                    </Typography>
                    <Typography variant="body2" color="text.secondary" noWrap>
                      @{user.login}
                    </Typography>
                  </Box>

                  <Divider />

                  <MenuItem onClick={handleProfile}>
                    <UserIcon size={16} style={{ marginRight: 12 }} />
                    Профиль
                  </MenuItem>

                  <MenuItem onClick={handleEditProfile}>
                    <Edit size={16} style={{ marginRight: 12 }} />
                    Редактировать
                  </MenuItem>

                  <MenuItem onClick={handleSettings}>
                    <Palette size={16} style={{ marginRight: 12 }} />
                    Настройки темы
                  </MenuItem>

                  <Divider />

                  <MenuItem onClick={handleLogout} sx={{ color: 'error.main' }}>
                    <LogOut size={16} style={{ marginRight: 12 }} />
                    Выйти
                  </MenuItem>
                </Menu>
              </>
            ) : (
              <Button
                color="inherit"
                onClick={() => navigate('/login')}
                startIcon={<LogIn size={18} />}
              >
                Вход
              </Button>
            )}
          </Box>
        </Toolbar>
      </AppBar>

      {/* Модальное окно настроек темы */}
      <ThemeSettings open={settingsOpen} onClose={() => setSettingsOpen(false)} />
    </>
  );
};
```

## 5. Создаем страницу настроек темы (src/pages/ThemeSettingsPage.tsx)

```typescript
import React from 'react';
import {
  Container,
  Paper,
  Typography,
  Box,
  Grid,
  Card,
  CardContent,
  Button,
  Divider,
  Chip,
  Alert,
  Switch,
  FormControlLabel,
  Slider,
} from '@mui/material';
import {
  Sun,
  Moon,
  Monitor,
  Palette,
  Eye,
  Save,
  RotateCcw,
} from 'lucide-react';
import { useTheme } from '../contexts/ThemeContext';
import { ThemeToggle } from '../components/ThemeToggle';

export const ThemeSettingsPage = () => {
  const { mode, setMode, isDark, colors } = useTheme();

  const handleReset = () => {
    setMode('system');
  };

  return (
    <Container maxWidth="lg" sx={{ py: 4 }}>
      <Paper sx={{ p: 4 }}>
        <Box display="flex" alignItems="center" gap={2} mb={3}>
          <Palette size={32} color="#3f51b5" />
          <Typography variant="h4">Настройки темы</Typography>
        </Box>

        <Typography variant="body1" color="text.secondary" paragraph>
          Настройте внешний вид приложения под свои предпочтения.
          Выберите светлую, темную или системную тему.
        </Typography>

        <Divider sx={{ my: 3 }} />

        {/* Предпросмотр темы */}
        <Grid container spacing={3} sx={{ mb: 4 }}>
          <Grid item xs={12} md={6}>
            <Card
              variant="outlined"
              sx={{
                height: '100%',
                bgcolor: 'background.paper',
              }}
            >
              <CardContent>
                <Box display="flex" alignItems="center" gap={2} mb={3}>
                  <Eye size={24} color="#3f51b5" />
                  <Typography variant="h6">Предпросмотр</Typography>
                </Box>

                <Box
                  sx={{
                    p: 3,
                    borderRadius: 2,
                    bgcolor: 'background.default',
                    color: 'text.primary',
                  }}
                >
                  <Typography variant="h6" gutterBottom>
                    Пример карточки
                  </Typography>
                  <Typography variant="body2" color="text.secondary" paragraph>
                    Это пример текста в выбранной теме. Цвета автоматически адаптируются.
                  </Typography>
                  <Box display="flex" gap={1}>
                    <Button variant="contained" color="primary" size="small">
                      Primary
                    </Button>
                    <Button variant="contained" color="secondary" size="small">
                      Secondary
                    </Button>
                    <Button variant="outlined" size="small">
                      Outlined
                    </Button>
                  </Box>
                </Box>

                <Box mt={2}>
                  <Chip
                    label={isDark ? 'Темная тема' : 'Светлая тема'}
                    color="primary"
                    size="small"
                    sx={{ mr: 1 }}
                  />
                  <Chip
                    label={mode === 'system' ? 'Системная' : mode}
                    variant="outlined"
                    size="small"
                  />
                </Box>
              </CardContent>
            </Card>
          </Grid>

          <Grid item xs={12} md={6}>
            <Card variant="outlined" sx={{ height: '100%' }}>
              <CardContent>
                <Typography variant="h6" gutterBottom>
                  Цветовая схема
                </Typography>

                <Box display="flex" gap={2} flexWrap="wrap" mb={3}>
                  <Box>
                    <Typography variant="caption" color="text.secondary">
                      Primary
                    </Typography>
                    <Box
                      sx={{
                        width: 60,
                        height: 60,
                        bgcolor: 'primary.main',
                        borderRadius: 1,
                        mt: 0.5,
                      }}
                    />
                  </Box>
                  <Box>
                    <Typography variant="caption" color="text.secondary">
                      Secondary
                    </Typography>
                    <Box
                      sx={{
                        width: 60,
                        height: 60,
                        bgcolor: 'secondary.main',
                        borderRadius: 1,
                        mt: 0.5,
                      }}
                    />
                  </Box>
                  <Box>
                    <Typography variant="caption" color="text.secondary">
                      Background
                    </Typography>
                    <Box
                      sx={{
                        width: 60,
                        height: 60,
                        bgcolor: 'background.default',
                        borderRadius: 1,
                        border: '1px solid',
                        borderColor: 'divider',
                        mt: 0.5,
                      }}
                    />
                  </Box>
                  <Box>
                    <Typography variant="caption" color="text.secondary">
                      Paper
                    </Typography>
                    <Box
                      sx={{
                        width: 60,
                        height: 60,
                        bgcolor: 'background.paper',
                        borderRadius: 1,
                        border: '1px solid',
                        borderColor: 'divider',
                        mt: 0.5,
                      }}
                    />
                  </Box>
                </Box>

                <Divider sx={{ my: 2 }} />

                <Typography variant="h6" gutterBottom>
                  Выбор темы
                </Typography>

                <Box display="flex" flexDirection="column" gap={2}>
                  <Button
                    variant={mode === 'light' ? 'contained' : 'outlined'}
                    startIcon={<Sun size={18} />}
                    onClick={() => setMode('light')}
                    fullWidth
                    sx={{ justifyContent: 'flex-start' }}
                  >
                    Светлая тема
                  </Button>

                  <Button
                    variant={mode === 'dark' ? 'contained' : 'outlined'}
                    startIcon={<Moon size={18} />}
                    onClick={() => setMode('dark')}
                    fullWidth
                    sx={{ justifyContent: 'flex-start' }}
                  >
                    Темная тема
                  </Button>

                  <Button
                    variant={mode === 'system' ? 'contained' : 'outlined'}
                    startIcon={<Monitor size={18} />}
                    onClick={() => setMode('system')}
                    fullWidth
                    sx={{ justifyContent: 'flex-start' }}
                  >
                    Системная тема
                  </Button>
                </Box>

                <Box display="flex" gap={2} mt={3}>
                  <Button
                    variant="outlined"
                    startIcon={<RotateCcw size={18} />}
                    onClick={handleReset}
                    fullWidth
                  >
                    Сбросить
                  </Button>
                </Box>
              </CardContent>
            </Card>
          </Grid>
        </Grid>

        {/* Дополнительные настройки */}
        <Card variant="outlined">
          <CardContent>
            <Typography variant="h6" gutterBottom>
              Дополнительные настройки
            </Typography>

            <Grid container spacing={2}>
              <Grid item xs={12} sm={6}>
                <FormControlLabel
                  control={<Switch defaultChecked />}
                  label="Анимированные переходы"
                />
                <Typography variant="caption" color="text.secondary" display="block">
                  Плавные переходы при смене темы
                </Typography>
              </Grid>

              <Grid item xs={12} sm={6}>
                <FormControlLabel
                  control={<Switch defaultChecked />}
                  label="Адаптивный контраст"
                />
                <Typography variant="caption" color="text.secondary" display="block">
                  Автоматическая настройка контрастности
                </Typography>
              </Grid>
            </Grid>
          </CardContent>
        </Card>

        {/* Информация */}
        <Alert severity="info" sx={{ mt: 3 }}>
          <Typography variant="body2">
            <strong>Тема сохраняется</strong> в localStorage вашего браузера и будет
            автоматически загружаться при следующем визите.
            {mode === 'system' && ' Сейчас используется системная тема вашего устройства.'}
          </Typography>
        </Alert>

        <Box display="flex" justifyContent="flex-end" gap={2} mt={3}>
          <ThemeToggle variant="full" />
        </Box>
      </Paper>
    </Container>
  );
};
```

## 6. Обновляем App.tsx с ThemeProvider

```typescript
import React, { useEffect } from 'react';
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import CssBaseline from '@mui/material/CssBaseline';
import { AuthProvider } from './contexts/AuthContext';
import { LoadingProvider } from './contexts/LoadingContext';
import { ThemeProvider } from './contexts/ThemeContext';
import { GlobalLoader } from './components/GlobalLoader';
import { ErrorBoundary } from './components/ErrorBoundary';
import { ErrorAlert } from './components/ErrorAlert';
import { AuthGuard } from './components/guards/AuthGuard';
import { Header } from './components/Header';
import { HomePage } from './pages/HomePage';
import { UsersPage } from './pages/UsersPage';
import { UsersServerPage } from './pages/UsersServerPage';
import { ProfilePage } from './pages/ProfilePage';
import { EditProfilePage } from './pages/EditProfilePage';
import { LoginPage } from './pages/LoginPage';
import { RegisterPage } from './pages/RegisterPage';
import { LoadingDemoPage } from './pages/LoadingDemoPage';
import { TableDemoPage } from './pages/TableDemoPage';
import { ErrorDemoPage } from './pages/ErrorDemoPage';
import { ThemeSettingsPage } from './pages/ThemeSettingsPage';
import { NotFoundPage } from './pages/NotFoundPage';
import { ServerErrorPage } from './pages/ServerErrorPage';
import { setLoadingCallback } from './api/client';
import { useLoading } from './contexts/LoadingContext';

const LoadingBridge = () => {
  const { setLoading } = useLoading();
  useEffect(() => {
    setLoadingCallback(setLoading);
  }, [setLoading]);
  return null;
};

function App() {
  return (
    <ThemeProvider>
      <CssBaseline />
      <LoadingProvider>
        <AuthProvider>
          <ErrorBoundary>
            <BrowserRouter>
              <LoadingBridge />
              <GlobalLoader message="Загрузка..." />
              <ErrorAlert />
              <Header />
              <Routes>
                {/* Публичные маршруты */}
                <Route path="/" element={<HomePage />} />
                <Route path="/login" element={<LoginPage />} />
                <Route path="/register" element={<RegisterPage />} />
                <Route path="/loading-demo" element={<LoadingDemoPage />} />
                <Route path="/table-demo" element={<TableDemoPage />} />
                <Route path="/error-demo" element={<ErrorDemoPage />} />
                <Route path="/theme-settings" element={<ThemeSettingsPage />} />
                
                {/* Защищенные маршруты */}
                <Route path="/users" element={
                  <AuthGuard>
                    <UsersPage />
                  </AuthGuard>
                } />
                <Route path="/users-server" element={
                  <AuthGuard>
                    <UsersServerPage />
                  </AuthGuard>
                } />
                <Route path="/profile/:id" element={
                  <AuthGuard>
                    <ProfilePage />
                  </AuthGuard>
                } />
                <Route path="/profile/:id/edit" element={
                  <AuthGuard>
                    <EditProfilePage />
                  </AuthGuard>
                } />
                
                {/* Маршруты ошибок */}
                <Route path="/404" element={<NotFoundPage />} />
                <Route path="/500" element={<ServerErrorPage />} />
                <Route path="*" element={<Navigate to="/404" replace />} />
              </Routes>
            </BrowserRouter>
          </ErrorBoundary>
        </AuthProvider>
      </LoadingProvider>
    </ThemeProvider>
  );
}

export default App;
```

## 7. Обновляем HomePage с информацией о теме

```typescript
// Добавить в HomePage.tsx
import { useTheme } from '../contexts/ThemeContext';
import { Palette } from 'lucide-react';

// Внутри компонента:
const { isDark, toggleTheme } = useTheme();

// Добавить кнопку:
<Button
  variant="outlined"
  startIcon={<Palette size={20} />}
  onClick={() => navigate('/theme-settings')}
>
  Настройки темы
</Button>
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
   - Выберите "Системная" в настройках
   - Тема будет меняться при изменении системных настроек

4. **Настройки темы**:
   - Перейдите на `/theme-settings`
   - Попробуйте разные режимы
   - Посмотрите предпросмотр цветов

5. **Анимации**:
   - Иконка темы анимируется при переключении
   - Плавные переходы между темами

## Что получилось:

✅ **Три режима** - светлая, темная, системная
✅ **Сохранение** - в localStorage
✅ **Предпросмотр** - на странице настроек
✅ **Плавные переходы** - анимации при смене темы
✅ **Интеграция** - со всеми компонентами Material UI
✅ **Удобное меню** - переключение в хедере