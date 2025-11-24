# Next.js Auth Starter

## Overview

A full-stack task management web application built with Next.js 15 (App Router), providing secure authentication and CRUD operations for personal task tracking. The application supports both OAuth (Google) and traditional email/password authentication, with all user data persisted in a PostgreSQL database.

**Project Status**: ✅ Fully functional and ready for expansion
**Last Updated**: November 24, 2025

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: Next.js 15 with App Router
- **Rationale**: Leverages React Server Components for optimal performance and SEO, with built-in routing and API routes
- **Rendering Strategy**: Mix of server-side rendering (SSR) for protected pages and client-side rendering for interactive components
- **State Management**: React hooks (useState, useEffect) with NextAuth session management
- **Styling**: Tailwind CSS with Shadcn UI component library for consistent, accessible UI components
- **TypeScript**: Full type safety across the application

**Key Pages**:
- `/` - Public landing page with automatic redirect for authenticated users
- `/login` - Email/password authentication
- `/register` - New user registration
- `/dashboard` - Protected task management interface

### Backend Architecture

**API Routes**: Next.js API routes following RESTful conventions
- `/api/auth/[...nextauth]` - Authentication handlers (delegated to NextAuth)
- `/api/register` - User registration endpoint
- `/api/tasks` - GET (list tasks), POST (create task)
- `/api/tasks/[id]` - PATCH (update task), DELETE (remove task)

**Authentication Strategy**:
- **Library**: Auth.js (NextAuth v5) with Prisma adapter
- **Session Management**: JWT-based sessions for stateless authentication
- **Providers**: 
  - Google OAuth for social login
  - Credentials provider for email/password authentication
- **Password Security**: bcryptjs for hashing with salt rounds
- **Route Protection**: Middleware-based authentication for `/dashboard` and `/api/tasks` routes

**Security Decisions**:
- Passwords are never stored in plain text (bcrypt hashing)
- Session strategy uses JWT to avoid database lookups on every request
- Middleware enforces authentication before accessing protected routes
- User ownership validation on all task operations (prevents unauthorized access)

### Data Architecture

**ORM**: Prisma with PostgreSQL
- **Rationale**: Type-safe database access with excellent TypeScript integration and automatic migration generation
- **Connection Pooling**: Singleton pattern for Prisma client to prevent connection exhaustion in development

**Database Schema**:

**User Model**:
- Primary authentication entity
- Supports both OAuth (via name, email, image) and credentials (via passwordHash)
- Uses `cuid` for unique, URL-safe identifiers
- Optional fields allow flexibility for different auth methods

**Task Model**:
- One-to-many relationship with User (userId foreign key)
- Simple boolean completion tracking
- Timestamp for creation ordering
- All operations scoped to authenticated user

**Design Patterns**:
- Soft data ownership (tasks belong to specific users)
- Optimistic UI updates on client with server validation
- Timestamp-based ordering for consistent task display

### External Dependencies

**Authentication**:
- **Auth.js (NextAuth v5)**: OAuth and credentials-based authentication
- **Google OAuth**: Optional social login integration (requires GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET)
- **@auth/prisma-adapter**: Bridges NextAuth with Prisma for user/session persistence

**Database**:
- **PostgreSQL**: Primary data store (configured via DATABASE_URL)
- **Prisma ORM**: Database client and schema management

**UI Libraries**:
- **Shadcn UI**: Accessible, customizable component library built on Radix UI primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Icon library for UI elements

**Security**:
- **bcryptjs**: Password hashing algorithm

**Environment Variables Required**:
- `DATABASE_URL` - PostgreSQL connection string
- `AUTH_SECRET` - Secret key for JWT signing
- `NEXTAUTH_URL` - Application base URL (default: http://localhost:5000)
- `GOOGLE_CLIENT_ID` - (Optional) Google OAuth client ID
- `GOOGLE_CLIENT_SECRET` - (Optional) Google OAuth client secret

**Build & Deployment**:
- Standalone output mode for optimized production builds
- Prisma client generation runs automatically via postinstall script
- Application runs on port 5000 in both development and production