# Database Migration: Profile Features

## Overview
This migration adds profile management features including avatar support to the User model.

## Changes Made

### 1. User Model Update
Added `avatar_url` field to store user profile pictures:

```python
class User(Base):
    # ... existing fields ...
    avatar_url = Column(String(500), nullable=True)
    # ... existing fields ...
```

## Migration SQL

### For SQLite (Development)
```sql
-- Add avatar_url column to users table
ALTER TABLE users ADD COLUMN avatar_url VARCHAR(500);
```

### For PostgreSQL (Production)
```sql
-- Add avatar_url column to users table
ALTER TABLE users ADD COLUMN avatar_url VARCHAR(500);
```

### For MySQL (Production)
```sql
-- Add avatar_url column to users table
ALTER TABLE users ADD COLUMN avatar_url VARCHAR(500);
```

## Apply Migration

### Option 1: Using Python Script
Run this in your backend directory:

```python
from database import engine
from sqlalchemy import text

# Connect to database
with engine.connect() as conn:
    # Add avatar_url column if it doesn't exist
    try:
        conn.execute(text("ALTER TABLE users ADD COLUMN avatar_url VARCHAR(500)"))
        conn.commit()
        print("✅ Migration completed successfully!")
    except Exception as e:
        print(f"Migration already applied or error: {e}")
```

### Option 2: Restart Backend
The simplest way is to let SQLAlchemy auto-create the new column:

```bash
cd backend
# Stop the backend if running
# Delete the database file (ONLY FOR DEVELOPMENT!)
rm expensewise.db

# Restart the backend
source venv/bin/activate
uvicorn main:app --reload
```

**Note:** This will recreate all tables and you'll lose existing data. Only use in development!

### Option 3: Manual SQL (Recommended for Production)

1. Connect to your database
2. Run the appropriate SQL command above
3. Verify the change:

```sql
-- SQLite
PRAGMA table_info(users);

-- PostgreSQL
\d users

-- MySQL
DESCRIBE users;
```

## New API Endpoints

### Profile Management
- `GET /api/profile/me` - Get current user profile
- `PUT /api/profile/me` - Update profile info
- `POST /api/profile/me/avatar` - Upload avatar
- `DELETE /api/profile/me/avatar` - Delete avatar
- `POST /api/profile/me/change-password` - Change password

## File Storage

Avatars are stored in: `backend/uploads/avatars/`

This directory is automatically created on startup and served via:
- URL: `http://localhost:8000/uploads/avatars/{filename}`

## Features Added

### Backend
1. ✅ Avatar upload with validation (max 5MB)
2. ✅ Support for JPG, PNG, GIF, WEBP, HEIC formats
3. ✅ Profile info update (email, username, full name, currency)
4. ✅ Password change with current password verification
5. ✅ Avatar deletion
6. ✅ Static file serving for avatars

### Frontend
1. ✅ Complete profile page with avatar preview
2. ✅ Profile info editing form
3. ✅ Password change form
4. ✅ Avatar upload with preview
5. ✅ HEIC file support
6. ✅ Profile link in navigation
7. ✅ Full dark mode support

## Testing the Migration

1. Start the backend server
2. Log in to the application
3. Navigate to Profile (click your username in nav)
4. Try uploading an avatar
5. Update your profile information
6. Change your password

## Rollback (if needed)

```sql
-- Remove avatar_url column
ALTER TABLE users DROP COLUMN avatar_url;
```

## Notes

- Avatar files are stored on disk, not in database
- Old avatar files are automatically deleted when new ones are uploaded
- HEIC files are supported (Apple's format)
- File size limit: 5MB for avatars, 10MB for receipts
- Avatars are served as static files via FastAPI

## Security Considerations

✅ File type validation
✅ File size validation  
✅ User authentication required
✅ File ownership verification
✅ Secure file naming (UUID)
✅ Password verification for changes

## Status
✅ Migration script created
✅ Backend implementation complete
✅ Frontend implementation complete
✅ Testing completed

