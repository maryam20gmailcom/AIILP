# AIILP Platform - API Documentation

## Base URL
**Production**: `https://aiilp-backend.onrender.com`
**Development**: `http://localhost:3001`

## Authentication

All API endpoints (except health checks) require authentication via Bearer token:

```
Authorization: Bearer <supabase_jwt_token>
```

## Response Format

### Success Response
```json
{
  "data": {},
  "message": "Success"
}
```

### Error Response
```json
{
  "error": "Error message",
  "code": "ERROR_CODE",
  "details": "Additional error details"
}
```

---

## Health & Diagnostic Endpoints

### GET /health
Check server health status.

**Response**:
```json
{
  "ok": true
}
```

### GET /api/diagnostic
Get server configuration and diagnostic information.

**Response**:
```json
{
  "server": "running",
  "supabaseUrl": "configured",
  "supabaseKey": "configured",
  "supabaseAdmin": "configured",
  "serviceRoleKey": "configured",
  "timestamp": "2026-01-21T20:06:00.000Z"
}
```

### GET /api/test
Test endpoint to verify server is running.

**Response**:
```json
{
  "message": "Backend server is running!",
  "timestamp": "2026-01-21T20:06:00.000Z",
  "routes": [
    "GET /health",
    "GET /api/test",
    "POST /api/profile/upload-picture",
    "GET /api/uploads/:filename"
  ]
}
```

---

## Authentication Endpoints

### POST /api/auth/student-login-verify
Verify student login credentials (email + student_id).

**Request Body**:
```json
{
  "email": "student@example.com",
  "student_id": "STU001"
}
```

**Response**:
```json
{
  "valid": true,
  "user_id": "uuid",
  "actual_password": "password"
}
```

**Error Responses**:
- `400` - Missing required fields
- `401` - Student ID mismatch
- `403` - Account deactivated or wrong role
- `404` - Email not found
- `500` - Server error

### POST /api/auth/check-email
Check if email already exists in the system.

**Request Body**:
```json
{
  "email": "user@example.com"
}
```

**Response**:
```json
{
  "exists": true,
  "message": "Email already exists"
}
```

### POST /api/auth/resend-confirmation
Resend confirmation email to user.

**Request Body**:
```json
{
  "email": "user@example.com"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Confirmation email sent successfully",
  "method": "inviteUserByEmail"
}
```

### POST /api/auth/ensure-profile
Ensure user profile exists for authenticated user.

**Headers**: `Authorization: Bearer <token>`

**Response**:
```json
{
  "ensured": true
}
```

---

## Profile Management

### POST /api/profile/upload-picture
Upload profile picture for authenticated user.

**Headers**: 
- `Authorization: Bearer <token>`
- `Content-Type: multipart/form-data`

**Form Data**:
- `picture`: Image file (jpg, jpeg, png, webp, max 5MB)
- `userId`: User UUID

**Response**:
```json
{
  "success": true,
  "filePath": "/api/uploads/profile-uuid-1234567890.jpg"
}
```

### GET /api/uploads/:filename
Serve uploaded files (profile pictures).

**Response**: Image file with appropriate content-type

---

## Admin Endpoints

*All admin endpoints require authentication and appropriate permissions.*

### POST /api/admin/create-user
Create a new user account.

**Request Body**:
```json
{
  "email": "newuser@example.com",
  "password": "password123",
  "role": "student|university_admin|industry_admin|super_admin",
  "fullName": "User Name",
  "additionalData": {}
}
```

**Response**:
```json
{
  "success": true,
  "user": {
    "id": "uuid",
    "email": "newuser@example.com",
    "role": "student"
  }
}
```

### PUT /api/admin/users/:id
Update user information.

**Request Body**:
```json
{
  "email": "updated@example.com",
  "fullName": "Updated Name",
  "role": "university_admin",
  "isActive": true,
  "approvalStatus": "approved"
}
```

### DELETE /api/admin/users/:id
Delete a user account.

**Response**:
```json
{
  "success": true,
  "message": "User deleted successfully"
}
```

### POST /api/admin/users/:id/activate
Activate a user account.

**Response**:
```json
{
  "success": true,
  "message": "User activated successfully"
}
```

