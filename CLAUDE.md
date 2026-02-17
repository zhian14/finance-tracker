# Finance Tracker — ScPL Shortcuts Project

## What This Is
A personal finance tracker built as an Apple Shortcut using ScPL (text-based Shortcuts language). NOT related to the PAO project.

## Read These First
1. `.ai/README.md` — Project overview, file structure, version history
2. `.ai/scpl-reference.md` — Full ScPL syntax and action reference
3. `.ai/architecture.md` — Data model, menu structure, feature logic

## Quick Reference

### Compile & Sign
```bash
# Compile ScPL to .shortcut
scpl finance_tracker_v8.scpl -o finance_tracker_v8.shortcut

# Sign for iOS import (ignore stderr warnings)
shortcuts sign --mode anyone --input finance_tracker_v8.shortcut --output Finance_Tracker_v8.shortcut
```

### Tools
- **ScPL**: `npm install --global scpl-cli` (already installed)
- **scpl** library: `npm install --global scpl` (already installed)
- **macOS signing**: `shortcuts sign` (built-in)

### Key Rules
- Always use **camelCase** for ScPL parameters (`showDocumentPicker`, `filePath`, `errorIfNotFound`)
- Division operator is `÷` not `/`
- After compile, MUST sign with `shortcuts sign` — unsigned files rejected by iOS
- The `shortcuts sign` command prints `ERROR:` lines to stderr but still produces valid output
- Categories stored WITHOUT emoji prefix (e.g., "Food" not "🍔 Food") — emojis are display-only
- User prefers Taglish communication
