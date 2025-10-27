# 💰 ExpenseWise - Smart Expense Management Application

ExpenseWise is a comprehensive expense management application built with modern web technologies. Track your income, expenses, manage multiple wallets, and gain insights into your financial habits with powerful analytics and budgeting tools.

## 🌟 Features

### Core Features
- **Multi-Wallet Management**: Create and manage multiple wallets (Cash, Bank Accounts, Credit Cards, etc.)
- **Expense & Income Tracking**: Record all financial transactions with detailed categorization
- **Category Management**: Create custom categories with color coding and budget limits
- **Transaction History**: Complete history with advanced filtering and search
- **Wallet Transfers**: Transfer money between wallets seamlessly
- **User Profiles**: Manage profile information, upload avatars, and change passwords
- **Dark Mode**: Full dark mode support across all pages with automatic theme persistence
- **Multi-Currency Support**: Handle transactions in multiple currencies with real-time exchange rates

### Budget Management
- **Category Budgets**: Set monthly or fixed budget limits per category
- **Fixed vs Monthly Budgets**: Choose between recurring monthly budgets or one-time fixed budgets
- **Budget Rollover**: Roll over unused budget to the next period
- **Budget Alerts**: Real-time notifications when approaching or exceeding budget limits
- **Budget Analytics**: Track spending against budgets with visual indicators

### Recurring Transactions
- **Automated Scheduling**: Set up recurring income or expenses (daily, weekly, monthly, yearly)
- **Next Occurrence Tracking**: See when the next transaction is scheduled
- **Flexible Management**: Edit, pause, or delete recurring transactions anytime

### Receipt Management
- **Receipt Attachments**: Attach receipt images (JPG, PNG, GIF, PDF, HEIC) to transactions
- **Image Preview**: View attached receipts directly in the app
- **Receipt Gallery**: Browse all receipts in a dedicated receipts page
- **HEIC Support**: Full support for Apple's HEIC image format

### Tags System
- **Transaction Tagging**: Organize transactions with custom tags
- **Color-Coded Tags**: Visual organization with customizable tag colors
- **Tag Filtering**: Filter transactions by tags for better analysis
- **Tag Management**: Create, edit, and delete tags with ease

### Analytics & Insights
- **Dashboard Overview**: Real-time financial summary with today's activity
- **Period Analysis**: View daily, weekly, and monthly summaries
- **Top Categories**: Identify your highest expense categories
- **Category Breakdown**: Detailed spending analysis by category with percentages
- **Wallet Performance**: Individual wallet balance tracking and history
- **Daily Breakdown**: Day-by-day transaction analysis
- **Spending Heatmap**: Visual calendar heatmap showing spending patterns
- **Interactive Charts**: Bar charts, line charts, pie charts, and doughnut charts
- **Income vs Expense Trends**: Track financial trends over time

### Notifications
- **Budget Alerts**: Get notified when approaching budget limits (warning, critical, danger levels)
- **Unread Count**: Real-time notification counter
- **Notification Center**: Centralized notification management

### Data Management
- **Export Reports**: Export transaction data in CSV or PDF format
- **Custom Date Ranges**: Export data for specific periods
- **Currency Conversion**: View all data in your home currency
- **Exchange Rate History**: Track currency exchange rate fluctuations

## 🏗️ Technology Stack

### Backend
- **Framework**: FastAPI (Python 3.9+)
- **Database**: MySQL 8.0+
- **ORM**: SQLAlchemy
- **Authentication**: JWT (JSON Web Tokens) with OAuth2
- **Password Hashing**: Bcrypt
- **Validation**: Pydantic v2
- **File Handling**: Local file storage with support for multiple image formats
- **API Documentation**: Swagger/OpenAPI (auto-generated at `/docs`)

