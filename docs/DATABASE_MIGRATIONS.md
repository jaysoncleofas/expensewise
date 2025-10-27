# Database Migrations for Priority 1 Features

## Applied Changes

### 1. Create `recurring_transactions` Table

```sql
CREATE TABLE IF NOT EXISTS recurring_transactions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    wallet_id INT NOT NULL,
    category_id INT NULL,
    transaction_type ENUM('income', 'expense', 'transfer') NOT NULL,
    amount FLOAT NOT NULL,
    description TEXT,
    notes TEXT,
    transfer_wallet_id INT NULL,
    frequency ENUM('daily', 'weekly', 'monthly', 'yearly') NOT NULL,
    start_date DATETIME NOT NULL,
    end_date DATETIME NULL,
    next_occurrence DATETIME NOT NULL,
    is_active TINYINT DEFAULT 1,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (wallet_id) REFERENCES wallets(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL,
    FOREIGN KEY (transfer_wallet_id) REFERENCES wallets(id) ON DELETE SET NULL,
    INDEX idx_user_id (user_id),
    INDEX idx_next_occurrence (next_occurrence)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 2. Add `recurring_transaction_id` Column to `transactions` Table

```sql
ALTER TABLE transactions 
ADD COLUMN recurring_transaction_id INT NULL AFTER transfer_wallet_id,
ADD FOREIGN KEY (recurring_transaction_id) REFERENCES recurring_transactions(id) ON DELETE SET NULL;
```

## Status

✅ All migrations applied successfully
✅ Database schema updated
✅ Foreign keys established
✅ Indexes created

## Verify Changes

```bash
# Check transactions table
mysql -u root -p expensewise -e "DESCRIBE transactions;"

# Check recurring_transactions table
mysql -u root -p expensewise -e "DESCRIBE recurring_transactions;"

# Verify foreign keys
mysql -u root -p expensewise -e "
SELECT 
    TABLE_NAME,
    COLUMN_NAME,
    CONSTRAINT_NAME,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'expensewise'
AND TABLE_NAME IN ('transactions', 'recurring_transactions');
"
```

## Rollback (if needed)

```sql
-- Remove recurring_transaction_id column
ALTER TABLE transactions DROP FOREIGN KEY transactions_ibfk_4;
ALTER TABLE transactions DROP COLUMN recurring_transaction_id;

-- Drop recurring_transactions table
DROP TABLE IF EXISTS recurring_transactions;
```

