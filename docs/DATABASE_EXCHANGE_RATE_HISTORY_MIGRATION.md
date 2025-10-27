# Database Migration: Exchange Rate History Tracking

## Overview
Add historical exchange rate tracking to enable trend analysis and accurate historical conversions.

## Migration SQL

### Step 1: Connect to MySQL
```bash
mysql -u root -p
```

### Step 2: Select Database
```sql
USE expensewise;
```

### Step 3: Create Exchange Rate History Table
```sql
CREATE TABLE exchange_rate_history (
    id INT AUTO_INCREMENT PRIMARY KEY,
    from_currency VARCHAR(10) NOT NULL,
    to_currency VARCHAR(10) NOT NULL,
    rate FLOAT NOT NULL,
    source VARCHAR(50) DEFAULT 'manual',
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_currencies (from_currency, to_currency),
    INDEX idx_recorded_at (recorded_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Step 4: Verify the Table
```sql
DESCRIBE exchange_rate_history;
```

Expected output:
```
+---------------+-------------+------+-----+-------------------+----------------+
| Field         | Type        | Null | Key | Default           | Extra          |
+---------------+-------------+------+-----+-------------------+----------------+
| id            | int         | NO   | PRI | NULL              | auto_increment |
| from_currency | varchar(10) | NO   | MUL | NULL              |                |
| to_currency   | varchar(10) | NO   |     | NULL              |                |
| rate          | float       | NO   |     | NULL              |                |
| source        | varchar(50) | YES  |     | manual            |                |
| recorded_at   | timestamp   | NO   | MUL | CURRENT_TIMESTAMP |                |
+---------------+-------------+------+-----+-------------------+----------------+
```

### Step 5: Migrate Existing Rates to History (Optional)
```sql
INSERT INTO exchange_rate_history (from_currency, to_currency, rate, source, recorded_at)
SELECT from_currency, to_currency, rate, 'migration', updated_at
FROM exchange_rates;
```

## Quick Migration (One Command)
```bash
mysql -u root -p expensewise -e "
CREATE TABLE exchange_rate_history (
    id INT AUTO_INCREMENT PRIMARY KEY,
    from_currency VARCHAR(10) NOT NULL,
    to_currency VARCHAR(10) NOT NULL,
    rate FLOAT NOT NULL,
    source VARCHAR(50) DEFAULT 'manual',
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_currencies (from_currency, to_currency),
    INDEX idx_recorded_at (recorded_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
"
```

## What This Enables

After this migration, you can:
1. Track historical exchange rates over time
2. View rate trends and fluctuations
3. Perform accurate historical conversions
4. Identify the source of each rate (manual, API, migration)
5. Generate rate change analytics

## Features

### Automatic History Recording
Every time an exchange rate is updated, a history record is automatically created.

### Historical Queries
```sql
-- Get rate history for a currency pair
SELECT * FROM exchange_rate_history 
WHERE from_currency = 'USD' AND to_currency = 'EUR'
ORDER BY recorded_at DESC;

-- Get rates for a specific date
SELECT * FROM exchange_rate_history 
WHERE from_currency = 'USD' AND to_currency = 'EUR'
  AND DATE(recorded_at) = '2025-10-01';

-- Calculate average rate over time
SELECT 
    from_currency,
    to_currency,
    AVG(rate) as avg_rate,
    MIN(rate) as min_rate,
    MAX(rate) as max_rate
FROM exchange_rate_history
WHERE recorded_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY from_currency, to_currency;
```

## Rollback (If Needed)

To remove the history table:
```sql
DROP TABLE IF EXISTS exchange_rate_history;
```

## Notes

- The `source` field tracks where the rate came from:
  - `'manual'` - Manually entered by user
  - `'api'` - Fetched from external API
  - `'migration'` - From existing exchange_rates table
- History records are never updated, only inserted
- Use `recorded_at` for time-based queries
- Consider archiving old records after 2+ years for performance

