# 🚀 ExpenseWise - Quick Start Guide

Get up and running with ExpenseWise in 5 minutes!

## Prerequisites Checklist

- [ ] Python 3.8+ installed
- [ ] Node.js 18+ installed  
- [ ] MySQL 8.0+ installed and running
- [ ] Git installed

## 🏃‍♂️ Super Quick Setup

### Option 1: Docker (Easiest - 2 minutes)

```bash
# 1. Clone and navigate
git clone <repo-url>
cd expensewise

# 2. Start everything
docker-compose up -d

# 3. Open browser
# Frontend: http://localhost:3000
# API: http://localhost:8000/docs
```

Done! 🎉

### Option 2: Manual Setup (5 minutes)

#### Terminal 1 - Database
```bash
# Create database
mysql -u root -p
CREATE DATABASE expensewise;
EXIT;
```

#### Terminal 2 - Backend
```bash
cd backend

# Setup Python environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install and configure
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your MySQL password

# Run backend
uvicorn main:app --reload
```

✅ Backend running at http://localhost:8000

#### Terminal 3 - Frontend
```bash
cd frontend

# Install and run
npm install
echo "API_BASE_URL=http://localhost:8000/api" > .env
npm run dev
```

✅ Frontend running at http://localhost:3000

## 📝 First Steps

1. **Register**: Go to http://localhost:3000 → Click "Get Started"
2. **Create Wallet**: Dashboard → Wallets → Add Wallet (e.g., "Cash")
3. **Create Category**: Categories → Add Category (e.g., "Food")
4. **Add Transaction**: Transactions → Add Transaction
5. **View Analytics**: Check your dashboard for insights!

## 🎯 Common Commands

### Backend
```bash
# Activate venv
source backend/venv/bin/activate

# Run server
cd backend && uvicorn main:app --reload

# Run on different port
uvicorn main:app --port 8001

# View API docs
open http://localhost:8000/docs
```

### Frontend
```bash
# Dev mode
cd frontend && npm run dev

# Build
npm run build

# Preview production
npm run preview
```

### Database
```bash
# Connect to MySQL
mysql -u root -p expensewise

# Backup
mysqldump -u root -p expensewise > backup.sql

# Restore
mysql -u root -p expensewise < backup.sql
```

### Docker
```bash
# Start
docker-compose up -d

# Stop
docker-compose down

# View logs
docker-compose logs -f

# Rebuild
docker-compose up -d --build
```

## 🐛 Quick Troubleshooting

### Backend won't start
```bash
# Check Python version
python --version  # Should be 3.8+

# Reinstall dependencies
pip install -r requirements.txt --force-reinstall

# Check if port is in use
lsof -i :8000
```

### Frontend won't start
```bash
# Check Node version
node --version  # Should be 18+

# Clear and reinstall
rm -rf node_modules package-lock.json
npm install

# Try different port
PORT=3001 npm run dev
```

### Database connection failed
```bash
# Check if MySQL is running
mysqladmin ping

# Check credentials in .env
cat backend/.env

# Verify database exists
mysql -u root -p -e "SHOW DATABASES;"
```

### CORS errors
- Check backend is running
- Verify API_BASE_URL in frontend/.env
- Check CORS settings in backend/main.py

## 📚 Quick Links

- **API Docs**: http://localhost:8000/docs
- **Frontend**: http://localhost:3000
- **Full Guide**: See [SETUP_GUIDE.md](SETUP_GUIDE.md)
- **Features**: See [FEATURES_RECOMMENDATIONS.md](FEATURES_RECOMMENDATIONS.md)
- **Database**: See [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)

## 💻 Development Workflow

```bash
# 1. Start MySQL (once)
brew services start mysql  # macOS
# or check your OS

# 2. Start backend (Terminal 1)
cd backend
source venv/bin/activate
uvicorn main:app --reload

# 3. Start frontend (Terminal 2)
cd frontend
npm run dev

# 4. Code and test!
# Changes auto-reload in both backend and frontend
```

## 🔑 Default Test Data

After registration, try creating:

**Wallets:**
- Cash on Hand ($500)
- Bank Account ($5,000)
- Credit Card ($0)

**Categories:**
- Food & Dining (Budget: $500)
- Transportation (Budget: $200)
- Entertainment (Budget: $300)
- Salary (no budget)

**Transactions:**
- Income: Salary ($5,000)
- Expense: Lunch ($45.50)
- Expense: Uber ($30)
- Transfer: Bank → Cash ($200)

## ⚡ Pro Tips

1. **API Testing**: Use the built-in Swagger UI at `/docs`
2. **Hot Reload**: Both backend and frontend auto-reload on changes
3. **Database GUI**: Use MySQL Workbench or TablePlus
4. **API Client**: Use Postman or Insomnia for API testing
5. **Extensions**: Install Volar for Vue.js in VS Code

## 🎓 Learning Resources

- **FastAPI**: https://fastapi.tiangolo.com/
- **Nuxt.js**: https://nuxt.com/
- **Tailwind**: https://tailwindcss.com/
- **Vue 3**: https://vuejs.org/
- **Pinia**: https://pinia.vuejs.org/

## 📦 Production Deployment

Quick deploy checklist:

1. Change SECRET_KEY in backend/.env
2. Use production database
3. Build frontend: `npm run build`
4. Use gunicorn for backend
5. Configure domain and SSL
6. Set up backups
7. Enable monitoring

See full README for detailed deployment instructions.

## 🆘 Getting Help

1. Check [SETUP_GUIDE.md](SETUP_GUIDE.md) for detailed setup
2. Review error messages carefully
3. Check logs (terminal output)
4. Try the troubleshooting section above
5. Open an issue on GitHub

## ✨ What's Next?

After setup:
1. Explore all pages (Dashboard, Wallets, Transactions, etc.)
2. Try all transaction types (Income, Expense, Transfer)
3. Check analytics for different periods
4. Read [FEATURES_RECOMMENDATIONS.md](FEATURES_RECOMMENDATIONS.md) for future enhancements
5. Start customizing for your needs!

---

**Happy Expense Tracking! 💰**

Need more help? Check the full [README.md](README.md) or [SETUP_GUIDE.md](SETUP_GUIDE.md)


