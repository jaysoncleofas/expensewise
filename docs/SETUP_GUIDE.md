# ExpenseWise Setup Guide

This guide will walk you through setting up ExpenseWise on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8+** ([Download](https://www.python.org/downloads/))
- **Node.js 18+** ([Download](https://nodejs.org/))
- **MySQL 8.0+** ([Download](https://dev.mysql.com/downloads/mysql/))
- **Git** ([Download](https://git-scm.com/downloads))

## Step-by-Step Setup

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd expensewise
```

### Step 2: Database Setup

#### 2.1 Start MySQL

Make sure MySQL is running on your system.

**macOS (using Homebrew):**
```bash
brew services start mysql
```

**Linux:**
```bash
sudo systemctl start mysql
```

**Windows:**
- Start MySQL from Services or MySQL Workbench

#### 2.2 Create Database

Open MySQL command line or MySQL Workbench:

```bash
mysql -u root -p
```

Create the database:
```sql
CREATE DATABASE expensewise CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Optional: Create a dedicated user
CREATE USER 'expensewise_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON expensewise.* TO 'expensewise_user'@'localhost';
FLUSH PRIVILEGES;

-- Exit MySQL
EXIT;
```

### Step 3: Backend Setup

#### 3.1 Navigate to Backend Directory
```bash
cd backend
```

#### 3.2 Create Virtual Environment
```bash
python -m venv venv
```

#### 3.3 Activate Virtual Environment

**macOS/Linux:**
```bash
source venv/bin/activate
```

**Windows:**
```bash
venv\Scripts\activate
```

#### 3.4 Install Dependencies
```bash
pip install -r requirements.txt
```

#### 3.5 Configure Environment Variables

Create `.env` file:
```bash
cp .env.example .env
```

Edit `.env` with your settings:
```env
DATABASE_URL=mysql+pymysql://root:your_mysql_password@localhost:3306/expensewise
SECRET_KEY=your-super-secret-key-change-this-to-something-random
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

**Generate a secure SECRET_KEY:**
```python
# Run this in Python
import secrets
print(secrets.token_urlsafe(32))
```

#### 3.6 Initialize Database Tables

The tables will be created automatically when you first run the application.

#### 3.7 Start Backend Server
```bash
uvicorn main:app --reload
```

The backend should now be running at `http://localhost:8000`

**Verify by visiting:** `http://localhost:8000/docs`

### Step 4: Frontend Setup

Open a new terminal window.

#### 4.1 Navigate to Frontend Directory
```bash
cd frontend
```

#### 4.2 Install Dependencies
```bash
npm install
```

#### 4.3 Configure Environment

Create `.env` file:
```env
API_BASE_URL=http://localhost:8000/api
```

#### 4.4 Start Frontend Server
```bash
npm run dev
```

The frontend should now be running at `http://localhost:3000`

### Step 5: Test the Application

1. Open your browser and go to `http://localhost:3000`
2. Click "Get Started" or "Register"
3. Create a new account
4. Login with your credentials
5. Start using ExpenseWise!

## Quick Test Checklist

- [ ] Backend is running at `http://localhost:8000`
- [ ] API docs accessible at `http://localhost:8000/docs`
- [ ] Frontend is running at `http://localhost:3000`
- [ ] Can register a new user
- [ ] Can login successfully
- [ ] Can create a wallet
- [ ] Can create a category
- [ ] Can add a transaction
- [ ] Dashboard shows correct data

## Alternative: Docker Setup (Easiest)

If you have Docker installed, you can run the entire stack with one command:

### Prerequisites
- Docker Desktop ([Download](https://www.docker.com/products/docker-desktop/))

### Steps

1. Clone the repository:
```bash
git clone <repository-url>
cd expensewise
```

2. Start all services:
```bash
docker-compose up -d
```

3. Wait for services to start (may take a minute)

4. Access the application:
   - Frontend: `http://localhost:3000`
   - Backend: `http://localhost:8000`
   - API Docs: `http://localhost:8000/docs`

5. Stop services:
```bash
docker-compose down
```

## Troubleshooting

### Backend Issues

#### Database Connection Error
```
Error: Cannot connect to database
```

**Solutions:**
- Ensure MySQL is running
- Check database credentials in `.env`
- Verify database exists: `mysql -u root -p -e "SHOW DATABASES;"`
- Check MySQL is listening on port 3306

#### Import Errors
```
ModuleNotFoundError: No module named 'fastapi'
```

**Solutions:**
- Ensure virtual environment is activated
- Reinstall requirements: `pip install -r requirements.txt`

#### Port Already in Use
```
Error: Address already in use
```

**Solution:**
Change the port:
```bash
uvicorn main:app --reload --port 8001
```

### Frontend Issues

#### Cannot Connect to Backend
```
Network Error / CORS Error
```

**Solutions:**
- Ensure backend is running
- Check `API_BASE_URL` in frontend `.env`
- Verify backend CORS settings in `main.py`

#### npm Install Fails
```
npm ERR! code ERESOLVE
```

**Solution:**
```bash
npm install --legacy-peer-deps
```

#### Port Already in Use
```
Error: Port 3000 is already in use
```

**Solution:**
Change port in `nuxt.config.ts` or:
```bash
PORT=3001 npm run dev
```

### MySQL Issues

#### Can't Connect to MySQL Server
**Solutions:**
- Start MySQL service
- Check if MySQL is running: `mysql -u root -p`
- Verify MySQL port: `netstat -an | grep 3306`

#### Access Denied
**Solutions:**
- Check username and password
- Reset MySQL password if needed
- Grant proper privileges to user

## Default Credentials for Testing

You'll need to create your own account on first run. There are no default credentials.

## Next Steps

After setup:
1. Read the [User Guide](README.md#-usage-guide)
2. Explore the [API Documentation](http://localhost:8000/docs)
3. Check [Feature List](README.md#-features)

## Getting Help

If you encounter issues:
1. Check this troubleshooting section
2. Review error messages carefully
3. Check backend logs (terminal running backend)
4. Check frontend console (browser developer tools)
5. Open an issue on GitHub

## Production Deployment

For production deployment, see:
- [Backend Deployment Guide](backend/README.md#production-deployment)
- [Frontend Deployment Guide](frontend/README.md#deployment)

## Updating the Application

To update to the latest version:

```bash
# Pull latest changes
git pull

# Update backend
cd backend
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt

# Update frontend
cd ../frontend
npm install

# Restart both servers
```

## Uninstalling

To completely remove ExpenseWise:

1. Stop all running servers
2. Drop the database:
```sql
DROP DATABASE expensewise;
```
3. Delete the project directory
4. Remove virtual environment and node_modules

---

**Congratulations!** 🎉 You've successfully set up ExpenseWise. Start managing your expenses efficiently!