### Frontend
- **Framework**: Nuxt.js 3 (Vue.js 3 with Composition API)
- **Styling**: Tailwind CSS 3
- **State Management**: Pinia stores
- **HTTP Client**: Axios with auto-configured interceptors
- **Charts**: Chart.js with vue-chartjs
- **Icons**: Heroicons
- **Theme**: Dark mode with theme persistence
- **Responsive Design**: Mobile-first approach

## 📋 Prerequisites

- Python 3.8+
- Node.js 18+
- MySQL 8.0+
- npm or yarn

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone <repository-url>
cd expensewise
```

### 2. Backend Setup

#### Create Virtual Environment
```bash
cd backend
python -m venv venv

# On macOS/Linux
source venv/bin/activate

# On Windows
venv\Scripts\activate
```

#### Install Dependencies
```bash
pip install -r requirements.txt
```

#### Configure Database
1. Create a MySQL database:
```sql
CREATE DATABASE expensewise;
```

2. Copy `.env.example` to `.env` and update:
```bash
cp .env.example .env
```

3. Edit `.env` with your database credentials:
```
DATABASE_URL=mysql+pymysql://username:password@localhost:3306/expensewise
SECRET_KEY=your-secret-key-here-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

#### Run Database Migrations
```bash
# Run migrations in order
python3 migrations/initial_migration.py
python3 migrations/add_fixed_budget_fields.py
# ... (see docs/DATABASE_MIGRATIONS.md for full list)
```

#### Run the Backend
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`  
API Documentation: `http://localhost:8000/docs`

### 3. Frontend Setup

#### Install Dependencies
```bash
cd frontend
npm install
```

#### Configure Environment
Create `.env` file:
```
NUXT_PUBLIC_API_BASE=http://localhost:8000/api
```

#### Run the Frontend
```bash
npm run dev
```

The application will be available at `http://localhost:3000`

## 📁 Project Structure

```
expensewise/
├── README.md                    # This file
├── docs/                        # 📚 Documentation folder
│   ├── INDEX.md                 # Documentation index
│   ├── QUICKSTART.md            # Quick start guide
│   ├── SETUP_GUIDE.md           # Detailed setup
│   ├── DATABASE_*.md            # Database docs (7 files)
│   ├── DARK_MODE_*.md           # Dark mode docs (5 files)
│   ├── BUDGET_*.md              # Budget feature docs
│   ├── RECEIPT_*.md             # Receipt feature docs
│   └── ... (33 total doc files)
│
├── backend/
│   ├── main.py                  # FastAPI application entry point
│   ├── config.py                # Configuration management
│   ├── database.py              # Database connection
│   ├── models.py                # SQLAlchemy models
│   ├── schemas.py               # Pydantic schemas
│   ├── auth.py                  # Authentication logic
│   ├── requirements.txt         # Python dependencies
│   ├── migrations/              # Database migrations
│   ├── uploads/                 # User uploads
│   │   ├── receipts/            # Receipt images
│   │   └── avatars/             # Profile pictures
│   └── routers/
│       ├── __init__.py
│       ├── auth.py              # Authentication endpoints
│       ├── profile.py           # User profile management
│       ├── wallets.py           # Wallet management
│       ├── categories.py        # Category management
│       ├── transactions.py      # Transaction management
│       ├── analytics.py         # Analytics endpoints
│       ├── budgets.py           # Budget tracking
│       ├── recurring_transactions.py  # Recurring transactions
│       ├── receipts.py          # Receipt attachments
│       ├── tags.py              # Tag management
│       ├── currency.py          # Multi-currency support
│       ├── notifications.py     # Notification system
│       └── exports.py           # Data export
│
└── frontend/
    ├── pages/                   # Nuxt pages (13 pages)
    │   ├── index.vue            # Landing page
    │   ├── login.vue            # Login page
    │   ├── register.vue         # Registration page
    │   ├── dashboard.vue        # Main dashboard
    │   ├── profile.vue          # User profile
    │   ├── wallets.vue          # Wallet management
    │   ├── transactions.vue     # Transaction management
    │   ├── categories.vue       # Category management
    │   ├── budgets.vue          # Budget tracking
    │   ├── recurring.vue        # Recurring transactions
    │   ├── receipts.vue         # Receipt gallery
    │   ├── tags.vue             # Tag management
    │   └── analytics.vue        # Analytics & reports
    ├── components/              # Vue components
    │   ├── BarChart.vue         # Bar chart component
    │   ├── LineChart.vue        # Line chart component
    │   ├── PieChart.vue         # Pie chart component
    │   ├── DoughnutChart.vue    # Doughnut chart component
    │   ├── SpendingHeatmap.vue  # Spending heatmap
    │   ├── NotificationCenter.vue  # Notification center
    │   ├── ReceiptUpload.vue    # Receipt upload component
    │   └── TagInput.vue         # Tag input component
    ├── stores/                  # Pinia stores
    │   ├── auth.ts              # Authentication store
    │   ├── theme.ts             # Dark mode theme store
    │   ├── wallets.ts           # Wallets store
    │   ├── categories.ts        # Categories store
    │   ├── transactions.ts      # Transactions store
    │   ├── analytics.ts         # Analytics store
    │   ├── budgets.ts           # Budgets store
    │   ├── recurring.ts         # Recurring transactions store
    │   └── tags.ts              # Tags store
    ├── composables/             # Vue composables
    │   └── useCurrency.ts       # Currency utilities
    ├── utils/                   # Utility functions
    │   └── currency.ts          # Currency helpers
    ├── layouts/                 # Nuxt layouts
    │   └── default.vue          # Default layout
    ├── middleware/              # Route middleware
    │   └── auth.ts              # Auth middleware
    ├── plugins/                 # Nuxt plugins
    │   └── axios.client.ts      # Axios configuration
    ├── assets/                  # Static assets
    │   └── css/
    │       └── main.css         # Global styles
    ├── nuxt.config.ts           # Nuxt configuration
    ├── tailwind.config.js       # Tailwind configuration
    └── package.json             # Node dependencies
```

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user info

