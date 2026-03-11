## 1. Создание проекта

```bash
npm create vite@latest sprint1-react -- --template react-ts
cd sprint1-react
npm install
npm install axios @tanstack/react-query @mui/material @emotion/react @emotion/styled lucide-react react-router-dom
```

## 2. Структура (очень простая)

```
src/
├── api/          # запросы к API
├── components/   # компоненты
├── pages/        # страницы
├── App.tsx       # главный компонент
└── main.tsx
```

## 3. Типы (src/types.ts)

```typescript
export type User = {
  id: number;
  name: string;
  login?: string;
};
```

## 4. API (src/api/users.ts)

```typescript
import axios from 'axios';

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:5071/api/v1';

export const getUsers = async () => {
  const response = await axios.get(`${API_URL}/Users`);
  return response.data;
};
```

## 5. Хук для пользователей (src/hooks/useUsers.ts)

```typescript
import { useState, useEffect } from 'react';
import { getUsers } from '../api/users';
import { User } from '../types';

export const useUsers = () => {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const loadUsers = async () => {
    try {
      setLoading(true);
      setError(null);
      const data = await getUsers();
      setUsers(data);
    } catch (err) {
      setError('Не удалось загрузить пользователей');
      console.error(err);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    loadUsers();
  }, []);

  return {
    users,
    loading,
    error,
    refetch: loadUsers,
    totalCount: users.length,
  };
};
```

## 6. Компонент Header (src/components/Header.tsx)

```typescript
import React from 'react';
import { AppBar, Toolbar, Typography, Button } from '@mui/material';
import { Home, Users } from 'lucide-react';
import { useNavigate } from 'react-router-dom';

export const Header = () => {
  const navigate = useNavigate();

  return (
    <AppBar position="static">
      <Toolbar>
        <Typography variant="h6" sx={{ flexGrow: 1 }}>
          SampleApp
        </Typography>
        <Button color="inherit" onClick={() => navigate('/')} startIcon={<Home size={20} />}>
          Главная
        </Button>
        <Button color="inherit" onClick={() => navigate('/users')} startIcon={<Users size={20} />}>
          Пользователи
        </Button>
      </Toolbar>
    </AppBar>
  );
};
```

## 7. Компонент загрузки (src/components/LoadingSpinner.tsx)

```typescript
import React from 'react';
import { Box, CircularProgress, Typography } from '@mui/material';

export const LoadingSpinner = () => (
  <Box display="flex" flexDirection="column" alignItems="center" justifyContent="center" minHeight="200px" gap={2}>
    <CircularProgress />
    <Typography color="text.secondary">Загрузка...</Typography>
  </Box>
);
```

## 8. Компонент ошибки (src/components/ErrorMessage.tsx)

```typescript
import React from 'react';
import { Alert, AlertTitle, Button } from '@mui/material';
import { RefreshCw } from 'lucide-react';

type Props = {
  message: string;
  onRetry?: () => void;
};

export const ErrorMessage = ({ message, onRetry }: Props) => (
  <Alert
    severity="error"
    action={
      onRetry && (
        <Button color="inherit" size="small" onClick={onRetry} startIcon={<RefreshCw size={18} />}>
          Повторить
        </Button>
      )
    }
  >
    <AlertTitle>Ошибка</AlertTitle>
    {message}
  </Alert>
);
```

## 9. Таблица пользователей (src/components/UsersTable.tsx)

```typescript
import React from 'react';
import { Table, TableBody, TableCell, TableContainer, TableHead, TableRow, Paper, Typography } from '@mui/material';
import { User } from '../types';

type Props = {
  users: User[];
};

export const UsersTable = ({ users }: Props) => {
  if (users.length === 0) {
    return (
      <Typography color="text.secondary" align="center" py={4}>
        Нет пользователей
      </Typography>
    );
  }

  return (
    <TableContainer component={Paper}>
      <Table>
        <TableHead>
          <TableRow>
            <TableCell>ID</TableCell>
            <TableCell>Имя</TableCell>
            <TableCell>Логин</TableCell>
          </TableRow>
        </TableHead>
        <TableBody>
          {users.map((user) => (
            <TableRow key={user.id} hover>
              <TableCell>{user.id}</TableCell>
              <TableCell>{user.name}</TableCell>
              <TableCell>{user.login || '-'}</TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </TableContainer>
  );
};
```

## 10. Страница пользователей (src/pages/UsersPage.tsx)

