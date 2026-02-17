# Finance Tracker — Architecture

## Data Model

All transactions in a single flat file: `Shortcuts/finance_log.txt`

### Log Format (pipe-delimited)
```
TYPE|AMOUNT|FIELD3|NOTE|DATETIME
```

| Type | Field 1 | Field 2 (idx 2) | Field 3 (idx 3) | Field 4 (idx 4) | Field 5 (idx 5) |
|------|---------|-----------------|-----------------|-----------------|-----------------|
| EXPENSE | EXPENSE | amount | category | note | yyyy-MM-dd HH:mm |
| INCOME | INCOME | amount | source | note | yyyy-MM-dd HH:mm |
| SAVING | SAVING | amount | goal name | - | yyyy-MM-dd HH:mm |
| DEBT | DEBT | amount | creditor | note | yyyy-MM-dd HH:mm |
| DEBTPAY | DEBTPAY | amount | creditor | note | yyyy-MM-dd HH:mm |

**Indexing**: GetItemfromList uses 1-based indexing.

### Budget File: `Shortcuts/finance_budgets.txt`
```
Category|MonthlyLimit
Food|5000
Transport|3000
```
One entry per category. Set Budget rewrites the file to prevent duplicates.

### Recurring File: `Shortcuts/finance_recurring.txt`
```
Amount|Category|Description
1500|Bills|Internet
500|Transport|Gas
```
Templates — Apply Recurring logs each as EXPENSE with today's date.

## Categories (fixed list)
```
Food, Transport, Bills, Entertainment, Shopping, Health, Other
```
Display with emojis: 🍔 🚗 💡 🎭 🛍 🏥 📦
**Stored without emojis** — strip emoji before writing to log.

## Menu Structure (v8.1)
```
💰 Finance Tracker
├── 💸 Add Expense ........... log + budget check
├── 💵 Add Income ............ log income source
├── 🏦 Add to Savings ........ log toward goal
├── 📉 Add Debt .............. record debt owed
├── 💳 Pay Debt .............. record payment
├── 📊 Dashboard ............. full overview
│   ├── Overall (cash, savings, debt, net worth)
│   ├── This Month (income, expenses, saved, net)
│   ├── Spending by Category (monthly, emoji labels)
│   └── Budget Status (🟢 under / 🔴 over per category)
├── 📅 Weekly Summary ........ last 7 days
│   ├── Total spent + transaction count
│   ├── Daily average
│   └── By category breakdown
├── 🎯 Savings Goals ......... deposits per goal
├── 📋 Debt Overview ......... owed vs paid per creditor
├── ⚙️ More Options
│   ├── 📏 Set Budget ........ monthly limit per category (dedupes)
│   ├── 🔁 Add Recurring ..... save expense template
│   ├── ▶️ Apply Recurring ... batch-log all templates
│   ├── 🗑 Delete Entry ...... pick & remove from log
│   ├── 📤 Export CSV ........ save as spreadsheet
│   ├── 💾 Backup Data ....... copy all 3 files
│   ├── 📥 Restore Data ...... restore from backup
│   └── ⛔️ Reset All ........ confirm + wipe everything
└── ❓ Help .................. full instructions
```

## Feature Logic

### Budget Check (after Add Expense)
1. Read `finance_budgets.txt`, find limit matching selected category
2. Read `finance_log.txt`, sum EXPENSE entries matching category + current month
3. Compare: `spent - limit > 0` → over budget warning, else show remaining

### Weekly Summary
1. Pre-compute 7 date strings using `AdjustDate [Subtract, N, Days]` for N=0..6
2. Concatenate all 7 into one pipe-separated string
3. For each EXPENSE entry: extract date portion (split by space, first item)
4. Check if concatenated dates string Contains entry date → O(1) per entry
5. Bucket into 7 category variables, sum totals

### Dashboard Single-Pass Loop
One loop through all entries calculates:
- Total income, expense, savings, debt, debt payments (all-time)
- Monthly income, expense, savings (current month)
- Per-category expense totals (7 variables: CFood, CTrans, CBills, CEnt, CShop, CHealth, COther)
- Transaction count

Then: derived values (cash, net worth, debt balance, monthly net)
Then: category report text (only categories > 0)
Then: budget status by matching each budget entry to category variables

### Delete Entry
1. Read log, present all lines in ChooseFromList
2. User picks one
3. Loop through all lines, skip first exact match, keep everything else
4. SaveFile to overwrite log

### Set Budget (deduplication)
1. Read existing budgets
2. Loop through, skip lines matching the selected category
3. Append new category|limit
4. SaveFile to overwrite (replaces old entry)

### Export CSV
- Read log, replace pipe delimiters with commas
- Add CSV header row
- Save as `finance_export_YYYYMMDD.csv`

### Backup/Restore
- Backup: copies all 3 data files to `*_backup.txt` variants
- Restore: copies backup files back to original names
- Only operates on files that exist (character count > 0)

## Known Limitations
- ScPL not updated for iOS 13/14+ actions
- No real charts — text-based formatting with emojis
- No edit entry (delete + re-add instead)
- ChooseFromList for delete shows ALL entries (can be long)
- Notes containing `|` will break field parsing
- Compiled .shortcut must be signed for iOS import
