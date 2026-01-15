# CLAUDE.md - Admin Dashboard Boilerplate

This file provides guidance for building a modern React admin dashboard from scratch.

---

## Project Overview

Build a production-ready MUI admin dashboard boilerplate with:
- Responsive sidebar layout (permanent on desktop, drawer on mobile)
- Authentication scaffolding (JWT-ready)
- Theme switching (light/dark)
- API integration patterns (React Query + Axios)
- Type-safe forms (React Hook Form + Zod)

---

## Tech Stack (Use These Exact Versions)

```json
{
  "dependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "@mui/material": "^7.0.0",
    "@mui/icons-material": "^7.0.0",
    "@emotion/react": "^11.14.0",
    "@emotion/styled": "^11.14.0",
    "react-router-dom": "^7.0.0",
    "@tanstack/react-query": "^5.0.0",
    "axios": "^1.7.0",
    "react-hook-form": "^7.54.0",
    "@hookform/resolvers": "^3.9.0",
    "zod": "^3.24.0"
  },
  "devDependencies": {
    "vite": "^6.0.0",
    "@vitejs/plugin-react": "^4.3.0",
    "typescript": "^5.7.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "eslint": "^9.0.0",
    "@eslint/js": "^9.0.0",
    "typescript-eslint": "^8.0.0",
    "eslint-plugin-react-hooks": "^5.0.0"
  }
}
```

---

## Project Structure

Create this exact structure:

```
src/
├── api/
│   ├── client.ts              # Axios instance + interceptors
│   ├── hooks/
│   │   ├── useAuth.ts         # Login/logout mutations
│   │   ├── useUsers.ts        # Example CRUD hooks
│   │   └── index.ts           # Re-exports
│   └── types.ts               # API response types
│
├── components/
│   ├── layout/
│   │   ├── AppLayout.tsx      # Main layout with sidebar + header
│   │   ├── Sidebar.tsx        # Navigation drawer
│   │   ├── Header.tsx         # AppBar with user menu
│   │   ├── NavItem.tsx        # Single nav link component
│   │   └── index.ts
│   ├── common/
│   │   ├── LoadingSpinner.tsx
│   │   ├── ConfirmDialog.tsx
│   │   ├── DataTable.tsx      # Reusable MUI table
│   │   ├── StatCard.tsx       # Dashboard stat card
│   │   ├── PageHeader.tsx     # Page title + actions
│   │   └── index.ts
│   └── forms/
│       ├── FormTextField.tsx  # RHF + MUI TextField
│       ├── FormSelect.tsx     # RHF + MUI Select
│       └── index.ts
│
├── context/
│   ├── AuthContext.tsx        # Auth state + token management
│   ├── ThemeContext.tsx       # Light/dark mode
│   └── index.ts
│
├── hooks/
│   ├── useAuth.ts             # Auth context hook
│   ├── useThemeMode.ts        # Theme toggle hook
│   └── index.ts
│
├── pages/
│   ├── LoginPage.tsx
│   ├── DashboardPage.tsx
│   ├── UsersPage.tsx
│   ├── UserDetailPage.tsx
│   ├── SettingsPage.tsx
│   └── NotFoundPage.tsx
│
├── routes/
│   ├── AppRoutes.tsx          # Route definitions
│   ├── ProtectedRoute.tsx     # Auth guard wrapper
│   └── index.ts
│
├── theme/
│   ├── theme.ts               # MUI theme configuration
│   ├── lightPalette.ts
│   ├── darkPalette.ts
│   └── index.ts
│
├── types/
│   ├── auth.ts
│   ├── user.ts
│   └── index.ts
│
├── utils/
│   ├── storage.ts             # localStorage helpers
│   ├── formatters.ts          # Date, currency formatters
│   └── index.ts
│
├── App.tsx                    # Root component
├── main.tsx                   # Entry point
└── vite-env.d.ts
```

---

## Implementation Requirements

### 1. Layout Architecture

**AppLayout.tsx** must implement:
```
┌─────────────────────────────────────────────────────────┐
│ Header (AppBar) - sticky, z-index: 1200                 │
│ [☰ Menu]  App Title           [Theme] [Notifications] [Avatar ▾] │
├────────────┬────────────────────────────────────────────┤
│ Sidebar    │ Main Content                               │
│ width:     │                                            │
│ 260px      │ <Outlet /> (React Router)                  │
│            │                                            │
│ Desktop:   │ padding: 24px                              │
│ permanent  │                                            │
│            │                                            │
│ Mobile:    │                                            │
│ temporary  │                                            │
│ (drawer)   │                                            │
└────────────┴────────────────────────────────────────────┘
```

