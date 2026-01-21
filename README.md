# AIILP Platform - Quick Setup Guide

## 🚀 Live Deployments

- **Frontend**: https://aiilp-frontend.vercel.app
- **Backend**: https://aiilp-backend.onrender.com
- **Database**: Supabase (https://llfskketkhdqetriubjc.supabase.co)

## 📋 Quick Start

### 1. Prerequisites
- Node.js 18.0.0+
- Git

### 2. Clone and Install
```bash
git clone <repository-url>
cd AIILP
npm run install-all
```

### 3. Environment Setup

#### Backend (.env)
```env
SUPABASE_URL=https://llfskketkhdqetriubjc.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImxsZnNra2V0a2hkcWV0cml1YmpjIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjU5MDEzOTMsImV4cCI6MjA4MTQ3NzM5M30.AtomcTsTl0gBcZFxsai9q7Dxs1nBmoZYkEZznj6zai8
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here
PORT=3001
```

#### Frontend (.env)
```env
VITE_SUPABASE_URL=https://llfskketkhdqetriubjc.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImxsZnNra2V0a2hkcWV0cml1YmpjIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjU5MDEzOTMsImV4cCI6MjA4MTQ3NzM5M30.AtomcTsTl0gBcZFxsai9q7Dxs1nBmoZYkEZznj6zai8
VITE_API_URL=http://localhost:3001
```

### 4. Run Development
```bash
npm run dev
```
- Frontend: http://localhost:5173
- Backend: http://localhost:3001

## 🏗️ Architecture

```
Frontend (Vercel) ←→ Backend (Render) ←→ Database (Supabase)
     React.js            Node.js           PostgreSQL
```

## 🗄️ Database Setup

Run database scripts in order:
1. `backend/database/schema.sql`
2. `backend/database/rls_policies.sql`
3. `backend/database/storage_setup.sql`
4. `backend/database/create_notifications_table.sql`

## 🔧 Key Features

- **Multi-role Authentication**: Student, University Admin, Industry Admin, Super Admin
- **File Uploads**: Profile pictures with local storage
- **Real-time Notifications**: Supabase real-time subscriptions
- **Bulk Operations**: Student data upload via CSV
- **Email Notifications**: Approval/rejection emails via Supabase SMTP

## 🚨 Important Notes

1. **Service Role Key**: Required for admin operations. Get from Supabase Dashboard → Project Settings → API
2. **CORS**: Backend configured to accept all origins (update for production)
3. **File Storage**: Currently using local filesystem (consider cloud storage for production)
4. **Email Setup**: Configure SMTP in Supabase Dashboard for email functionality

## 🛠️ Development Commands

```bash
# Install all dependencies
npm run install-all

# Start development servers
npm run dev

# Build frontend only
npm run build

# Production start
npm start
```

## 📁 Project Structure

```
AIILP/
├── backend/          # Node.js/Express API
├── frontend/         # React.js application
├── students csv/     # Sample CSV files
└── docs/            # Documentation files
```

## 🔍 Troubleshooting

- **Backend not starting**: Check PORT environment variable
- **Database connection**: Verify Supabase URL and keys
- **File uploads failing**: Check uploads directory permissions
- **Email not sending**: Configure SMTP in Supabase Dashboard

## 📞 Support

For detailed documentation, see `DEPLOYMENT_DOCUMENTATION.md`
