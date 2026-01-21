# AIILP Platform - Database Setup Guide

## Database Overview

**Provider**: Supabase (PostgreSQL)
**URL**: https://llfskketkhdqetriubjc.supabase.co
**Dashboard**: https://supabase.com/dashboard/project/llfskketkhdqetriubjc

---

## Database Schema

### Core Tables

#### 1. profiles
User profiles and role management.

```sql
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  full_name TEXT,
  role TEXT NOT NULL DEFAULT 'student' CHECK (role IN ('student', 'university_admin', 'industry_admin', 'super_admin')),
  is_active BOOLEAN DEFAULT true,
  approval_status TEXT DEFAULT 'pending' CHECK (approval_status IN ('pending', 'approved', 'rejected')),
  profile_picture TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 2. students
Student-specific information.

```sql
CREATE TABLE students (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  email TEXT UNIQUE NOT NULL,
  student_id TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  credentials JSONB DEFAULT '{}',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 3. internships
Internship postings.

```sql
CREATE TABLE internships (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  company TEXT NOT NULL,
  location TEXT,
  type TEXT DEFAULT 'in_person' CHECK (type IN ('in_person', 'remote', 'hybrid')),
  duration TEXT,
  stipend TEXT,
  requirements TEXT,
  posted_by UUID REFERENCES profiles(id),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 4. applications
Student applications to internships.

```sql
CREATE TABLE applications (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  student_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  internship_id UUID REFERENCES internships(id) ON DELETE CASCADE,
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'under_review', 'accepted', 'rejected')),
  cover_letter TEXT,
  resume_url TEXT,
  feedback TEXT,
  applied_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 5. notifications
System notifications.

```sql
CREATE TABLE notifications (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  message TEXT NOT NULL,
  type TEXT DEFAULT 'info' CHECK (type IN ('info', 'success', 'warning', 'error')),
  is_read BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## Setup Instructions

### 1. Initial Database Creation

Run the following scripts in order:

#### a) Main Schema
```bash
# Execute in Supabase SQL Editor
# File: backend/database/schema.sql
```

#### b) Row Level Security
```bash
# File: backend/database/rls_policies.sql
```

#### c) Storage Setup
```bash
# File: backend/database/storage_setup.sql
```

#### d) Notifications Setup
```bash
# File: backend/database/create_notifications_table.sql
```

### 2. Row Level Security (RLS) Policies

#### Profile Access
```sql
-- Users can view their own profile
CREATE POLICY "Users can view own profile" ON profiles
  FOR SELECT USING (auth.uid() = id);

-- Users can update their own profile
CREATE POLICY "Users can update own profile" ON profiles
  FOR UPDATE USING (auth.uid() = id);

-- Admins can view all profiles
CREATE POLICY "Admins can view all profiles" ON profiles
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM profiles 
      WHERE id = auth.uid() 
      AND role IN ('university_admin', 'industry_admin', 'super_admin')
    )
  );
```

#### Student Access
```sql
-- Students can view their own student record
CREATE POLICY "Students can view own record" ON students
  FOR SELECT USING (auth.uid() = user_id);

-- Admins can view all student records
CREATE POLICY "Admins can view all students" ON students
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM profiles 
      WHERE id = auth.uid() 
      AND role IN ('university_admin', 'industry_admin', 'super_admin')
    )
  );
```

### 3. Functions and Triggers

#### Update Timestamp Trigger
```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ language 'plpgsql';

-- Apply to relevant tables
CREATE TRIGGER update_profiles_updated_at BEFORE UPDATE ON profiles
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

#### Notification Triggers
```sql
-- Trigger for new applications
CREATE OR REPLACE FUNCTION notify_new_application()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO notifications (user_id, title, message, type)
  SELECT 
    posted_by, 
    'New Application Received',
    'A new application has been submitted for your internship posting.',
    'info'
  FROM internships WHERE id = NEW.internship_id;
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

## Sample Data

### Insert Sample Admin
```sql
-- Create super admin
INSERT INTO profiles (id, email, full_name, role, approval_status)
VALUES (
  'admin-uuid-here',
  'admin@aiilp.com',
  'System Administrator',
  'super_admin',
  'approved'
);
```

### Insert Sample Students
```sql
-- Sample student data
INSERT INTO students (user_id, email, student_id, name, credentials)
VALUES 
  ('student-uuid-1', 'john.doe@university.edu', 'STU001', 'John Doe', '{"password": "temp123"}'),
  ('student-uuid-2', 'jane.smith@university.edu', 'STU002', 'Jane Smith', '{"password": "temp456"}');
```

### Insert Sample Internships
```sql
INSERT INTO internships (title, description, company, location, type, duration, stipend, requirements, posted_by)
VALUES 
  (
    'Software Development Intern',
    'Join our team to work on cutting-edge web applications.',
    'Tech Corp',
    'San Francisco, CA',
    'remote',
    '3 months',
    '$2000/month',
    'Experience with React, Node.js, and PostgreSQL required.',
    'admin-uuid-here'
  );
