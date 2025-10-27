# Fixed Budget Feature Guide

## Overview
ExpenseWise now supports **two types of budgets**:
1. **Monthly Budgets**: Reset every month (existing feature)
2. **Fixed Budgets**: One-time budgets that track spending until exhausted (NEW!)

## Fixed Budget vs Monthly Budget

### Monthly Budget
- ✅ Resets at the start of each month
- ✅ Good for recurring expenses (food, rent, utilities)
- ✅ Can enable rollover to carry unused budget forward
- ✅ Shows spending for current month only

### Fixed Budget (NEW!)
- 🆕 **One-time budget** - doesn't reset monthly
- 🆕 Tracks total spending from start date until budget is used up
- 🆕 Perfect for projects, events, or specific goals
- 🆕 Shows cumulative spending over time

## Use Cases for Fixed Budgets

### Example 1: Vacation Budget
```
Scenario: You're planning a vacation and want to budget 50,000 total

Setup:
- Category: "Summer Vacation 2025"
- Budget Type: Fixed
- Budget Amount: 50,000
- Start Date: Today

Tracking:
Day 1: Buy flight tickets - 15,000 spent
  → Budget: 50,000 | Spent: 15,000 | Remaining: 35,000

Day 10: Book hotel - 20,000 spent
  → Budget: 50,000 | Spent: 35,000 | Remaining: 15,000

Day 30: Travel expenses - 15,000 spent
  → Budget: 50,000 | Spent: 50,000 | Remaining: 0 (Complete!)
```

### Example 2: Home Renovation
```
Scenario: You have 100,000 to renovate your home

Setup:
- Category: "Home Renovation"
- Budget Type: Fixed
- Budget Amount: 100,000
- Start Date: Jan 1, 2025

Tracking:
Month 1: Materials - 30,000
Month 2: Labor - 40,000
Month 3: Fixtures - 25,000
Month 4: Final touches - 5,000

Total: 100,000 spent over 4 months
```

### Example 3: Holiday Shopping
```
Scenario: Christmas shopping budget

Setup:
- Category: "Christmas Gifts 2025"
- Budget Type: Fixed
- Budget Amount: 20,000
- Start Date: Nov 1, 2025

Tracks all Christmas spending until budget is reached
```

## How to Set Up a Fixed Budget

### Step 1: Go to Categories Page
Navigate to `/categories` in the app

### Step 2: Create or Edit a Category
- Click "Add Category" or "Edit" on existing category
- Fill in category name (e.g., "Vacation Fund")
- Enter a budget limit (e.g., 50,000)

### Step 3: Select Budget Type
You'll see two options:
- **Monthly**: Resets every month
- **Fixed**: One-time budget

Click on **"Fixed"**

### Step 4: Set Start Date (Optional)
- Enter the date when you want to start tracking
- Leave blank to start from today
- All expenses in this category from this date forward will count toward the budget

### Step 5: Save
Click "Create" or "Update"

## Viewing Fixed Budgets

### Categories Page
Fixed budgets show a **purple badge** labeled "Fixed":
```
┌──────────────────────────────────┐
│ Vacation Fund              Fixed │
│ Fixed Budget                     │
│ 50,000                           │
│ Started: Oct 26, 2025            │
└──────────────────────────────────┘
```

### Budgets Page
Fixed budgets display differently:
```
┌─────────────────────────────────────┐
│ Vacation Fund           Fixed  SAFE │
│ Since Oct 26, 2025 (30 days)        │
│                                      │
│ 15,000 spent    35,000 remaining    │
│ ████████░░░░░░░░░░░░░░ 30%          │
│                                      │
│ Budget Limit:    50,000              │
│ Total Spent:     15,000              │
│ Remaining:       35,000              │
└─────────────────────────────────────┘
```

## Key Features

### 1. Cumulative Tracking
- Tracks **all spending** from start date
- Never resets automatically
- Shows total days elapsed

### 2. Real-Time Updates
- Updates immediately when you add expenses
- Shows remaining budget
- Color-coded alerts (safe → warning → critical → danger)

### 3. Visual Progress Bar
- Green (0-79%): On track
- Yellow (80-89%): Warning
- Orange (90-99%): Critical
- Red (100%+): Budget exceeded

### 4. Flexible Start Date
- Set any start date
- Can backdate to track existing projects
- Defaults to today if not specified

## Database Schema

New fields added to `categories` table:

```sql
budget_type          VARCHAR(20)  DEFAULT 'monthly'  -- 'monthly' or 'fixed'
budget_start_date    DATETIME     NULL               -- Start date for fixed budgets
fixed_budget_spent   FLOAT        DEFAULT 0.0        -- Cached total spent (future use)
```

## API Changes

### Updated Endpoint: GET /api/budgets/status

**Response includes new field:**
```json
{
  "category_id": 5,
  "category_name": "Vacation Fund",
  "budget_limit": 50000,
  "budget_type": "fixed",    // NEW!
  "spent": 15000,
  "remaining": 35000,
  "percentage": 30.0,
  "alert_level": "safe",
  "period_start": "2025-10-26T00:00:00",
  "period_end": "2025-11-25T00:00:00"
}
```

### Updated Endpoint: POST /api/categories

**New fields in request:**
```json
{
  "name": "Vacation Fund",
  "budget_limit": 50000,
  "budget_type": "fixed",           // NEW! "monthly" or "fixed"
  "budget_start_date": "2025-10-26" // NEW! Optional start date
}
```

## Migration

The migration has been completed successfully:
```bash
✅ Added budget_type column (VARCHAR, default: 'monthly')
✅ Added budget_start_date column (DATETIME, nullable)
✅ Added fixed_budget_spent column (FLOAT, default: 0.0)
```

All existing budgets are automatically set to `budget_type = 'monthly'` to maintain backward compatibility.

## Comparison Table

| Feature                    | Monthly Budget      | Fixed Budget        |
|---------------------------|---------------------|---------------------|
| **Resets**                | Every month         | Never               |
| **Best For**              | Recurring expenses  | One-time projects   |
| **Time Period**           | Current month       | Since start date    |
| **Rollover Option**       | ✅ Yes              | ❌ N/A              |
| **Start Date**            | Auto (1st of month) | User-defined        |
| **End Date**              | Last day of month   | When budget exhausted |
| **Example**               | Monthly food budget | Vacation savings    |

## Tips for Using Fixed Budgets

1. **Be Specific**: Create dedicated categories for fixed budgets (e.g., "Summer Vacation 2025" instead of generic "Travel")

2. **Set Realistic Amounts**: Fixed budgets should have a clear total goal

3. **Use Start Dates**: Set the start date when you first decided on the budget

4. **Monitor Progress**: Check the budgets page regularly to track spending

5. **Complete and Archive**: Once exhausted, you can delete or rename the category for future use

## Example Scenarios

### Scenario 1: Wedding Planning
```
Category: Wedding 2026
Type: Fixed
Budget: 500,000
Start: Jan 1, 2025
Duration: Track until wedding day
```

### Scenario 2: Car Purchase Fund
```
Category: New Car Fund
Type: Fixed
Budget: 300,000
Start: Today
Goal: Save/track until purchase
```

### Scenario 3: Back-to-School Shopping
```
Category: School Supplies 2025
Type: Fixed
Budget: 15,000
Start: Aug 1, 2025
Duration: Through September
```

## Frontend Changes

### Categories Page (`/categories`)
- ✅ Budget type selector (Monthly vs Fixed)
- ✅ Start date input for fixed budgets
- ✅ Purple "Fixed" badge on category cards
- ✅ Shows start date on fixed budget cards

### Budgets Page (`/budgets`)
- ✅ Purple "Fixed" badge on fixed budget cards
- ✅ Shows "Since [date] (X days)" instead of month range
- ✅ Cumulative spending tracking
- ✅ Real-time progress updates

## Troubleshooting

### Q: Can I convert a monthly budget to fixed?
**A:** Yes! Edit the category and change the budget type to "Fixed". Set a start date.

### Q: What happens to existing budgets?
**A:** All existing budgets remain as "monthly" budgets. The feature is backward compatible.

### Q: Can I have both monthly and fixed budgets?
**A:** Yes! You can have some categories with monthly budgets and others with fixed budgets.

### Q: Does the fixed budget ever reset?
**A:** No, fixed budgets track cumulative spending from the start date until you manually reset or delete them.

### Q: Can I change the start date later?
**A:** Yes, you can edit the category and change the start date. The system will recalculate spending from the new date.

## Summary

✅ **Implemented**: Fixed budget type
✅ **Migration**: Completed successfully
✅ **Backend**: API updated to support fixed budgets
✅ **Frontend**: UI updated with budget type selection
✅ **Tracking**: Cumulative spending calculation working
✅ **Display**: Budget page shows fixed vs monthly correctly

The fixed budget feature is now fully functional and ready to use! 🎉