### Profile
- `GET /api/profile/me` - Get user profile
- `PUT /api/profile/me` - Update user profile
- `POST /api/profile/me/avatar` - Upload profile picture
- `DELETE /api/profile/me/avatar` - Remove profile picture
- `POST /api/profile/me/change-password` - Change password

### Wallets
- `GET /api/wallets` - Get all wallets
- `POST /api/wallets` - Create wallet
- `GET /api/wallets/{id}` - Get wallet by ID
- `PUT /api/wallets/{id}` - Update wallet
- `DELETE /api/wallets/{id}` - Delete wallet
- `POST /api/wallets/{id}/add-money` - Add money to wallet

### Categories
- `GET /api/categories` - Get all categories
- `POST /api/categories` - Create category
- `GET /api/categories/{id}` - Get category by ID
- `PUT /api/categories/{id}` - Update category
- `DELETE /api/categories/{id}` - Delete category

### Transactions
- `GET /api/transactions` - Get all transactions (with filters)
- `POST /api/transactions` - Create transaction
- `GET /api/transactions/{id}` - Get transaction by ID
- `PUT /api/transactions/{id}` - Update transaction
- `DELETE /api/transactions/{id}` - Delete transaction

### Budgets
- `GET /api/budgets/status` - Get budget status for all categories
- `GET /api/budgets/alerts` - Get budget alert notifications

### Recurring Transactions
- `GET /api/recurring` - Get all recurring transactions
- `POST /api/recurring` - Create recurring transaction
- `GET /api/recurring/{id}` - Get recurring transaction by ID
- `PUT /api/recurring/{id}` - Update recurring transaction
- `DELETE /api/recurring/{id}` - Delete recurring transaction
- `POST /api/recurring/{id}/execute` - Manually execute recurring transaction