```

---

## Database Maintenance

### 1. Regular Backups

Supabase provides automatic daily backups. For additional safety:

1. **Manual Backups**: Create manual backups before major changes
2. **Point-in-Time Recovery**: Configure for critical data
3. **Local Backups**: Export critical tables periodically

### 2. Performance Optimization

#### Indexes
```sql
-- Create indexes for frequently queried columns
CREATE INDEX idx_profiles_email ON profiles(email);
CREATE INDEX idx_profiles_role ON profiles(role);
CREATE INDEX idx_students_user_id ON students(user_id);
CREATE INDEX idx_applications_student_id ON applications(student_id);
CREATE INDEX idx_applications_internship_id ON applications(internship_id);
CREATE INDEX idx_notifications_user_id ON notifications(user_id);
CREATE INDEX idx_notifications_is_read ON notifications(is_read);
```

#### Query Optimization
- Use `EXPLAIN ANALYZE` to analyze slow queries
- Add appropriate indexes based on query patterns
- Consider partitioning large tables by date

### 3. Security

#### Regular Security Tasks
- Review RLS policies quarterly
- Audit user permissions
- Monitor authentication logs
- Update service role keys if compromised

#### Data Privacy
- Implement data retention policies
- Regular cleanup of old notifications
- Anonymize old application data if needed

---

## Monitoring and Analytics

### 1. Supabase Dashboard

Monitor:
- **Database Usage**: Storage, bandwidth, row count
- **Performance**: Query times, connection pool
- **Authentication**: User signups, login attempts
- **Real-time**: Active subscriptions

### 2. Custom Analytics

Create views for reporting:

```sql
-- Application statistics
CREATE VIEW application_stats AS
SELECT 
  DATE_TRUNC('month', applied_at) as month,
  COUNT(*) as total_applications,
  COUNT(CASE WHEN status = 'accepted' THEN 1 END) as accepted,
  COUNT(CASE WHEN status = 'rejected' THEN 1 END) as rejected
FROM applications
GROUP BY DATE_TRUNC('month', applied_at)
ORDER BY month DESC;

-- User activity
CREATE VIEW user_activity AS
SELECT 
  p.role,
  COUNT(*) as user_count,
  COUNT(CASE WHEN p.is_active = true THEN 1 END) as active_users
FROM profiles p
GROUP BY p.role;
```

---

## Troubleshooting

### Common Issues

#### 1. RLS Policy Blocking Access
```sql
-- Check current RLS status
SELECT schemaname, tablename, rowsecurity 
FROM pg_tables 
WHERE schemaname = 'public';

-- Check existing policies
SELECT schemaname, tablename, policyname, permissive, roles, cmd, qual 
FROM pg_policies 
WHERE schemaname = 'public';
```

#### 2. Connection Issues
- Check connection pool settings
- Verify service role key permissions
- Monitor database load

#### 3. Performance Issues
```sql
-- Find slow queries
SELECT query, mean_time, calls, total_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;
```

### Recovery Procedures

#### 1. Data Recovery
1. Use point-in-time recovery for recent changes
2. Restore from manual backup for older data
3. Use transaction logs for specific record recovery

#### 2. User Account Recovery
```sql
-- Reset user password (admin only)
UPDATE auth.users 
SET encrypted_password = crypt('newpassword', gen_salt('bf'))
WHERE email = 'user@example.com';
```

---

## Migration Guide

### Version Control

Track database changes using migration files in `backend/database/`:

1. **Schema Changes**: `schema.sql`
2. **RLS Updates**: `rls_policies.sql`
3. **Feature Additions**: Feature-specific SQL files
4. **Bug Fixes**: `fix_*.sql` files

### Deployment Process

1. **Staging Environment**: Test all migrations on staging
2. **Backup**: Create backup before production migration
3. **Rollback Plan**: Have rollback scripts ready
4. **Monitoring**: Watch for errors post-deployment

---

## Integration Points

### 1. Backend Integration

The backend connects to Supabase using:
- **Anon Key**: For client-side operations
- **Service Role Key**: For admin operations

### 2. Frontend Integration

Frontend uses Supabase JS client for:
- **Authentication**: User signup/login
- **Real-time**: Live notifications
- **File Storage**: Profile pictures (future enhancement)

### 3. External Services

- **Email**: Supabase SMTP configuration
- **File Storage**: Currently local, can migrate to Supabase Storage
- **Analytics**: Can integrate with Supabase Functions

---

## Best Practices

### 1. Security
- Always use RLS policies
- Never expose service role key to frontend
- Implement proper authentication flows
- Regular security audits

### 2. Performance
- Use appropriate indexes
- Optimize queries
- Implement caching where appropriate
- Monitor database performance

### 3. Scalability
- Design for horizontal scaling
- Use connection pooling
- Implement proper data archiving
- Plan for capacity growth

### 4. Data Integrity
- Use foreign key constraints
- Implement proper validation
- Use transactions for multi-table operations
- Regular data consistency checks

---

## Contact and Support

- **Database Dashboard**: https://supabase.com/dashboard/project/llfskketkhdqetriubjc
- **Documentation**: Supabase official documentation
- **Support**: Check backend logs for database-related errors

---

*Last Updated: January 2026*
*Database Version: PostgreSQL 15 (Supabase)*
