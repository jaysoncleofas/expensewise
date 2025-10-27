# ExpenseWise Database Schema

## Overview

ExpenseWise uses MySQL as its database. The schema is designed to efficiently track users, wallets, categories, and transactions with proper relationships and constraints.

## Entity Relationship Diagram

```
┌─────────────┐
│    User     │
└──────┬──────┘
       │
       │ 1:N
       ├───────────────┐
       │               │
       ▼               ▼
┌─────────────┐  ┌─────────────┐
│   Wallet    │  │  Category   │
└──────┬──────┘  └──────┬──────┘
       │                │
       │ 1:N            │ 1:N
       │                │
       └────────┬───────┘
                ▼
         ┌─────────────┐
         │ Transaction │
         └─────────────┘
```

## Tables

### 1. users

Stores user account information.

| Column          | Type         | Constraints                    | Description                |
|----------------|--------------|--------------------------------|----------------------------|
| id             | INTEGER      | PRIMARY KEY, AUTO_INCREMENT    | Unique user identifier     |
| email          | VARCHAR(255) | UNIQUE, NOT NULL, INDEX        | User's email address       |
| username       | VARCHAR(100) | UNIQUE, NOT NULL, INDEX        | Username for login         |
| hashed_password| VARCHAR(255) | NOT NULL                       | Bcrypt hashed password     |
| full_name      | VARCHAR(255) | NULL                           | User's full name           |
| created_at     | DATETIME     | DEFAULT CURRENT_TIMESTAMP      | Account creation time      |
| updated_at     | DATETIME     | DEFAULT CURRENT_TIMESTAMP      | Last update time           |

**Indexes:**
- PRIMARY: `id`
- UNIQUE: `email`, `username`

### 2. wallets

Stores wallet/account information for users.

| Column       | Type         | Constraints                       | Description                    |
|-------------|--------------|-----------------------------------|--------------------------------|
| id          | INTEGER      | PRIMARY KEY, AUTO_INCREMENT       | Unique wallet identifier       |
| user_id     | INTEGER      | FOREIGN KEY (users.id), NOT NULL  | Owner of the wallet           |
| name        | VARCHAR(255) | NOT NULL                          | Wallet name (e.g., "Cash")    |
| description | TEXT         | NULL                              | Optional description          |
| balance     | FLOAT        | DEFAULT 0.0                       | Current balance               |
| currency    | VARCHAR(10)  | DEFAULT "USD"                     | Currency code                 |
| icon        | VARCHAR(50)  | NULL                              | Icon identifier for UI        |
| color       | VARCHAR(20)  | NULL                              | Color code for UI             |
| created_at  | DATETIME     | DEFAULT CURRENT_TIMESTAMP         | Creation time                 |
| updated_at  | DATETIME     | DEFAULT CURRENT_TIMESTAMP         | Last update time              |

**Relationships:**
- Many-to-One with `users`

**Indexes:**
- PRIMARY: `id`
- INDEX: `user_id`

### 3. categories

Stores expense/income categories.

| Column       | Type         | Constraints                       | Description                    |
|-------------|--------------|-----------------------------------|--------------------------------|
| id          | INTEGER      | PRIMARY KEY, AUTO_INCREMENT       | Unique category identifier     |
| user_id     | INTEGER      | FOREIGN KEY (users.id), NOT NULL  | Category owner                |
| name        | VARCHAR(100) | NOT NULL                          | Category name                 |
| description | TEXT         | NULL                              | Optional description          |
| icon        | VARCHAR(50)  | NULL                              | Icon identifier for UI        |
| color       | VARCHAR(20)  | NULL                              | Color code for UI             |
| budget_limit| FLOAT        | NULL                              | Monthly budget limit          |
| created_at  | DATETIME     | DEFAULT CURRENT_TIMESTAMP         | Creation time                 |
| updated_at  | DATETIME     | DEFAULT CURRENT_TIMESTAMP         | Last update time              |

**Relationships:**
- Many-to-One with `users`

**Indexes:**
- PRIMARY: `id`
- INDEX: `user_id`

### 4. transactions

Stores all financial transactions.

| Column              | Type         | Constraints                           | Description                    |
|--------------------|--------------|---------------------------------------|--------------------------------|
| id                 | INTEGER      | PRIMARY KEY, AUTO_INCREMENT           | Unique transaction identifier  |
| wallet_id          | INTEGER      | FOREIGN KEY (wallets.id), NOT NULL    | Source wallet                 |
| category_id        | INTEGER      | FOREIGN KEY (categories.id), NULL     | Transaction category          |
| transaction_type   | ENUM         | NOT NULL                              | Type: income/expense/transfer |
| amount             | FLOAT        | NOT NULL                              | Transaction amount            |
| description        | TEXT         | NULL                                  | Transaction description       |
| notes              | TEXT         | NULL                                  | Additional notes              |
| transaction_date   | DATETIME     | DEFAULT CURRENT_TIMESTAMP             | When transaction occurred     |
| transfer_wallet_id | INTEGER      | FOREIGN KEY (wallets.id), NULL        | Destination wallet (transfers)|
| created_at         | DATETIME     | DEFAULT CURRENT_TIMESTAMP             | Record creation time          |
| updated_at         | DATETIME     | DEFAULT CURRENT_TIMESTAMP             | Last update time              |

**Relationships:**
- Many-to-One with `wallets` (wallet_id)
- Many-to-One with `categories` (category_id)
- Many-to-One with `wallets` (transfer_wallet_id)

