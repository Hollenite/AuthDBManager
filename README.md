# Next.js Auth Starter

A full-stack web application built with Next.js 15 (App Router), Auth.js, Prisma ORM, and PostgreSQL.

## Features

- **Next.js 15** with App Router architecture
- **Auth.js (NextAuth v5)** authentication supporting:
  - Google OAuth login
  - Email/password authentication with bcrypt hashing
- **PostgreSQL** database with **Prisma ORM**
- **Protected routes** and API endpoints
- **Full CRUD operations** for task management
- **Tailwind CSS** + **Shadcn UI** components
- **TypeScript** for type safety

## Database Schema

### User Model
- `id`: Unique identifier (cuid)
- `name`: User's name (optional)
- `email`: User's email (unique)
- `passwordHash`: Hashed password (optional, for email/password auth)
- `image`: Profile image URL (optional)
- `createdAt`: Account creation timestamp

### Task Model
- `id`: Unique identifier (cuid)
- `userId`: Reference to User
- `title`: Task title
- `completed`: Task completion status (default: false)
- `createdAt`: Task creation timestamp

## Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up Environment Variables

The PostgreSQL database is already configured in Replit. You need to set up:

1. **AUTH_SECRET**: Already set automatically
2. **NEXTAUTH_URL**: Already set to http://localhost:5000
3. **Google OAuth credentials** (optional, for Google sign-in):

To enable Google sign-in, you need to:

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the Google+ API
4. Create OAuth 2.0 credentials (OAuth client ID)
5. Add authorized redirect URI: `http://localhost:5000/api/auth/callback/google`
6. Copy your Client ID and Client Secret

Then set the environment variables in the Replit Secrets tab:
- `GOOGLE_CLIENT_ID`: Your Google OAuth client ID
- `GOOGLE_CLIENT_SECRET`: Your Google OAuth client secret

### 3. Initialize Database

The database schema is already pushed. If you need to reset or update:

```bash
npx prisma db push
```

### 4. Run the Development Server

```bash
npm run dev
```

The application will be available at port 5000.

## Project Structure

```
├── app/
│   ├── api/
│   │   ├── auth/[...nextauth]/   # Auth.js API route
│   │   ├── register/              # User registration endpoint
│   │   └── tasks/                 # Task CRUD endpoints
│   ├── dashboard/                 # Protected dashboard page
│   ├── login/                     # Login page
│   ├── register/                  # Registration page
│   ├── layout.tsx                 # Root layout with providers
│   ├── page.tsx                   # Public landing page
│   └── globals.css                # Global styles
├── components/
│   ├── ui/                        # Shadcn UI components
│   └── providers.tsx              # Session provider wrapper
├── lib/
│   ├── prisma.ts                  # Prisma client instance
│   └── utils.ts                   # Utility functions
├── prisma/
│   └── schema.prisma              # Database schema
├── types/
│   └── next-auth.d.ts             # Auth.js TypeScript types
├── auth.ts                        # Auth.js configuration
└── middleware.ts                  # Route protection middleware
```

## API Endpoints

### Authentication
- `POST /api/register` - Create new user account
- `GET /api/auth/signin` - Sign in page (handled by Auth.js)
- `POST /api/auth/callback/google` - Google OAuth callback

### Tasks (Protected)
- `GET /api/tasks` - Get all tasks for logged-in user
- `POST /api/tasks` - Create a new task
- `PATCH /api/tasks/[id]` - Update task (toggle completed)
- `DELETE /api/tasks/[id]` - Delete a task

## Pages

- `/` - Public landing page
- `/login` - Sign in with email/password or Google
- `/register` - Create new account
- `/dashboard` - Protected page showing user profile and tasks

## Technologies Used

- **Framework**: Next.js 15 (App Router)
- **Authentication**: Auth.js (NextAuth v5)
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Styling**: Tailwind CSS
- **UI Components**: Shadcn UI
- **Language**: TypeScript
- **Password Hashing**: bcryptjs

## Expanding the Application

This starter is designed to be easily expandable. Some ideas:

- Add user profile editing
- Implement task categories and tags
- Add task due dates and priorities
- Create task filtering and search
- Add email verification
- Implement password reset
- Add real-time updates with WebSockets
- Create team collaboration features

## Security Notes

- Passwords are hashed using bcrypt before storage
- Auth.js handles session management securely
- Protected routes use middleware authentication
- API endpoints verify user authentication
- Google OAuth follows industry best practices

## License

MIT