**Key implementation details:**
- Use `useMediaQuery(theme.breakpoints.up('lg'))` for responsive behavior
- Drawer: `variant={isDesktop ? 'permanent' : 'temporary'}`
- Main content needs `marginLeft: isDesktop ? DRAWER_WIDTH : 0`
- Header needs `marginLeft: isDesktop ? DRAWER_WIDTH : 0`

### 2. Sidebar Navigation

**Navigation items structure:**
```tsx
const NAV_ITEMS = [
  {
    label: 'Dashboard',
    path: '/dashboard',
    icon: <DashboardIcon />
  },
  {
    label: 'Users',
    path: '/users',
    icon: <PeopleIcon />
  },
  // ... etc
];
```

**Active state styling:**
- Background: `theme.palette.primary.main` with 12% opacity
- Text: `theme.palette.primary.main`
- Icon: `theme.palette.primary.main`
- Use `useLocation().pathname` to detect active route

### 3. Authentication Flow

**AuthContext must provide:**
```tsx
interface AuthContextType {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}
```

**Token handling:**
- Store in localStorage: `auth_token`
- Add to Axios via interceptor: `Authorization: Bearer ${token}`
- On 401 response: clear token, redirect to `/login`
- On app load: check localStorage, validate token if exists

### 4. API Client Setup

**client.ts pattern:**
```tsx
import axios from 'axios';

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL || '/api',
  headers: { 'Content-Type': 'application/json' },
});

// Request interceptor - add auth token
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('auth_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor - handle 401
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('auth_token');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

### 5. React Query Hooks Pattern

**Example useUsers.ts:**
```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import apiClient from '../client';
import type { User } from '@/types';

export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: async () => {
      const { data } = await apiClient.get<User[]>('/users');
      return data;
    },
  });
}

export function useUser(id: string) {
  return useQuery({
    queryKey: ['users', id],
    queryFn: async () => {
      const { data } = await apiClient.get<User>(`/users/${id}`);
      return data;
    },
    enabled: !!id,
  });
}

export function useCreateUser() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: async (newUser: CreateUserDto) => {
      const { data } = await apiClient.post<User>('/users', newUser);
      return data;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}
```

### 6. Form Components Pattern

**FormTextField.tsx:**
```tsx
import { Controller, useFormContext } from 'react-hook-form';
import { TextField, TextFieldProps } from '@mui/material';

interface FormTextFieldProps extends Omit<TextFieldProps, 'name'> {
  name: string;
}

export function FormTextField({ name, ...props }: FormTextFieldProps) {
  const { control } = useFormContext();

  return (
    <Controller
      name={name}
      control={control}
      render={({ field, fieldState: { error } }) => (
        <TextField
          {...field}
          {...props}
          error={!!error}
          helperText={error?.message}
          fullWidth
        />
      )}
    />
  );
}
```

### 7. Theme Configuration

**theme.ts:**
```tsx
import { createTheme, ThemeOptions } from '@mui/material/styles';

const baseTheme: ThemeOptions = {
  typography: {
    fontFamily: '"Inter", "Roboto", "Helvetica", "Arial", sans-serif',
    h1: { fontWeight: 600 },
    h2: { fontWeight: 600 },
    h3: { fontWeight: 600 },
  },
  shape: {
    borderRadius: 8,
  },
  components: {
    MuiButton: {
      styleOverrides: {
        root: {
          textTransform: 'none',
          fontWeight: 500,
        },
      },
    },
    MuiCard: {
      styleOverrides: {
        root: {
          boxShadow: '0 1px 3px rgba(0,0,0,0.12)',
        },
      },
    },
  },
};

export const lightTheme = createTheme({
  ...baseTheme,
  palette: {
    mode: 'light',
    primary: { main: '#1976d2' },
    background: {
      default: '#f5f5f5',
      paper: '#ffffff',
    },
  },
});

export const darkTheme = createTheme({
  ...baseTheme,
  palette: {
    mode: 'dark',
    primary: { main: '#90caf9' },
    background: {
      default: '#121212',
      paper: '#1e1e1e',
    },
  },
});
```

### 8. Routing Setup

**AppRoutes.tsx:**
```tsx
import { Routes, Route, Navigate } from 'react-router-dom';
import { AppLayout } from '@/components/layout';
import { ProtectedRoute } from './ProtectedRoute';
import {
  LoginPage,
  DashboardPage,
  UsersPage,
  UserDetailPage,
  SettingsPage,
  NotFoundPage,
} from '@/pages';

