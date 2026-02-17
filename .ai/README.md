# Finance Tracker — Project Overview

## Project Structure
```
finance-tracker/
├── CLAUDE.md                    # Auto-loaded instructions
├── .ai/
│   ├── README.md                # This file — project overview
│   ├── scpl-reference.md        # ScPL syntax & action cheatsheet
│   └── architecture.md          # Data model, features, logic
├── finance_tracker_v6.scpl      # Old version (basic)
├── finance_tracker_v7.scpl      # Previous version
├── finance_tracker_v8.scpl      # Current version (source)
└── Finance_Tracker_v8.shortcut  # Compiled + signed (distributable)
```

## Version History

### v6 (baseline)
- 4 menu items: Add Expense, Add Income, View Balance, Monthly Summary
- Free-text category input
- Basic balance calculation

### v7
- 5 menu items: added Add to Savings, Savings Goals
- Category picker list (Food/Transport/Bills/Entertainment/Shopping/Health/Other)
- Notes field for expenses and income
- Dashboard with monthly breakdown
- **BUG**: All-lowercase parameter names (`showdocumentpicker`) caused file picker to open

### v8 / v8.1 (current)
- 11 menu items with emoji UI
- Fixed file picker bug (camelCase params)
- Budget limits per category with overspend warnings
- Weekly spending summary (last 7 days by category)
- Debt tracking (DEBT / DEBTPAY entries)
- Recurring expense templates
- Delete entry, Export CSV, Backup/Restore, Reset All
- Help screen with full instructions
- Category emojis stripped before storage for clean data

## Build & Deploy

1. Edit `finance_tracker_v8.scpl`
2. Compile: `scpl finance_tracker_v8.scpl -o finance_tracker_v8.shortcut`
3. Sign: `shortcuts sign --mode anyone --input finance_tracker_v8.shortcut --output Finance_Tracker_v8.shortcut`
4. AirDrop `Finance_Tracker_v8.shortcut` to iPhone or double-click on Mac

## Data Files (iCloud Drive)
- `Shortcuts/finance_log.txt` — All transactions
- `Shortcuts/finance_budgets.txt` — Category budget limits
- `Shortcuts/finance_recurring.txt` — Recurring expense templates
- `Shortcuts/finance_*_backup.txt` — Backup copies