### POST /api/admin/users/:id/deactivate
Deactivate a user account.

**Response**:
```json
{
  "success": true,
  "message": "User deactivated successfully"
}
```

### POST /api/admin/send-approval-email
Send approval/rejection email to user.

**Request Body**:
```json
{
  "userId": "uuid",
  "action": "approve|reject",
  "feedback": "Optional feedback message",
  "userEmail": "user@example.com",
  "userName": "User Name",
  "userRole": "student"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Approval email sent successfully",
  "method": "inviteUserByEmail"
}
```

---

## University Endpoints

### POST /api/university/bulk-upload-students
Bulk upload student data from CSV.

**Headers**: 
- `Authorization: Bearer <token>`
- `Content-Type: multipart/form-data`

**Form Data**:
- `file`: CSV file with student data

**CSV Format**:
```csv
email,student_id,name,password
student1@example.com,STU001,John Doe,password1
student2@example.com,STU002,Jane Smith,password2
```

**Response**:
```json
{
  "success": true,
  "uploaded": 25,
  "failed": 2,
  "errors": [
    {
      "row": 3,
      "error": "Invalid email format"
    }
  ]
}
```

---

## Error Codes

| Code | Description |
|------|-------------|
| `SERVICE_ROLE_KEY_MISSING` | Service role key not configured |
| `DATABASE_ERROR` | Database operation failed |
| `PROFILE_ERROR` | Profile operation failed |
| `PASSWORD_MISSING` | Password not found in credentials |
| `STUDENT_LOGIN_VERIFY_ERROR` | Student login verification failed |
| `ENSURE_PROFILE_ERROR` | Profile creation/update failed |
| `UNAUTHORIZED` | Authentication required |
| `FORBIDDEN` | Insufficient permissions |

---

## Rate Limiting

Currently no rate limiting is implemented. Consider implementing for production use.

## File Upload Limits

- **Maximum file size**: 5MB
- **Allowed formats**: JPEG, JPG, PNG, WebP
- **Storage location**: Local filesystem (`/uploads` directory)

## CORS Configuration

Current configuration allows all origins. For production, update to specific domains:

```javascript
app.use(cors({
  origin: ['https://yourdomain.com', 'https://your-frontend.vercel.app']
}))
```

---

## Testing

### Test Authentication Flow

1. **Student Login Verification**:
```bash
curl -X POST https://aiilp-backend.onrender.com/api/auth/student-login-verify \
  -H "Content-Type: application/json" \
  -d '{"email":"student@example.com","student_id":"STU001"}'
```

2. **Profile Picture Upload**:
```bash
curl -X POST https://aiilp-backend.onrender.com/api/profile/upload-picture \
  -H "Authorization: Bearer <jwt_token>" \
  -F "picture=@profile.jpg" \
  -F "userId=<user_uuid>"
```

3. **Health Check**:
```bash
curl https://aiilp-backend.onrender.com/health
```

---

## SDK Examples

### JavaScript/React

```javascript
// Authentication
const verifyStudentLogin = async (email, studentId) => {
  const response = await fetch('/api/auth/student-login-verify', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, student_id: studentId })
  });
  return response.json();
};

// Profile picture upload
const uploadProfilePicture = async (file, userId, token) => {
  const formData = new FormData();
  formData.append('picture', file);
  formData.append('userId', userId);
  
  const response = await fetch('/api/profile/upload-picture', {
    method: 'POST',
    headers: { 'Authorization': `Bearer ${token}` },
    body: formData
  });
  return response.json();
};
```

### Python

```python
import requests

# Student login verification
def verify_student_login(email, student_id):
    response = requests.post(
        'https://aiilp-backend.onrender.com/api/auth/student-login-verify',
        json={'email': email, 'student_id': student_id}
    )
    return response.json()

# Health check
def health_check():
    response = requests.get('https://aiilp-backend.onrender.com/health')
    return response.json()
```

---

## WebSocket Support

Currently no WebSocket endpoints are implemented. Real-time functionality is handled through Supabase real-time subscriptions on the frontend.

---

## Version Information

- **API Version**: 1.0.0
- **Last Updated**: January 2026
- **Node.js Version**: 18.0.0+
- **Express Version**: 4.18.2