export function AppRoutes() {
  return (
    <Routes>
      {/* Public routes */}
      <Route path="/login" element={<LoginPage />} />

      {/* Protected routes */}
      <Route element={<ProtectedRoute />}>
        <Route element={<AppLayout />}>
          <Route path="/" element={<Navigate to="/dashboard" replace />} />
          <Route path="/dashboard" element={<DashboardPage />} />
          <Route path="/users" element={<UsersPage />} />
          <Route path="/users/:id" element={<UserDetailPage />} />
          <Route path="/settings" element={<SettingsPage />} />
        </Route>
      </Route>

      {/* 404 */}
      <Route path="*" element={<NotFoundPage />} />
    </Routes>
  );
}
```

**ProtectedRoute.tsx:**
```tsx
import { Navigate, Outlet, useLocation } from 'react-router-dom';
import { useAuth } from '@/hooks';
import { LoadingSpinner } from '@/components/common';

export function ProtectedRoute() {
  const { isAuthenticated, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <LoadingSpinner fullScreen />;
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return <Outlet />;
}
```

---

## Component Specifications

### StatCard (Dashboard)

```tsx
interface StatCardProps {
  title: string;
  value: string | number;
  icon: React.ReactNode;
  trend?: {
    value: number;
    isPositive: boolean;
  };
  onClick?: () => void;
}
```

Visual:
```
┌─────────────────────────┐
│ [Icon]                  │
│                         │
│ 1,234                   │  ← Large value
│ Total Users             │  ← Subtle title
│ ↑ 12% from last month   │  ← Optional trend
└─────────────────────────┘
```

### DataTable (Reusable)

```tsx
interface DataTableProps<T> {
  columns: Column<T>[];
  data: T[];
  isLoading?: boolean;
  onRowClick?: (row: T) => void;
  pagination?: {
    page: number;
    pageSize: number;
    total: number;
    onPageChange: (page: number) => void;
  };
}
```

### ConfirmDialog

```tsx
interface ConfirmDialogProps {
  open: boolean;
  title: string;
  message: string;
  confirmText?: string;
  cancelText?: string;
  severity?: 'warning' | 'error' | 'info';
  onConfirm: () => void;
  onCancel: () => void;
}
```

---

## File Templates

### vite.config.ts

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:5000',
        changeOrigin: true,
      },
    },
  },
});
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### .env.example

```
VITE_API_URL=http://localhost:5000/api
VITE_APP_TITLE=Admin Dashboard
```

### main.tsx

```tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ThemeContextProvider } from '@/context/ThemeContext';
import { AuthProvider } from '@/context/AuthContext';
import App from './App';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes
      retry: 1,
    },
  },
});

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <AuthProvider>
          <ThemeContextProvider>
            <App />
          </ThemeContextProvider>
        </AuthProvider>
      </BrowserRouter>
    </QueryClientProvider>
  </React.StrictMode>
);
```

### App.tsx

```tsx
import { CssBaseline } from '@mui/material';
import { AppRoutes } from '@/routes';

function App() {
  return (
    <>
      <CssBaseline />
      <AppRoutes />
    </>
  );
}

export default App;
```

---

## Coding Conventions

1. **File naming:** PascalCase for components (`UserCard.tsx`), camelCase for utilities (`formatDate.ts`)
2. **Exports:** Use named exports, create `index.ts` barrel files per folder
3. **Types:** Define interfaces in `/types`, import with `type` keyword
4. **Hooks:** Prefix with `use`, return object for multiple values
5. **Components:** One component per file, props interface above component
6. **Styling:** Use MUI `sx` prop, avoid inline styles
7. **No magic numbers:** Use constants or theme values

---

## Verification Checklist

After building, verify:

```bash
npm run lint          # No errors
npm run build         # Compiles successfully
npm run dev           # Dev server starts
```

**Manual checks:**
- [ ] Login page renders at `/login`
- [ ] After login, redirects to `/dashboard`
- [ ] Sidebar collapses on mobile (< 1200px)
- [ ] Theme toggle works (light ↔ dark)
- [ ] 401 from API redirects to login
- [ ] Navigation highlights active route
- [ ] All pages have loading states
- [ ] Forms show validation errors

---

## Getting Started Commands

```bash
# Create project
npm create vite@latest admin-dashboard -- --template react-ts
cd admin-dashboard

# Install dependencies
npm install @mui/material @mui/icons-material @emotion/react @emotion/styled
npm install react-router-dom @tanstack/react-query axios
npm install react-hook-form @hookform/resolvers zod

# Install dev dependencies
npm install -D @types/node

# Start development
npm run dev
```

---

## Summary

Build a clean, production-ready admin dashboard with:
- **Layout:** Responsive sidebar (260px, permanent/temporary)
- **Auth:** JWT token management with protected routes
- **API:** Axios + React Query for data fetching
- **Forms:** React Hook Form + Zod validation
- **Theme:** Light/dark mode with MUI theming
- **TypeScript:** Strict mode, proper typing throughout

Focus on clean code, reusable patterns, and a polished UI.