**Indexes:**
- PRIMARY: `id`
- INDEX: `wallet_id`
- INDEX: `category_id`
- INDEX: `transaction_date`
- INDEX: `transaction_type`

**Enums:**
- transaction_type: `income`, `expense`, `transfer`

## SQL Creation Script

```sql
-- Create database
CREATE DATABASE IF NOT EXISTS expensewise 
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;

USE expensewise;

-- Users table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    hashed_password VARCHAR(255) NOT NULL,
    full_name VARCHAR(255),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_username (username)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Wallets table
CREATE TABLE wallets (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    balance FLOAT DEFAULT 0.0,
    currency VARCHAR(10) DEFAULT 'USD',
    icon VARCHAR(50),
    color VARCHAR(20),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Categories table
CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    icon VARCHAR(50),
    color VARCHAR(20),
    budget_limit FLOAT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Transactions table
CREATE TABLE transactions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    wallet_id INT NOT NULL,
    category_id INT,
    transaction_type ENUM('income', 'expense', 'transfer') NOT NULL,
    amount FLOAT NOT NULL,
    description TEXT,
    notes TEXT,
    transaction_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    transfer_wallet_id INT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (wallet_id) REFERENCES wallets(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL,
    FOREIGN KEY (transfer_wallet_id) REFERENCES wallets(id) ON DELETE SET NULL,
    INDEX idx_wallet_id (wallet_id),
    INDEX idx_category_id (category_id),
    INDEX idx_transaction_date (transaction_date),
    INDEX idx_transaction_type (transaction_type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Relationships Explained

### User → Wallets (One-to-Many)
- One user can have multiple wallets
- When a user is deleted, all their wallets are deleted (CASCADE)

### User → Categories (One-to-Many)
- One user can have multiple categories
- When a user is deleted, all their categories are deleted (CASCADE)

### Wallet → Transactions (One-to-Many)
- One wallet can have multiple transactions
- When a wallet is deleted, all its transactions are deleted (CASCADE)

### Category → Transactions (One-to-Many)
- One category can have multiple transactions
- When a category is deleted, transactions retain but category_id becomes NULL (SET NULL)

### Transaction → Transfer Wallet (Many-to-One, Optional)
- For transfer transactions, points to destination wallet
- If destination wallet is deleted, transfer_wallet_id becomes NULL (SET NULL)

## Business Rules

1. **User Accounts**
   - Email and username must be unique
   - Password is stored as bcrypt hash
   - Cannot be deleted if they have wallets with transactions

2. **Wallets**
   - Must belong to a user
   - Balance is automatically updated when transactions are created/modified/deleted
   - Cannot have negative balance (enforced at application level)

3. **Categories**
   - Must belong to a user
   - Budget limit is optional
   - Can be reused across multiple transactions

4. **Transactions**
   - Must have a wallet (source)
   - Category is optional
   - Three types:
     - **Income**: Increases wallet balance
     - **Expense**: Decreases wallet balance
     - **Transfer**: Moves money between wallets
   - Transfer transactions must have transfer_wallet_id
   - Amount must be positive

## Sample Data

```sql
-- Sample user
INSERT INTO users (email, username, hashed_password, full_name) 
VALUES ('john@example.com', 'johndoe', '$2b$12$...', 'John Doe');

-- Sample wallets
INSERT INTO wallets (user_id, name, balance, currency) 
VALUES 
    (1, 'Cash on Hand', 500.00, 'USD'),
    (1, 'Bank of America', 5000.00, 'USD'),
    (1, 'Chase Credit Card', 0.00, 'USD');

-- Sample categories
INSERT INTO categories (user_id, name, budget_limit) 
VALUES 
    (1, 'Food & Dining', 500.00),
    (1, 'Transportation', 200.00),
    (1, 'Entertainment', 300.00),
    (1, 'Salary', NULL);

-- Sample transactions
INSERT INTO transactions (wallet_id, category_id, transaction_type, amount, description) 
VALUES 
    (2, 4, 'income', 5000.00, 'Monthly Salary'),
    (1, 1, 'expense', 45.50, 'Lunch at Restaurant'),
    (1, 2, 'expense', 30.00, 'Uber to Office');
```

## Indexes and Performance

### Recommended Indexes

Already included:
- Primary keys on all tables
- Foreign key indexes for relationships
- Index on transaction_date for date-based queries
- Index on transaction_type for filtering

### Query Optimization Tips

1. **For date-range queries:**
```sql
SELECT * FROM transactions 
WHERE transaction_date BETWEEN '2024-01-01' AND '2024-01-31'
AND wallet_id IN (SELECT id FROM wallets WHERE user_id = 1);
```

2. **For category summaries:**
```sql
SELECT c.name, SUM(t.amount) as total
FROM transactions t
JOIN categories c ON t.category_id = c.id
WHERE t.transaction_type = 'expense'
GROUP BY c.id
ORDER BY total DESC;
```

## Maintenance

### Backup
```bash
mysqldump -u username -p expensewise > backup.sql
```

### Restore
```bash
mysql -u username -p expensewise < backup.sql
```

### Cleanup Old Data
```sql
-- Delete transactions older than 2 years
DELETE FROM transactions 
WHERE transaction_date < DATE_SUB(NOW(), INTERVAL 2 YEAR);
```

## Future Enhancements

Potential schema additions:
- `budgets` table for detailed budget tracking
- `recurring_transactions` table for scheduled transactions
- `tags` table for flexible categorization
- `attachments` table for receipt storage
- `user_preferences` table for settings
- `shared_wallets` table for family/team features
- `notifications` table for alerts


