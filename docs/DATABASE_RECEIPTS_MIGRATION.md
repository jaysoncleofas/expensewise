# Receipt Management Features - Database Migration

This migration adds OCR (Optical Character Recognition) support to receipts.

## Migration SQL

Execute the following SQL commands to update your database:

```sql
-- Add OCR text column to receipts table
ALTER TABLE receipts 
ADD COLUMN ocr_text TEXT NULL 
COMMENT 'Extracted text from OCR for searchability';

-- Create full-text index for faster searching (optional but recommended)
CREATE FULLTEXT INDEX idx_receipts_ocr_text ON receipts(ocr_text);
```

## Rollback SQL

If you need to rollback this migration:

```sql
-- Remove full-text index
DROP INDEX idx_receipts_ocr_text ON receipts;

-- Remove OCR text column
ALTER TABLE receipts DROP COLUMN ocr_text;
```

## Verification

After running the migration, verify the changes:

```sql
-- Check table structure
DESC receipts;

-- Should show the new ocr_text column:
-- +-------------------+---------------+------+-----+-------------------+----------------+
-- | Field             | Type          | Null | Key | Default           | Extra          |
-- +-------------------+---------------+------+-----+-------------------+----------------+
-- | id                | int           | NO   | PRI | NULL              | auto_increment |
-- | transaction_id    | int           | NO   | MUL | NULL              |                |
-- | user_id           | int           | NO   | MUL | NULL              |                |
-- | filename          | varchar(255)  | NO   |     | NULL              |                |
-- | original_filename | varchar(255)  | NO   |     | NULL              |                |
-- | file_path         | varchar(500)  | NO   |     | NULL              |                |
-- | file_type         | varchar(50)   | NO   |     | NULL              |                |
-- | file_size         | int           | NO   |     | NULL              |                |
-- | ocr_text          | text          | YES  | MUL | NULL              |                |
-- | uploaded_at       | datetime      | YES  |     | CURRENT_TIMESTAMP |                |
-- +-------------------+---------------+------+-----+-------------------+----------------+
```

## Notes

- The `ocr_text` column is nullable as not all receipts will have OCR text (e.g., PDFs, or if OCR is disabled)
- Existing receipts will have `NULL` for `ocr_text`
- New receipt uploads will automatically extract text if OCR is enabled
- The full-text index improves search performance for large datasets

