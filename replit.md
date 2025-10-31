# AKCENT Dashboard

A modern, full-stack web application for user management with invite-based registration system.

## Overview

This is a secure dashboard application built with React, Express, and PostgreSQL. It features:
- **Invite-based registration system**: Users can only register with valid invite codes
- **User authentication**: Secure login/logout with session management
- **Admin dashboard**: Manage users, invite codes, and view audit logs
- **File downloads**: Authenticated users can download files
- **Audit logging**: Track all user actions with IP logging

## Tech Stack

**Frontend:**
- React 18 with TypeScript
- Vite for fast development and building
- Tailwind CSS + Radix UI components
- React Query for data fetching
- Wouter for routing
- Framer Motion for animations

**Backend:**
- Express.js with TypeScript
- PostgreSQL database with Drizzle ORM
- Session-based authentication (express-session)
- Password hashing with bcryptjs
- WebSocket support for real-time features

## Project Structure

```
├── client/              # Frontend React application
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Page components
│   │   ├── hooks/       # Custom React hooks
│   │   └── lib/         # Utilities and helpers
│   └── public/          # Static assets
├── server/              # Backend Express application
│   ├── index.ts         # Server entry point
│   ├── routes.ts        # API route definitions
│   ├── storage.ts       # Database operations
│   ├── db.ts            # Database connection
│   └── seed.ts          # Database seeding
├── shared/              # Shared types and schemas
│   └── schema.ts        # Drizzle database schema
└── attached_assets/     # Asset storage
```

## Default Admin Credentials

On first run, an admin account is automatically created:
- **Username:** Akcent.559
- **Password:** Akcent

⚠️ **Important:** Change the default password after first login for security!

## Features

### User Management
- View all registered users
- Activate/deactivate user accounts
- Role-based access control (admin/user)

### Invite Code System
- Generate invite codes with custom settings
- Set usage limits (single-use or multi-use)
- Set expiration dates
- Revoke invite codes
- Track invite code usage

### Audit Logging
- Track user registrations
- Track user logins/logouts
- Track invite code creation/revocation
- Track user activation/deactivation
- Track file downloads
- Record IP addresses for all actions

### File Downloads
- Authenticated file download system
- Download tracking in audit logs
- Located in `server/files/` directory

## Development

### Running the Application
```bash
npm run dev
```
The application runs on port 5000 with hot-reload enabled.

### Database Management
```bash
# Push schema changes to database
npm run db:push

# Force push (use with caution)
npm run db:push --force
```

### Type Checking
```bash
npm run check
```

## Deployment

This application is configured for Replit deployment with:
- **Build command:** `npm run build`
- **Run command:** `npm start`
- **Deployment type:** Autoscale (for optimal performance)

To deploy:
1. Click the "Deploy" button in Replit
2. Configure your custom domain (optional)
3. Deploy to production!

## Environment Variables

The following environment variables are automatically configured:
- `DATABASE_URL` - PostgreSQL connection string
- `PORT` - Server port (default: 5000)
- `NODE_ENV` - Environment (development/production)
- `SESSION_SECRET` - Session encryption key (auto-generated)

## Security Features

- Password hashing with bcryptjs (10 rounds)
- Session-based authentication with secure cookies
- CSRF protection with SameSite cookies
- SQL injection prevention (Drizzle ORM)
- Input validation with Zod
- Rate limiting ready
- IP tracking for audit trail

## Database Schema

### Users Table
- id, username, password (hashed), role, active status, created_at

### Invite Codes Table
- id, code, uses, uses_remaining, expires_at, revoked, created_by, created_at

### Audit Logs Table
- id, user_id, username, action, ip, timestamp

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register with invite code
- `POST /api/auth/login` - Login
- `POST /api/auth/logout` - Logout
- `GET /api/auth/me` - Get current user

### Admin Routes (require admin role)
- `GET /api/users` - Get all users
- `POST /api/users/:id/toggle` - Toggle user active status
- `GET /api/invite-codes` - Get all invite codes
- `POST /api/invite-codes` - Create invite code
- `POST /api/invite-codes/:id/revoke` - Revoke invite code
- `GET /api/audit-logs` - Get audit logs

### File Downloads
- `GET /api/download/akcent-loader` - Download AkcentLoader.exe

## Recent Changes

- ✅ Database provisioned and schema pushed
- ✅ Admin user seeded automatically
- ✅ Vite configured for Replit proxy with `allowedHosts: true`
- ✅ Development server running on port 5000
- ✅ Production deployment configured
- ✅ .gitignore created for clean Git commits
- ✅ README.md updated with full documentation
- ✅ DEPLOYMENT.md created with step-by-step Render guide
- ✅ QUICK_DEPLOY.md created for fast deployment
- ✅ DEPLOY_NOW.md created with copy-paste instructions
- ✅ **100% READY FOR GITHUB AND RENDER DEPLOYMENT**

## User Preferences

- Modern glass-morphism UI design
- Dark theme throughout the application
- Responsive design for all screen sizes
