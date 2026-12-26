# Campus Compass — Student Management System

A university student management dashboard built with React and TypeScript. Admins, faculty and students sign in to manage and look up students, courses, departments and enrollments, and every action is recorded in an audit log.

🔗 **Live demo:** https://studentensdpms.netlify.app/

## Features

- **Role-based access** for three roles: admin, faculty and student
- **Dashboard** with summary statistics and charts
- **Students**: searchable list and individual profile pages
- **Courses** and **Departments** management
- **Enrollments**: link students to courses
- **Audit log** of actions taken in the app
- Responsive layout with a collapsible sidebar

## Demo accounts

| Role | Email | Password |
|---|---|---|
| Admin | `admin@university.edu` | `admin123` |
| Faculty | `faculty@university.edu` | `faculty123` |
| Student | `student@university.edu` | `student123` |

> Data currently comes from `src/data/mockData.ts`, and the session is kept in `localStorage`. A Supabase client is set up in `src/integrations/supabase/` for connecting a real backend.

## Tech stack

- React 18, TypeScript, Vite
- React Router, TanStack Query
- Tailwind CSS, shadcn/ui (Radix), lucide-react, Recharts
- react-hook-form + zod
- Vitest + Testing Library

## Getting started

```bash
npm install
npm run dev        # http://localhost:8080 by default
npm run build      # production build
npm run test       # unit tests (Vitest)
npm run lint       # ESLint
```

## Project structure

```
src/
├── pages/         Dashboard, Students, StudentProfile, Courses, Departments,
│                  Enrollments, AuditLog, Login
├── components/    AppLayout, AppSidebar, StatCard, PageHeader, ui/ (shadcn)
├── contexts/      AuthContext (demo login, roles)
├── data/          mock data
└── integrations/  Supabase client
```
