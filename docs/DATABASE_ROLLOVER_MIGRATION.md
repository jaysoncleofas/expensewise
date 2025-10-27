# Budget Rollover Feature - Database Migration

## Overview
This migration adds budget rollover functionality to the ExpenseWise application.

## New Columns in `categories` Table

### SQL Migration Commands

Run these SQL commands in your MySQL database:

```sql
-- Add budget_rollover column (0 = disabled, 1 = enabled)
ALTER TABLE categories 
ADD COLUMN budget_rollover INT DEFAULT 0 AFTER budget_limit;

-- Add rollover_balance column (stores unused budget from previous month)
ALTER TABLE categories 
ADD COLUMN rollover_balance DECIMAL(10, 2) DEFAULT 0.00 AFTER budget_rollover;
```

### Column Descriptions

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `budget_rollover` | INT | 0 | Whether rollover is enabled for this category (0 = disabled, 1 = enabled) |
| `rollover_balance` | DECIMAL(10,2) | 0.00 | Amount of unused budget carried over from previous month |

## How It Works

### 1. **Enable Rollover**
- Users can enable rollover per category in the Categories page
- When enabled, unused budget accumulates month-over-month

### 2. **Effective Budget Calculation**
```
Effective Budget = Budget Limit + Rollover Balance
```

### 3. **Month-End Processing**
- Call `POST /api/budgets/process-rollover` at the end of each month
- Calculates: `Remaining = (Budget + Current Rollover) - Spent`
- Updates `rollover_balance` with the remaining amount

### 4. **Next Month**
- Budget cards show: "Monthly Budget: $X + $Y carried over"
- Progress bars use the effective budget for calculations
- Alerts consider the combined amount

## API Endpoints

### New Endpoint
- `POST /api/budgets/process-rollover` - Process rollover for all enabled categories

### Updated Endpoints
- `GET /api/budgets/status` - Now includes rollover in effective budget calculation
- `PUT /api/categories/{id}` - Now accepts `budget_rollover` and `rollover_balance`

## Frontend Changes

### Categories Page
- ✅ Checkbox to enable/disable rollover per category
- ✅ Visual indicator (🔄 badge) for categories with rollover enabled
- ✅ Displays carried over amount on category cards

### Budgets Page  
- ✅ Budget limits reflect effective budget (base + rollover)
- ✅ Progress bars show usage against effective budget
- ✅ Alerts calculated using effective budget

## Testing

1. **Create a category with budget**:
   ```
   Category: Food
   Budget: $500
   Rollover: Enabled
   ```

2. **Spend less than budget**:
   ```
   Spent: $400
   Remaining: $100
   ```

3. **Process rollover** (end of month):
   ```
   POST /api/budgets/process-rollover
   ```

4. **Next month**:
   ```
   Effective Budget: $500 + $100 = $600
   Category card shows: "$500 + $100 carried over"
   ```

## Rollback (if needed)

```sql
-- Remove columns
ALTER TABLE categories DROP COLUMN rollover_balance;
ALTER TABLE categories DROP COLUMN budget_rollover;
```

## Notes

- Rollover is **opt-in per category** - disabled by default
- Negative rollover is prevented (minimum 0)
- Processing rollover is a manual operation (can be automated with cron/scheduler)
- Rollover balance accumulates indefinitely while enabled

