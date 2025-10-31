# AKCENT Dashboard

A modern, full-stack web application for user management with invite-based registration system.

![AKCENT Dashboard](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?logo=node.js)
![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql)

## 🚀 Features

- **🔐 Invite-based Registration**: Secure user registration with invite codes
- **👥 User Authentication**: Session-based login/logout system
- **🛡️ Admin Dashboard**: Complete user and invite code management
- **📊 Audit Logging**: Track all user actions with IP logging
- **📥 File Downloads**: Secure file distribution to authenticated users
- **🎨 Modern UI**: Glass-morphism design with dark theme
- **⚡ Real-time Updates**: WebSocket support for live features

## 📋 Tech Stack

### Frontend
- React 18 with TypeScript
- Vite for blazing-fast development
- Tailwind CSS + Radix UI components
- React Query for data management
- Wouter for routing
- Framer Motion for animations

### Backend
- Express.js with TypeScript
- PostgreSQL with Drizzle ORM
- Neon serverless database
- Session-based authentication
- bcryptjs for password hashing

## 🏗️ Project Structure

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
│   ├── seed.ts          # Database seeding
│   └── files/           # Downloadable files
├── shared/              # Shared types and schemas
│   └── schema.ts        # Drizzle database schema
└── attached_assets/     # Asset storage
```

## 🚀 Quick Start (Local Development)

### Prerequisites
- Node.js 20.x or higher
- PostgreSQL database (or Neon account)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/akcent-dashboard.git
   cd akcent-dashboard
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   DATABASE_URL=postgresql://user:password@host/database
   NODE_ENV=development
   SESSION_SECRET=your-super-secret-key-change-this
   PORT=5000
   ```

4. **Initialize the database**
   ```bash
   npm run db:push
   ```

5. **Start the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   
   Navigate to `http://localhost:5000`

### Default Admin Credentials

On first run, an admin account is automatically created:
- **Username**: `Akcent.559`
- **Password**: `Akcent`

⚠️ **IMPORTANT**: Change the default password immediately after first login!

## 📦 Deployment

### Deploy to Render.com

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed deployment instructions.

Quick steps:
1. Create a free Neon database at [neon.tech](https://neon.tech)
2. Push your code to GitHub
3. Create a new Web Service on [render.com](https://render.com)
4. Add environment variables (DATABASE_URL, NODE_ENV, SESSION_SECRET)
5. Deploy!

## 🔒 Security Features

- ✅ Password hashing with bcryptjs (10 rounds)
- ✅ Session-based authentication with secure cookies
- ✅ CSRF protection with SameSite cookies
- ✅ SQL injection prevention (Drizzle ORM)
- ✅ Input validation with Zod
- ✅ IP tracking for audit trail
- ✅ Secure session management

## 📊 Database Schema

### Users Table
```typescript
{
  id: serial,
  username: text (unique),
  password: text (hashed),
  role: text (admin/user),
  active: boolean,
  createdAt: timestamp
}
```

### Invite Codes Table
```typescript
{
  id: serial,
  code: text (unique),
  uses: integer,
  usesRemaining: integer,
  expiresAt: timestamp,
  revoked: boolean,
  createdBy: integer,
  createdAt: timestamp
}
```

### Audit Logs Table
```typescript
{
  id: serial,
  userId: integer,
  username: text,
  action: text,
  ip: text,
  timestamp: timestamp
}
```

## 🛠️ API Endpoints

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

## 🧪 Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Type checking
npm run check

# Push database schema changes
npm run db:push

# Force push database schema (use with caution)
npm run db:push -- --force
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

If you encounter any issues or have questions, please open an issue on GitHub.

---

Built with ❤️ using React, Express, and PostgreSQL
