# Database Migration: Make Receipts.transaction_id Nullable

## Issue
The `transaction_id` column in the `receipts` table was originally set as NOT NULL, but the new Receipt Attachment feature requires uploading receipts before a transaction is created, then linking them afterward.

## Error Message
```
sqlalchemy.exc.IntegrityError: (pymysql.err.IntegrityError) (1048, "Column 'transaction_id' cannot be null")
```

## Solution
Make the `transaction_id` column nullable in the `receipts` table.

## Migration SQL

### Step 1: Connect to MySQL
```bash
mysql -u root -p
```

### Step 2: Select Database
```sql
USE expensewise;
```

### Step 3: Alter Table
```sql
ALTER TABLE receipts 
MODIFY COLUMN transaction_id INT NULL;
```

### Step 4: Verify the Change
```sql
DESCRIBE receipts;
```

Expected output should show `transaction_id` with `Null: YES`:
```
+-------------------+--------------+------+-----+-------------------+----------------+
| Field             | Type         | Null | Key | Default           | Extra          |
+-------------------+--------------+------+-----+-------------------+----------------+
| id                | int          | NO   | PRI | NULL              | auto_increment |
| transaction_id    | int          | YES  | MUL | NULL              |                |
| user_id           | int          | NO   | MUL | NULL              |                |
| filename          | varchar(255) | NO   |     | NULL              |                |
| original_filename | varchar(255) | NO   |     | NULL              |                |
| file_path         | varchar(500) | NO   |     | NULL              |                |
| file_type         | varchar(100) | NO   |     | NULL              |                |
| file_size         | int          | NO   |     | NULL              |                |
| ocr_text          | text         | YES  |     | NULL              |                |
| uploaded_at       | timestamp    | NO   |     | CURRENT_TIMESTAMP |                |
+-------------------+--------------+------+-----+-------------------+----------------+
```

## Quick Migration (One Command)
```bash
mysql -u root -p expensewise -e "ALTER TABLE receipts MODIFY COLUMN transaction_id INT NULL;"
```

## What This Enables

After this migration, you can:
1. Upload receipts during transaction creation (transaction_id = NULL initially)
2. OCR extracts data from the receipt
3. Form auto-fills with extracted data
4. When transaction is saved, receipt is linked using the new `link-transaction` endpoint

## Rollback (If Needed)

To revert this change (not recommended):
```sql
-- First, update any NULL values to a dummy transaction
UPDATE receipts SET transaction_id = 0 WHERE transaction_id IS NULL;

-- Then make the column NOT NULL again
ALTER TABLE receipts MODIFY COLUMN transaction_id INT NOT NULL;
```

**Note**: This will fail if there are any receipts with NULL transaction_id. Delete orphaned receipts first:
```sql
DELETE FROM receipts WHERE transaction_id IS NULL;
```

