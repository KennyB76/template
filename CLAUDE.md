# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Development
```bash
npm run dev          # Start Next.js development server with Turbopack
```

### Production
```bash
npm run build        # Build for production
npm start            # Start production server
```

### Code Quality
```bash
npm run lint         # Run ESLint
```

## Architecture Overview

### Tech Stack
- **Next.js 15.2.3** - React framework with App Router
- **Supabase** - Backend-as-a-Service for authentication and database
- **ShadCN/UI** - Pre-built Radix UI components with Tailwind CSS styling
- **TypeScript** - Type safety throughout the codebase
- **Tailwind CSS v4** - Utility-first CSS framework

### Key Directory Structure
- `src/app/` - Next.js App Router pages and layouts
  - `(main)/` - Public-facing pages with header/footer layout
  - `auth/` - Authentication flows (login, signup, email verification)
  - `dashboard/` - Protected dashboard area with sidebar navigation
- `src/lib/` - Core utilities and configurations
  - `supabase/` - Supabase client and server utilities
  - `providers/` - React context providers (Auth, Theme)
  - `hooks/` - Custom React hooks
  - `constants/` - App-wide constants (brand configuration)
- `src/components/ui/` - ShadCN/UI components library

### Authentication Architecture
The app implements a comprehensive authentication system using Supabase:

1. **Client-Side Auth** (`src/lib/providers/auth-provider.tsx`):
   - AuthContext provides authentication state globally
   - Manages both Supabase auth user and public user profile
   - Handles login/logout operations

2. **Middleware Protection** (`src/middleware.ts` + `src/lib/supabase/server/middleware.ts`):
   - Protects routes based on authentication and role requirements
   - Configurable protected routes with RBAC support
   - Redirects to `/unauthorized` with previous page tracking

3. **Server-Side Auth** (`src/lib/supabase/server/`):
   - Separate utilities for server-side Supabase operations
   - Role checking functions for RBAC implementation

### Database Structure
- **public.users** table - Linked to auth.users via foreign key on id column
- **public.roles** table - For RBAC implementation (optional)
- **public.user_roles** table - Maps users to roles (optional)

### Key Configuration Files
- `.env.local` - Environment variables (Supabase keys)
- `src/lib/constants/brand.ts` - Centralized brand/company information
- `src/types/supabase.ts` - Generated TypeScript types from Supabase schema

### Component Patterns
- Uses React Hook Form with Zod validation for forms
- Implements loading states and error handling in auth operations
- Theme toggle with next-themes provider
- Toast notifications via Sonner

### Middleware Flow
1. All non-static routes pass through middleware
2. Checks authentication status via Supabase session
3. Validates role permissions if configured
4. Redirects unauthorized users with referrer tracking