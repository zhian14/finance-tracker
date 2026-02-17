# ScPL Syntax & Action Reference

## Language Basics

### Docs & Editor
- Docs: https://docs.scpl.dev
- Editor: https://editor.scpl.dev
- Note: ScPL hasn't been updated for iOS 13/14+ actions. For newer actions, consider Jellycuts.

### Comments
```
# comment
// comment
-- comment
```

### Variables
- `v:Name` — SetVariable variables (mutable)
- `mv:Name` — Magic variables (captured with `-> mv:Name`)
- `s:CurrentDate` — Special built-in variable
- Interpolation: `\(v:Name)` or `\(mv:Name)` inside Text

### Pipeline
Each action receives input from the previous action's output. Use `GetVariable` to switch pipeline input. Use `SetVariable` to save pipeline output.

### Parameter Casing
**CRITICAL**: Always use exact camelCase from docs. Lowercase params may silently fail.
- `showDocumentPicker` (NOT `showdocumentpicker`)
- `filePath` (NOT `filepath`)
- `errorIfNotFound` (NOT `errorifnotfound`)
- `dateFormat` / `formatString` (NOT `dateformat` / `formatstring`)
- `inputType` (NOT `inputtype`)
- `defaultAnswer` (NOT `defaultanswer`)
- `makeNewLine` (NOT `makenewline`)

## Actions Reference

### File Operations

#### GetFile
```
GetFile service="iCloud Drive" showDocumentPicker=false filePath="path" errorIfNotFound=false
```
- `showDocumentPicker` defaults **true** — MUST set false for silent reads
- `errorIfNotFound` defaults **true** — set false for graceful missing-file handling

#### AppendToFile
```
AppendToFile service="iCloud Drive" filePath="path" makeNewLine=true
```
- Params: `service`, `filePath`, `mode` (Append/Prepend), `makeNewLine`
- **No** `showDocumentPicker` param — can't open picker

#### SaveFile (overwrite)
```
SaveFile service="iCloud Drive" askWhereToSave=false destinationPath="path" overwriteIfFileExists=true
```
- `askWhereToSave` defaults **true** — MUST set false
- Use for edit/delete operations (rewrite entire file)

### Date Operations

#### Date
```
Date -> mv:Now
```
Returns current date/time as a Date object.

#### FormatDate
```
FormatDate dateFormat="Custom" formatString="yyyy-MM-dd HH:mm"
```
Formats pipeline date into string.

#### AdjustDate
```
GetVariable mv:SomeDate
AdjustDate [Subtract, 7, Days]
```
- Syntax: `[Add|Subtract, number, Seconds|Minutes|Hours|Days|Weeks|Months|Years]`
- Alt: `[Get, Start, Of, Day|Week|Month|Year]`

#### GetTimeBetweenDates
```
GetTimeBetweenDates getTimeFrom="Other" otherDate=mv:SomeDate in="Days"
```
- `getTimeFrom`: "Right Now" (default) or "Other"
- `in`: "Total Time", "Seconds", "Minutes", "Hours", "Days", "Weeks", "Months", "Years"

### User Input

#### AskForInput
```
AskForInput question="How much?" inputType="Number" -> mv:Amount
AskForInput question="Name?" inputType="Text" defaultAnswer="-" -> mv:Name
```

#### ChooseFromList
```
ChooseFromList prompt="Pick one" selectMultiple=false
```

#### ChooseFromMenu (supports nesting)
```
ChooseFromMenu prompt="Menu" items=["A", "B"]
Case "A"
  ...
Case "B"
  ChooseFromMenu prompt="Sub" items=["C", "D"]
  Case "C"
    ...
  Case "D"
    ...
  End Menu
End Menu
```

### Control Flow

#### If / Otherwise / End If
```
-- String:
If "Equals" "value"
If "Contains" "value"

-- Numeric:
If "Is Greater Than" 0
If "Is Less Than" 100

-- With else:
If "Equals" "X"
  ...
Otherwise
  ...
End If
```
- Numeric params accept variables
- Enum fields cannot mix text+variables

#### RepeatWithEach / End Repeat
```
GetVariable v:List
RepeatWithEach
  -- current item is in pipeline
  SetVariable v:Item
End Repeat
```

#### Repeat (finite)
```
Repeat 5
  ...
End Repeat
```

### Data Operations

#### SplitText
```
SplitText separator="New Lines"
SplitText separator="Custom" custom="|"
```

#### GetItemfromList
```
GetItemfromList get="First Item"
GetItemfromList get="Last Item"
GetItemfromList get="Item at Index" index=2
```
Note: 1-based indexing.

#### Count
```
Count count="Items"
Count count="Characters"
Count count="Words"
Count count="Sentences"
Count count="Lines"
```

#### Calculate
```
GetVariable v:X
Calculate "+" mv:Y
SetVariable v:X
```
Operators: `+`, `-`, `×`, `÷`
**NOT** `/` for division — use `÷`

#### Text
```
Text "Hello \(v:Name), you have \(mv:Amount)"
```

### Output

#### ShowAlert
```
ShowAlert title="Title" message="Body text"
```
Short confirmation messages.

#### ShowResult
```
ShowResult "Long formatted text\nWith newlines"
```
For dashboards, reports, multi-line output.

### Lists
```
List items=["item1", "item2", "item3"]
-- OR barlist:
List
| item1
| item2
```

## Common Patterns

### Accumulator (sum values in a loop)
```
Number 0
SetVariable v:Total
GetVariable v:Lines
RepeatWithEach
  SplitText separator="Custom" custom="|"
  SetVariable v:Parts
  GetItemfromList get="Item at Index" index=2 -> mv:Amount
  GetVariable v:Total
  Calculate "+" mv:Amount
  SetVariable v:Total
End Repeat
```

### String builder (build report text)
```
Text ""
SetVariable v:Report
-- In loop:
Text "\(v:Report)  New line here\n"
SetVariable v:Report
```

### File existence check
```
GetFile service="iCloud Drive" showDocumentPicker=false filePath="path" errorIfNotFound=false -> mv:File
Count count="Characters" -> mv:Len
GetVariable mv:Len
If "Is Greater Than" 0
  -- File exists and has content
Otherwise
  -- File missing or empty
End If
```

### Compare via difference (avoid variable in If numeric)
```
GetVariable v:Spent
Calculate "-" v:Limit -> mv:Diff
GetVariable mv:Diff
If "Is Greater Than" 0
  -- Over limit
Otherwise
  -- Under limit
End If
```

### Weekly date range check
```
-- Pre-compute 7 date strings, concatenate with |
-- For each entry, extract date portion, check Contains
Text "\(mv:WeekDates)"
If "Contains" "\(mv:EntryDateOnly)"
  -- Within this week
End If
```

### Strip emoji prefix from display label
```
GetVariable mv:DisplayLabel
SplitText separator="Custom" custom=" "
GetItemfromList get="Last Item" -> mv:CleanLabel
```
