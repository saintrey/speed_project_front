# AI Context - Front Speed Project

## Project Overview
A TypeScript/React-based frontend application for managing sports competitions, athletes, and related administrative functions.

## Technology Stack
- **Framework**: React 18+ with TypeScript
- **Build Tool**: Vite
- **Styling**: CSS (custom)
- **HTTP Client**: Axios (inferred from services)
- **Routing**: React Router (inferred from component structure)
- **Authentication**: Custom context-based (auth.context.ts)
- **Linting**: ESLint

## Project Structure

### Root Level
- `package.json` - Dependencies and scripts
- `tsconfig.json` - TypeScript configuration
- `vite.config.ts` - Vite build configuration
- `eslint.config.js` - ESLint configuration
- `index.html` - Entry HTML file

### `/src` Directory

#### Core Files
- `main.tsx` - Application entry point
- `App.tsx` - Root component
- `theme.ts` - Theme/styling configuration
- `index.css` - Global styles

#### Components (`/src/components`)
- `Layout.tsx` - Main layout wrapper
- `ProtectedRoute.tsx` - Route protection component
- `/admin` - Administrative panel components
  - `CampeonatosAdmin.tsx`
  - `CategoriasAdmin.tsx`
  - `ClubesAdmin.tsx`
  - `DeportistasAdmin.tsx`
  - `LoginAdmin.tsx`
  - `RamasAdmin.tsx`
  - `SeriesAdmin.tsx`
  - `UsuariosAdmin.tsx`

#### Pages (`/src/pages`)
- `Inicio.tsx` - Home page
- `Login.tsx` - Login page
- `Registro.tsx` - Registration page
- `SuperAdmin.tsx` - Super admin dashboard
- `PagDeportista.tsx` - Athlete profile page
- `PagApoderado.tsx` - Proxy/representative page
- `Perfiles.tsx` - User profiles
- `AccesoDenegado.tsx` - Access denied page
- Form pages:
  - `AsistenciaForm.tsx` - Attendance form
  - `CampeonatosForm.tsx` - Competitions form
  - `InscripcionesForm.tsx` - Registrations form
  - `NoticiasForm.tsx` - News form
  - `PagosForm.tsx` - Payments form
  - `UsuarioForm.tsx` - User form
  - `VehiculosForm.tsx` - Vehicles form
- `Contactos.tsx` - Contact page

#### Services (`/src/services`)
- `authService.ts` - Authentication API calls
- `adminService.ts` - Admin operations
- `usuariosService.ts` - User management
- `clubService.ts` - Club management
- `registroService.ts` - Registration/enrollment

#### Context (`/src/context`)
- `auth.context.ts` - Authentication context definition
- `AuthProvider.tsx` - Authentication provider component

#### Hooks (`/src/hooks`)
- `useAuth.ts` - Hook for using auth context
- `useUsuarios.ts` - Hook for user operations

#### Types (`/src/types`)
- `club.types.ts` - Club-related TypeScript types

#### DTOs (`/src/dtos`)
- `LoginDto.ts` - Login data transfer object
- `UsuarioDto.ts` - User data transfer object

#### Utils (`/src/utils`)
- `errorLogger.ts` - Error logging utility
- `formatFecha.ts` - Date formatting utility
- `formatRut.ts` - RUT (Chilean ID) formatting utility

#### Styles (`/src/styles`)
- `styles.css` - Global styles
- `Login.css` - Login page styles
- `Inicio.css` - Home page styles

#### Assets (`/src/assets`)
- Images and other static assets

## Key Patterns & Conventions

### Authentication
- Custom context-based authentication system
- Protected routes via `ProtectedRoute` component
- Auth state managed through `AuthProvider`

### Services Layer
- API communication centralized in `/services`
- DTOs used for data transfer
- Error logging via `errorLogger.ts`

### Utilities
- Date formatting for Chilean standards (likely)
- RUT formatting for Chilean identification numbers
- Error handling and logging

### Styling
- CSS modules in `/styles` directory
- Per-page styles alongside global styles
- Theme configuration in `theme.ts`

## Development Notes
- Project appears to be for sports/athletic management (campeonatos, deportistas, etc.)
- Spanish naming conventions used throughout
- Chilean context (RUT formatting, Spanish terminology)
- Admin panel available for system management

## Build & Deployment
- Vite-based development server
- Netlify deployment configuration (`_redirects` in public)
- TypeScript strict mode configured
