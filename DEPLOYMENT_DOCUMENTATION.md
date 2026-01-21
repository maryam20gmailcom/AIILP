# AIILP Platform - Complete Deployment Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Database Setup](#database-setup)
4. [Backend Deployment](#backend-deployment)
5. [Frontend Deployment](#frontend-deployment)
6. [Environment Configuration](#environment-configuration)
7. [Deployment URLs](#deployment-urls)
8. [Troubleshooting](#troubleshooting)

---

## Project Overview

**AIILP (Academic Industry Internship Linkage Platform)** is a comprehensive platform connecting students with internship opportunities. The platform consists of:

- **Frontend**: React.js application with Vite, TailwindCSS, and modern UI components
- **Backend**: Node.js/Express.js REST API server
- **Database**: Supabase (PostgreSQL with real-time capabilities)
- **File Storage**: Local file system for profile pictures
- **Authentication**: Supabase Auth with role-based access control

---

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │    Backend      │    │   Database      │
│   (Vercel)      │◄──►│   (Render)      │◄──►│  (Supabase)     │
│                 │    │                 │    │                 │
│ • React.js      │    │ • Node.js       │    │ • PostgreSQL    │
│ • Vite          │    │ • Express.js    │    │ • Auth          │
│ • TailwindCSS   │    │ • Multer        │    │ • Storage       │
│ • React Router  │    │ • CORS          │    │ • Real-time     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Technology Stack

#### Frontend
- **Framework**: React 18.2.0
- **Build Tool**: Vite 4.5.0
- **Styling**: TailwindCSS 3.4.14
- **Routing**: React Router DOM 6.28.0
- **State Management**: React Query (TanStack Query) 5.51.1
- **Forms**: React Hook Form 7.51.5 with Zod validation
- **UI Components**: Lucide React icons
- **Charts**: Recharts 3.6.0
- **Database Client**: Supabase JS 2.46.1

#### Backend
- **Runtime**: Node.js 18.0.0+
- **Framework**: Express.js 4.18.2
- **Authentication**: Supabase Auth
- **File Upload**: Multer 1.4.5
- **CORS**: cors 2.8.5
- **Environment**: dotenv 16.3.1
- **Database**: Supabase JS 2.39.0

---

## Database Setup

### Supabase Configuration

**Project URL**: `https://llfskketkhdqetriubjc.supabase.co`

#### Key Tables Structure

1. **profiles** - User profiles and roles
   ```sql
   - id (uuid, primary key)
   - email (text)
   - full_name (text)
   - role (text: student, university_admin, industry_admin, super_admin)
   - is_active (boolean)
   - approval_status (text: pending, approved, rejected)
   - profile_picture (text)
   ```

2. **students** - Student-specific data
   ```sql
   - user_id (uuid, references profiles.id)
   - email (text)
   - student_id (text)
   - name (text)
   - credentials (jsonb)
   ```

3. **internships** - Internship listings
4. **applications** - Student applications
5. **notifications** - System notifications

#### Database Setup Scripts

All database schema and setup files are located in `backend/database/`:

- `schema.sql` - Main database schema
- `rls_policies.sql` - Row Level Security policies
- `create_notifications_table.sql` - Notifications setup
- `storage_setup.sql` - File storage configuration
- `activity_logging_setup.sql` - Activity logging
- Multiple migration and fix scripts

#### Row Level Security (RLS)

All tables have RLS policies implemented to ensure:
- Students can only access their own data
- Admins have appropriate access levels
- Data isolation between different user types

---

## Backend Deployment

### Current Deployment: Render

**Backend URL**: https://aiilp-backend.onrender.com

### Deployment Configuration

#### Package.json Scripts
```json
{
  "scripts": {
    "dev": "node server.js",
    "start": "node server.js"
  }
}
```

#### Server Configuration
- **Port**: 3001 (or PORT environment variable)
- **Host**: 0.0.0.0 (accepts all connections)
- **File Upload**: Local storage in `/uploads` directory
- **CORS**: Enabled for all origins

#### Key Endpoints

**Authentication & User Management**
- `POST /api/auth/student-login-verify` - Student login verification
- `POST /api/auth/check-email` - Email existence check
- `POST /api/auth/resend-confirmation` - Resend confirmation email
- `POST /api/auth/ensure-profile` - Ensure user profile exists

**Profile Management**
- `POST /api/profile/upload-picture` - Upload profile picture
- `GET /api/uploads/:filename` - Serve uploaded files

**Admin Operations**
- `POST /api/admin/create-user` - Create new user
- `PUT /api/admin/users/:id` - Update user
- `DELETE /api/admin/users/:id` - Delete user
- `POST /api/admin/users/:id/activate` - Activate user
- `POST /api/admin/users/:id/deactivate` - Deactivate user
- `POST /api/admin/send-approval-email` - Send approval/rejection emails

**University Operations**
- `POST /api/university/bulk-upload-students` - Bulk upload student data

**System**
- `GET /health` - Health check
- `GET /api/diagnostic` - Server configuration diagnostic
- `GET /api/test` - Test endpoint

#### Environment Variables Required

```env
# Supabase Configuration
SUPABASE_URL=https://llfskketkhdqetriubjc.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImxsZnNra2V0a2hkcWV0cml1YmpjIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjU5MDEzOTMsImV4cCI6MjA4MTQ3NzM5M30.AtomcTsTl0gBcZFxsai9q7Dxs1nBmoZYkEZznj6zai8
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here

# Server Configuration
PORT=3001
NODE_ENV=production

# Frontend URL (for email links)
VITE_FRONTEND_URL=https://your-frontend-url.vercel.app
```

---

## Frontend Deployment

### Current Deployment: Vercel

**Frontend URL**: https://aiilp-frontend.vercel.app

### Deployment Configuration

#### Vercel Configuration (`vercel.json`)
```json
{
    "outputDirectory": "frontend/dist",
    "rewrites": [
        {
            "source": "/(.*)",
            "destination": "/index.html"
        }
    ]
}
```

#### Build Configuration
- **Build Command**: `npm run build` (from frontend directory)
- **Output Directory**: `frontend/dist`
- **Node.js Version**: 18.x
- **Framework Preset**: Vite

#### Environment Variables Required

```env
# Supabase Configuration
VITE_SUPABASE_URL=https://llfskketkhdqetriubjc.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImxsZnNra2V0a2hkcWV0cml1YmpjIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjU5MDEzOTMsImV4cCI6MjA4MTQ3NzM5M30.AtomcTsTl0gBcZFxsai9q7Dxs1nBmoZYkEZznj6zai8

# API Configuration
VITE_API_URL=https://aiilp-backend.onrender.com
```

---

## Environment Configuration

### Development Setup

#### Prerequisites
- Node.js 18.0.0+
- npm or yarn

#### Installation Steps

1. **Clone Repository**
   ```bash
   git clone <repository-url>
   cd AIILP
   ```

2. **Install Dependencies**
   ```bash
   npm run install-all
   ```

3. **Environment Setup**
   - Create `backend/.env` file with backend environment variables
   - Create `frontend/.env` file with frontend environment variables

4. **Run Development Servers**
   ```bash
   npm run dev
   ```
   This starts both frontend (port 5173) and backend (port 3001) concurrently.

#### Project Structure

```
AIILP/
├── backend/
│   ├── config/
│   │   └── supabase.js          # Supabase client configuration
│   ├── database/
│   │   ├── schema.sql           # Main database schema
│   │   ├── rls_policies.sql     # Row Level Security
│   │   └── [20+ migration files]
│   ├── services/
│   │   ├── authService.js
│   │   ├── adminService.js
│   │   └── applicationService.js
│   ├── uploads/                 # File upload directory
│   ├── server.js               # Main server file
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── package.json                 # Root package.json with workspaces
└── vercel.json                 # Vercel deployment configuration
```

---

## Deployment URLs

### Live URLs
- **Frontend (Vercel)**: https://aiilp-frontend.vercel.app
- **Backend (Render)**: https://aiilp-backend.onrender.com
- **Database (Supabase)**: https://llfskketkhdqetriubjc.supabase.co

### API Endpoints
- **Health Check**: https://aiilp-backend.onrender.com/health
- **API Test**: https://aiilp-backend.onrender.com/api/test
- **Diagnostic**: https://aiilp-backend.onrender.com/api/diagnostic

### Database Dashboard
- **Supabase Dashboard**: https://supabase.com/dashboard/project/llfskketkhdqetriubjc

---

## Troubleshooting

### Common Issues and Solutions

#### 1. Backend Deployment Issues

**Problem**: Service Role Key not configured
**Solution**: 
- Add `SUPABASE_SERVICE_ROLE_KEY` to Render environment variables
- Get the key from Supabase Dashboard → Project Settings → API

**Problem**: File uploads not working
**Solution**:
- Ensure `/uploads` directory exists and is writable
- Check file size limits (currently 5MB)
- Verify CORS configuration

#### 2. Frontend Deployment Issues

**Problem**: API calls failing
**Solution**:
- Verify `VITE_API_URL` environment variable
- Check CORS configuration on backend
- Ensure backend is deployed and accessible

**Problem**: Build failures
**Solution**:
- Check Node.js version compatibility (18.x)
- Verify all dependencies are installed
- Check for TypeScript/ESLint errors

#### 3. Database Issues

**Problem**: RLS policies blocking access
**Solution**:
- Review RLS policies in Supabase Dashboard
- Check user roles and permissions
- Verify service role key usage for admin operations

**Problem**: Connection timeouts
**Solution**:
- Check Supabase connection pooling
- Verify network connectivity
- Review query performance

#### 4. Authentication Issues

**Problem**: Email confirmation not working
**Solution**:
- Configure SMTP settings in Supabase Dashboard
- Check email templates
- Verify email delivery logs

**Problem**: Role-based access not working
**Solution**:
- Check user metadata for role assignment
- Verify profile creation on signup
- Review RLS policies

### Monitoring and Logs

#### Backend Monitoring
- Render provides built-in logs and metrics
- Check `/api/diagnostic` endpoint for configuration status
- Monitor error logs for authentication and database issues

#### Frontend Monitoring
- Vercel provides build and deployment logs
- Use browser console for runtime errors
- Monitor network requests in developer tools

#### Database Monitoring
- Supabase Dashboard provides real-time metrics
- Monitor query performance and connection usage
- Review auth logs for authentication issues

### Performance Optimization

#### Backend
- Implement database connection pooling
- Add response caching for static data
- Optimize database queries with proper indexing

#### Frontend
- Implement code splitting with lazy loading
- Optimize bundle size with tree shaking
- Use React Query for efficient data caching

#### Database
- Regularly analyze and optimize query performance
- Implement proper database indexing
- Monitor storage usage and cleanup old data

---

## Security Considerations

### Authentication & Authorization
- JWT tokens with proper expiration
- Role-based access control (RBAC)
- Row Level Security (RLS) on all tables
- Secure password storage with Supabase Auth

### Data Protection
- HTTPS enforced on all endpoints
- CORS properly configured
- Input validation and sanitization
- File upload restrictions (type, size)

### Environment Security
- Environment variables for sensitive data
- Service role key properly secured
- No hardcoded credentials in source code
- Regular security audits and updates

---

## Future Enhancements

### Planned Features
- Real-time notifications with WebSocket
- Advanced analytics and reporting
- Mobile app development
- Integration with external job boards
- AI-powered internship matching

### Technical Improvements
- Microservices architecture
- Container deployment with Docker
- CI/CD pipeline automation
- Advanced caching strategies
- Performance monitoring integration

---

## Support and Maintenance

### Regular Maintenance Tasks
- Database backups and verification
- Security updates and patches
- Performance monitoring and optimization
- Log review and error tracking
- User feedback collection and implementation

### Contact Information
- **Backend Issues**: Check Render logs and diagnostic endpoint
- **Frontend Issues**: Check Vercel deployment logs
- **Database Issues**: Use Supabase Dashboard tools
- **General Support**: Review project documentation and GitHub issues

---

*Last Updated: January 2026*
*Version: 1.0.0*