### Receipts
- `GET /api/receipts` - Get all receipts
- `POST /api/receipts/upload` - Upload receipt
- `GET /api/receipts/{id}` - Get receipt by ID
- `DELETE /api/receipts/{id}` - Delete receipt
- `PUT /api/receipts/{id}/attach` - Attach receipt to transaction

### Tags
- `GET /api/tags` - Get all tags
- `POST /api/tags` - Create tag
- `GET /api/tags/{id}` - Get tag by ID
- `PUT /api/tags/{id}` - Update tag
- `DELETE /api/tags/{id}` - Delete tag

### Currency
- `GET /api/currency/rates` - Get current exchange rates
- `GET /api/currency/convert` - Convert amount between currencies
- `GET /api/currency/summary` - Get wallet summary in home currency
- `GET /api/currency/history` - Get exchange rate history

### Notifications
- `GET /api/notifications` - Get all notifications
- `GET /api/notifications/unread-count` - Get unread notification count
- `PUT /api/notifications/{id}/read` - Mark notification as read
- `PUT /api/notifications/mark-all-read` - Mark all as read

### Analytics
- `GET /api/analytics/summary/today` - Today's summary
- `GET /api/analytics/summary/week` - This week's summary
- `GET /api/analytics/summary/month` - This month's summary
- `GET /api/analytics/summary/custom` - Custom period summary
- `GET /api/analytics/wallets/summary` - Wallets summary
- `GET /api/analytics/categories/top-expenses` - Top expense categories
- `GET /api/analytics/daily-breakdown` - Daily breakdown analysis
- `GET /api/analytics/spending-heatmap` - Spending heatmap data
- `GET /api/analytics/income-vs-expense` - Income vs expense trends

### Exports
- `POST /api/exports/csv` - Export transactions to CSV
- `POST /api/exports/pdf` - Export transactions to PDF

## 💡 Usage Guide

### 1. Register & Login
- Create an account using the registration page
- Login with your credentials
- JWT token is automatically managed

### 2. Set Up Your Profile
- Click your username in the top-right corner to access your profile
- Upload a profile picture (supports HEIC format)
- Set your home currency for multi-currency support
- Update your personal information

### 3. Create Wallets
- Navigate to Wallets page
- Click "Add Wallet"
- Enter wallet name (e.g., "Cash on Hand", "Bank of America")
- Set currency and initial balance
- Optionally add icon and description

### 4. Create Categories
- Go to Categories page
- Click "Add Category"
- Enter category name (e.g., "Food", "Transportation")
- Choose a color for visual organization
- Set budget type:
  - **Monthly**: Recurring monthly budget
  - **Fixed**: One-time budget until depleted
- Enable rollover if you want unused budget to carry forward

### 5. Add Transactions
Three types of transactions:
- **Income**: Money coming into a wallet
- **Expense**: Money going out of a wallet
- **Transfer**: Moving money between wallets

To add a transaction:
- Go to Transactions page
- Click "Add Transaction"
- Select type, wallet, category, and tags
- Enter amount and description
- Attach a receipt image (optional)
- Click Create

### 6. Set Up Recurring Transactions
- Go to Recurring page
- Click "Add Recurring Transaction"
- Configure transaction details
- Set frequency (daily, weekly, monthly, yearly)
- Set start date and end date (optional)
- System will automatically create transactions on schedule

### 7. Track Your Budget
- Go to Budgets page
- View all categories with budget limits
- See spending progress with visual indicators
- Get alerts when approaching limits
- Monitor fixed vs monthly budgets separately

### 8. Organize with Tags
- Go to Tags page
- Create custom tags with colors
- Apply tags to transactions for better organization
- Filter transactions by tags

### 9. View Analytics
- Navigate to Analytics page
- Toggle between time periods (Today, Week, Month)
- View interactive charts and graphs
- Check spending heatmap for patterns
- Monitor top expense categories
- Track income vs expense trends

