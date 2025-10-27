# HEIC Support & Profile Feature - Quick Setup Guide

## 🎉 What's New

### 1. Profile Management
- Upload and manage your profile picture
- Edit your personal information
- Change your password
- Full dark mode support

### 2. HEIC Image Support
- Upload HEIC files (Apple's format) for both avatars and receipts
- Perfect for iPhone/iPad users!

## 🚀 Quick Start

### Step 1: Update Database
Run this command in your backend directory to add the avatar field:

```bash
cd backend
source venv/bin/activate  # or 'venv\Scripts\activate' on Windows
python3
```

Then in Python:
```python
from database import engine
from sqlalchemy import text

with engine.connect() as conn:
    try:
        conn.execute(text("ALTER TABLE users ADD COLUMN avatar_url VARCHAR(500)"))
        conn.commit()
        print("✅ Database updated!")
    except Exception as e:
        print("Already updated or error:", e)
    
exit()
```

### Step 2: Start Backend
```bash
# Make sure you're in the backend directory
cd backend
source venv/bin/activate

# Start the server
uvicorn main:app --reload
```

The backend should now be running at `http://localhost:8000`

### Step 3: Start Frontend
Open a new terminal:

```bash
cd frontend
npm run dev
```

Frontend at `http://localhost:3000`

## ✅ Test the Features

### Profile Management
1. Log in to your account
2. Click on your username (with profile icon) in the top-right
3. You'll see your profile page with:
   - Avatar section (upload/change/remove)
   - Personal information form
   - Password change form

### Upload HEIC Images
**For Avatars:**
1. Go to Profile page
2. Click the camera icon on your avatar
3. Select a HEIC image (e.g., from iPhone)
4. Click "Save Photo"

**For Receipts:**
1. Go to any transaction
2. Attach receipt
3. Select HEIC image
4. Upload!

## 📝 Supported File Types

### Profile Avatars (Max 5MB)
- ✅ JPG/JPEG
- ✅ PNG
- ✅ GIF
- ✅ WEBP
- ✅ HEIC/HEIF

### Receipt Attachments (Max 10MB)
- ✅ JPG/JPEG
- ✅ PNG
- ✅ GIF
- ✅ HEIC/HEIF
- ✅ PDF

## 🎨 Features at a Glance

### Profile Page Features
- **Avatar Upload**: Drag or click to upload
- **Profile Info**: Edit email, username, full name, currency
- **Password Change**: Secure password update
- **Dark Mode**: Full support for dark theme
- **Responsive**: Works on desktop and mobile

### HEIC Support
- Automatically detected by file extension
- Works even if browser doesn't show MIME type
- Seamless upload from iPhone/iPad
- No conversion needed!

## 🐛 Troubleshooting

### "Migration failed" or "Column already exists"
This is fine! It means the database was already updated. Just continue.

### "File type not allowed"
Make sure you're uploading an image file. Check the file extension:
- `.jpg`, `.jpeg`, `.png`, `.gif`, `.heic`, `.heif` ✅
- `.webp` ✅ (for avatars)
- `.pdf` ✅ (for receipts only)

### Avatar doesn't show preview (HEIC)
Some browsers can't preview HEIC files, but they'll still upload successfully! The server handles them correctly.

### "Email already registered"
Try a different email - each email can only be used once.

### "Current password is incorrect"
Double-check your current password when changing it.

## 📱 Mobile Testing

The profile page is fully responsive! Test on:
- iPhone/iPad Safari (best HEIC support)
- Android Chrome
- Desktop browsers

## 🎯 What to Test

- [ ] Upload a profile picture
- [ ] Change your profile picture
- [ ] Remove your profile picture
- [ ] Update your email
- [ ] Update your username
- [ ] Update your full name
- [ ] Change your home currency
- [ ] Change your password
- [ ] Upload a HEIC image as avatar (from iPhone)
- [ ] Upload a HEIC receipt
- [ ] Test dark mode
- [ ] Test on mobile

## 📸 Screenshots Locations

After uploading:
- Avatars stored in: `backend/uploads/avatars/`
- Receipts stored in: `backend/uploads/receipts/`

## 🔐 Security Notes

- All operations require authentication
- Passwords are hashed with bcrypt
- Old avatars are automatically deleted
- File size limits prevent abuse
- File type validation prevents malicious uploads

## 🎉 You're All Set!

Enjoy your new profile management features and seamless HEIC support! 

If you encounter any issues, check:
1. Backend is running on port 8000
2. Frontend is running on port 3000
3. You're logged in
4. Database migration was successful

Happy uploading! 📸✨