```typescript
import React from 'react';
import { Container, Typography, Button, Box, Paper } from '@mui/material';
import { RefreshCw, Users as UsersIcon } from 'lucide-react';
import { useUsers } from '../hooks/useUsers';
import { UsersTable } from '../components/UsersTable';
import { LoadingSpinner } from '../components/LoadingSpinner';
import { ErrorMessage } from '../components/ErrorMessage';

export const UsersPage = () => {
  const { users, loading, error, refetch, totalCount } = useUsers();

  if (loading) {
    return (
      <Container sx={{ py: 4 }}>
        <LoadingSpinner />
      </Container>
    );
  }

  return (
    <Container maxWidth="lg" sx={{ py: 4 }}>
      <Paper sx={{ p: 3 }}>
        <Box display="flex" justifyContent="space-between" alignItems="center" mb={3}>
          <Box display="flex" alignItems="center" gap={1}>
            <UsersIcon size={28} color="#3f51b5" />
            <Typography variant="h4">Пользователи {totalCount > 0 && `(${totalCount})`}</Typography>
          </Box>
          <Button variant="contained" startIcon={<RefreshCw size={18} />} onClick={refetch}>
            Обновить
          </Button>
        </Box>

        {error && <ErrorMessage message={error} onRetry={refetch} />}

        <UsersTable users={users} />
      </Paper>
    </Container>
  );
};
```

## 11. Главная страница (src/pages/HomePage.tsx)

```typescript
import React from 'react';
import { Container, Typography, Box, Paper, Avatar } from '@mui/material';
import { Home, Users, Sparkles } from 'lucide-react';

export const HomePage = () => (
  <Container maxWidth="md" sx={{ py: 4 }}>
    <Paper sx={{ p: 4, textAlign: 'center' }}>
      <Box display="flex" justifyContent="center" gap={2} mb={3}>
        <Avatar sx={{ bgcolor: 'primary.main', width: 60, height: 60 }}>
          <Home size={30} />
        </Avatar>
        <Avatar sx={{ bgcolor: 'secondary.main', width: 60, height: 60 }}>
          <Users size={30} />
        </Avatar>
        <Avatar sx={{ bgcolor: 'success.main', width: 60, height: 60 }}>
          <Sparkles size={30} />
        </Avatar>
      </Box>

      <Typography variant="h2" gutterBottom>
        Добро пожаловать!
      </Typography>
      <Typography variant="h5" color="text.secondary" paragraph>
        SampleApp на React
      </Typography>
      <Typography variant="body1">Демонстрационное приложение для работы с пользователями</Typography>
    </Paper>
  </Container>
);
```

## 12. Главный компонент App (src/App.tsx)

```typescript
import React from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { createTheme, ThemeProvider } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { Header } from './components/Header';
import { HomePage } from './pages/HomePage';
import { UsersPage } from './pages/UsersPage';

const theme = createTheme({
  palette: {
    primary: { main: '#3f51b5' },
  },
});

function App() {
  return (
    <ThemeProvider theme={theme}>
      <CssBaseline />
      <BrowserRouter>
        <Header />
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/users" element={<UsersPage />} />
        </Routes>
      </BrowserRouter>
    </ThemeProvider>
  );
}

export default App;
```

## 13. Точка входа (src/main.tsx)

```typescript
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import '@fontsource/roboto/300.css';
import '@fontsource/roboto/400.css';
import '@fontsource/roboto/500.css';
import '@fontsource/roboto/700.css';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## 14. Переменные окружения

**.env:**
```env
VITE_API_URL=http://localhost:5071/api/v1
```

## 15. package.json (скрипты)

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  }
}
```

## Запуск

```bash
npm run dev
```

## Что получилось:

✅ **Все просто** - никакой сложной архитектуры
✅ **Понятные названия** - сразу ясно, что делает каждый файл
✅ **Минимум кода** - только то, что нужно для спринта
✅ **Работает из коробки** - запустил и сразу видно пользователей

## Сравнение с Angular:

| Angular | React (эта версия) |
|---------|-------------------|
| `ng g c home` | Создали файл `HomePage.tsx` вручную |
| `@Injectable()` сервисы | Простой хук `useUsers` |
| `HttpClient` с Observable | `axios` + async/await |
| `RouterModule` | `react-router-dom` |
| `*ngFor` | `map` в JSX |
| `*ngIf` | Тернарные операторы |
| Модули | Простые импорты/экспорты |