### 10. Manage Receipts
- Go to Receipts page
- View all uploaded receipt images
- Click on receipts to view full size
- Filter receipts by date or transaction

### 11. Export Data
- Use the export feature to download your data
- Choose CSV for spreadsheet analysis
- Choose PDF for reports
- Select custom date ranges

## 🔧 Configuration

### Backend Configuration
Edit `backend/.env`:
```env
DATABASE_URL=mysql+pymysql://user:password@localhost:3306/expensewise
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

### Frontend Configuration
Edit `frontend/.env`:
```env
NUXT_PUBLIC_API_BASE=http://localhost:8000/api
```

## 🧪 Testing

### Backend Tests
```bash
cd backend
source venv/bin/activate
pytest
```

### Frontend Tests
```bash
cd frontend
npm run test
```

## 📦 Production Deployment

### Backend
1. Set production environment variables
2. Use production-grade WSGI server:
```bash
gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app --bind 0.0.0.0:8000
```

### Frontend
1. Build the application:
```bash
npm run build
```

2. Start production server:
```bash
npm run preview
```

Or deploy to platforms like Vercel, Netlify, or AWS.

### Docker Deployment
```bash
docker-compose up -d
```

## 📚 Documentation

For detailed documentation, see the `docs/` folder:
- [Documentation Index](docs/INDEX.md) - Complete documentation overview
- [Quick Start Guide](docs/QUICKSTART.md) - Get started quickly
- [Setup Guide](docs/SETUP_GUIDE.md) - Detailed setup instructions
- [Database Documentation](docs/DATABASE_SCHEMA.md) - Database schema and migrations
- [Feature Documentation](docs/) - Individual feature guides

## 🐛 Troubleshooting

### Database Connection Issues
- Ensure MySQL is running: `mysql -u root -p`
- Check database credentials in `.env`
- Verify database exists: `SHOW DATABASES;`

### Backend Issues
- **Port Already in Use**: Change port with `uvicorn main:app --port 8001`
- **Module Not Found**: Ensure virtual environment is activated
- **Migration Errors**: Check database permissions and run migrations in order

### Frontend Issues
- **API Connection**: Verify `NUXT_PUBLIC_API_BASE` in `.env`
- **Port Already in Use**: Change port in `nuxt.config.ts`
- **Build Errors**: Clear `.nuxt` folder and rebuild

### CORS Issues
- Ensure backend CORS settings include frontend URL
- Check `main.py` CORS configuration

### File Upload Issues
- Check `uploads/` directory permissions
- Verify file size limits (default: 5MB for images)
- Ensure HEIC support is enabled for Apple images

## 🎯 Future Enhancements

1. **Mobile App**: Native iOS/Android apps with React Native
2. **Bank Integration**: Direct bank account connection via Plaid
3. **AI Insights**: Machine learning for spending predictions
4. **Bill Reminders**: Smart notifications for recurring bills
5. **Goal Tracking**: Set and track financial savings goals
6. **Investment Tracking**: Portfolio management features
7. **Debt Management**: Loan and debt payoff tracking
8. **Receipt OCR**: Automatic receipt text extraction
9. **Multi-user**: Family/team expense sharing with permissions
10. **Data Backup**: Cloud backup and restore functionality
11. **Two-Factor Authentication**: Enhanced security with 2FA
12. **Biometric Login**: Fingerprint/Face ID support

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 📧 Support

For support, please:
- Check the [documentation](docs/INDEX.md)
- Open an issue in the repository
- Contact the development team

## 🙏 Acknowledgments

- FastAPI for the excellent Python web framework
- Nuxt.js team for the amazing Vue.js framework
- Tailwind CSS for the utility-first CSS framework
- Chart.js for beautiful charts and visualizations

---

Built with ❤️ using Vue.js, Nuxt.js, FastAPI, and MySQL

**Version**: 2.0.0  
**Last Updated**: October 2025
