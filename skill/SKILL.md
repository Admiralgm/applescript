---
name: applescript
description: "Use when writing, debugging, or running AppleScript on macOS. Covers syntax, classes, commands, control flow, handlers, script objects, and osascript integration."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [applescript, macos, automation, scripting, osascript]
    related_skills: [macos-computer-use, imessage, apple-notes, apple-reminders]
---

# AppleScript Language Guide

## Overview

AppleScript is a scripting language created by Apple for controlling scriptable Macintosh applications and parts of macOS itself. It uses an English-like syntax with reserved keywords, object specifiers, and Apple events for interapplication messaging. This skill is based on the complete AppleScript Language Guide (Apple developer documentation, 2016 archive).

**This skill loads on macOS only.** All commands here assume a Mac with AppleScript 2.0+ (macOS 10.5+, universally available on all modern Macs).

## When to Use

- Writing AppleScript scripts for macOS automation
- Running scripts via `osascript` from the terminal
- Controlling Mac applications (Finder, TextEdit, Mail, Safari, System Events, etc.)
- Creating automations that interact with macOS UI, files, clipboard, or apps
- Debugging existing AppleScript code
- Working with Script Libraries or Folder Actions

**Don't use for:**
- iOS/iPadOS automation (AppleScript is macOS-only)
- Shell scripting (use bash/zsh/Python directly)
- Cross-platform automation (use Python or similar)

## Running AppleScript

### From Terminal (osascript)

```bash
# Run a script file
osascript /path/to/script.scpt

# Run inline AppleScript
osascript -e 'tell application "Finder" to get name of every disk'

# Multiple -e flags for multi-line scripts
osascript -e 'tell application "Finder"' -e 'get name of every disk' -e 'end tell'

# Run from stdin (pipe)
echo 'display dialog "Hello"' | osascript

# Run a shebang script (#!/usr/bin/osascript)
chmod +x script.applescript
./script.applescript
```

### From Hermes (terminal tool)

```python
# Single-line AppleScript via terminal
terminal('osascript -e \'display dialog "Hello World"\'')
```

### Key Rules

1. **`osascript -e`** wraps each line in quotes. Use multiple `-e` flags for multi-line scripts.
2. **Shebang scripts** start with `#!/usr/bin/osascript` and use `#` for comments.
3. **Compiled scripts** (`.scpt`) can't be read as text — use `.applescript` for plain text.
4. **Privileges**: Some commands (system events, UI scripting) may need Accessibility permissions.

## Lexical Conventions

### Character Set
AppleScript 2.0+ uses **Unicode** throughout. Comments and text can contain any Unicode characters.

### Identifiers
- Must begin with a **letter** (A-Z, a-z)
- Can contain letters, digits (0-9), and underscore (`_`)
- **Case-insensitive**: `myvariable` = `MyVariable` = `MYVARIABLE`
- AppleScript remembers the first capitalization it encounters
- Vertical bar escape: `|back&forth|` allows any characters (not recommended)
- Examples of valid identifiers: `areaOfCircle`, `Agent007`, `axis_of_rotation`
- Invalid: `C-`, `back&forth`, `999`, `Why^Not`

### Comments
```applescript
-- End-of-line comment (two hyphens)
# Also end-of-line comment (AppleScript 2.0+, for shebang scripts)

(* Block comment
   Can span multiple lines
   Can be nested (* like this *) *)
```

### Continuation Character
Use `¬` (Option-L on US keyboard) to continue a statement to the next line:
```applescript
display dialog "This is just a test." buttons {"Great", "OK"} ¬
    default button "OK" giving up after 3
```
In Script Editor: Option-Return inserts the continuation character and moves to next line.

### Literals

| Type | Syntax | Example |
|------|--------|---------|
| Text | `"double-quoted"` | `"Hello World"` |
| Number (integer) | digits | `42`, `-94596` |
| Number (real) | with decimal | `3.1415`, `9.99E+10` |
| Boolean | `true` / `false` | `true` |
| List | `{item, item, ...}` | `{1, 7, "Beethoven", 4.5}` |
| Record | `{label:value, ...}` | `{product:"pen", price:2.34}` |
| Empty list | `{}` | `{}` |

### Keywords (Reserved Words)

AppleScript keywords are all **lowercase alphabetic**. Do not reuse them as variable names. Full keyword list in `references/applescript-keywords.md`. Most common:

```
about  above  after  against  and  as  at  before  beginning  between  by
contains  continue  copy  div  does  else  end  equal  error  every  exit
false  first  for  from  get  given  global  if  in  is  it  its  last  local
me  mod  my  not  of  on  or  property  repeat  return  script  set  tell
then  to  true  try  until  where  while  whose  with  without
```

## AppleScript Fundamentals

### Objects and Classes

AppleScript is **object-oriented**. Everything is an object — instances of classes with properties and elements. Key concepts:

- **Property**: A labeled characteristic with a single value (e.g., `name` of a window)
- **Element**: An object contained within another object (e.g., `paragraph` in a `document`)
- **Class**: Defines what properties and elements an object has (e.g., `text`, `integer`, `list`)

### Object Specifiers

An object specifier describes how to find an object by its **class**, **container**, and **reference form**:

```applescript
paragraph 1 of document 1   -- class=paragraph, container=document 1, form=index
tell application "TextEdit"
    paragraph 1 of document 1   -- tell provides outer container (TextEdit)
end tell
```

- **Absolute specifier**: Uniquely identifies an object (`document 1 of application "TextEdit"`)
- **Relative specifier**: Resolved using the `tell` target (`paragraph 1 of document 1` inside a tell block)
- **Containers** specified with `of` or `in`: `folder "Applications" of startup disk`
- Possessive form: `first window's name` (same as `name of first window`)

### The `it` and `me` Keywords

- `me` / `my` / `of me` → refers to the **current script**
- `it` / `its` / `of it` → refers to the **current target** (the `tell` target)

```applescript
tell application "Finder"
    me      -- result: «script» (the script, not Finder)
    it      -- result: application "Finder" (the tell target)
    version -- result: "10.5.1" (Finder's version, the default target)
    my version  -- result: "2.0" (AppleScript's version)
end tell
```

### Coercion (Type Conversion)

Use `as` to convert between classes. Not all conversions are valid:

```applescript
set myText to 2 as text          -- "2" (integer to text)
set myNum to "3.14" as real       -- 3.14 (text to real)
set myList to 42 as list          -- {42} (scalar to single-item list)
{5, "George", 11.43} as text     -- "5George11.43Bill"
```

Full coercion table in `references/applescript-classes.md`.

### Text Item Delimiters

```applescript
set AppleScript's text item delimiters to {", "}
{"bread", "milk", "butter", 10.45} as string
-- result: "bread, milk, butter, 10.45"

set AppleScript's text item delimiters to {":"}
get last text item of "Hard Disk:CD Contents:Release Notes"
-- result: "Release Notes"
```

**Always save and restore delimiters** (they persist globally):
```applescript
set savedDelimiters to AppleScript's text item delimiters
try
    set AppleScript's text item delimiters to {"**"}
    -- do work
    set AppleScript's text item delimiters to savedDelimiters
on error m number n
    set AppleScript's text item delimiters to savedDelimiters
    error m number n  -- resignal
end try
```

### Global Constants

| Constant | Description |
|----------|-------------|
| `AppleScript` | Access to AppleScript properties (`pi`, `result`, `version`, `text item delimiters`) |
| `pi` | 3.14159265359 |
| `result` | Value of last executed statement |
| `space`, `tab`, `return`, `linefeed`, `quote` | Text constants |
| `current application` | The app running the script (usually Script Editor) |
| `missing value` | Placeholder for uninitialized data |
| `true`, `false` | Boolean constants |

### Aliases and Files

- `alias` — dynamic reference to an **existing** file system object (survives moves/renames)
- `file` — reference to a file at a specific location (can be non-existent)
- `POSIX file` — file specified with POSIX path (`/Applications/Mail.app`)

```applescript
-- HFS path (colon-separated)
set notesAlias to alias "Hard_Disk:Users:myUser:Feb_Notes.rtf"
-- POSIX path
set notesFile to POSIX file "/Users/myUser/Feb_Notes.rtf"
-- Get POSIX path from alias
POSIX path of notesAlias -- "/Users/myUser/Feb_Notes.rtf"
```

## Variables and Properties

### Defining Properties

```applescript
property windowCount : 0
property defaultName : "Barry"
property strangeValue : (pi * 7)^2
```

- Property values **persist** across script runs (until recompiled)
- Cannot declare properties inside handlers
- Properties are accessible everywhere in the script object

### Declaring Variables

```applescript
-- Implicit (set command)
set myName to "John"
copy 33 to myAge

-- Explicit local
local windowCount, agentName
set windowCount to 0

-- Explicit global
global gAgentCount
set gAgentCount to getCurrentAgentCount()
```

### `set` vs `copy`

| `set` | `copy` |
|-------|--------|
| Creates a **reference** to the original | Creates an **independent deep copy** |
| Changes to mutable objects affect both | Changes to one do not affect the other |
| Use for simple values, strings | Use for lists, records, dates, script objects |

```applescript
set myList to {1, 2, 3}
set yourList to myList          -- yourList refers to SAME list
set item 1 of myList to 4
-- both myList and yourList are now {4, 2, 3}

copy myList to newList          -- newList is independent
set item 1 of myList to 99
-- myList = {99, 2, 3}, newList still = {4, 2, 3}
```

### Scope

| Declaration | Scope | Lifetime |
|-------------|-------|----------|
| `property x: 3` | Entire script object | Persists until recompiled |
| `global x` | Entire script (if declared at top) | Persists until reinitialized or recompiled |
| `local x` | Current handler/script only | Reset each run |
| `set x to 3` | Current `run` handler (implicitly local) | Reset each run |

## Control Statements

### if Statements

```applescript
-- Simple (one-line)
if ageOfCat > 1 then display dialog "Not a kitten."

-- Compound (multi-line)
if currentTemp < 60 then
    set response to "It's chilly."
else if currentTemp > 80 then
    set response to "It's hot."
else
    set response to "It's nice."
end if
```

### repeat Statements

```applescript
-- Repeat N times
repeat 5 times
    -- statements
end repeat

-- Repeat with loop variable (from/to)
repeat with i from 1 to 10
    -- statements using i
end repeat

-- Repeat with list items
repeat with currentWord in wordList
    -- statements using currentWord
end repeat

-- Repeat while condition is true
repeat while someCondition
    -- statements
end repeat

-- Repeat until condition is true
repeat until someCondition
    -- statements
end repeat

-- Repeat forever (exit manually)
repeat
    if doneFlag then exit repeat
end repeat
```

### tell Statements

```applescript
-- Simple tell
tell application "Finder" to empty trash

-- Block tell
tell application "TextEdit"
    set paraText to paragraph 1 of front document
end tell

-- Nested tell
tell application "TextEdit"
    tell front document
        set word 1 to "Hello"
    end tell
end tell
```

### try / error Handling

```applescript
try
    -- statements that might fail
    set x to word 5 of "one two three"
on error eStr number eNum
    -- error handler: eStr=message, eNum=number
    display dialog "Error " & eNum & ": " & eStr
end try

-- Try with full error info
try
    -- statements
on error eStr number eNum partial result rList from badObj to expectedType
    -- handle, then optionally resignal:
    error eStr number eNum partial result rList from badObj to expectedType
end try

-- Signal your own error
error "Custom error message" number 500
```

### considering / ignoring

```applescript
-- Text comparison attributes
considering case
    "BOB" = "bob" -- result: false
end considering

ignoring white space
    "Hello Bob" = "HelloBob" -- result: true
end ignoring

-- Application responses (don't wait for response)
tell application "Finder"
    ignoring application responses
        empty the trash
    end ignoring
end tell
```

Attributes for text comparison: `case`, `diacriticals`, `hyphens`, `numeric strings`, `punctuation`, `white space`.

Default: case and numeric strings are **ignored**; all others are **considered**.

### with timeout

```applescript
with timeout of 30 seconds
    tell application "Finder" to empty trash
end timeout
```

### use Statements (OS X 10.10+)

```applescript
use application "Mail"        -- import commands from Mail
use scripting additions       -- explicit Standard Additions import
use framework "Foundation"   -- import Objective-C framework (AppleScriptObjC)
```

## Handlers (Functions)

### Defining Handlers

```applescript
-- Simple (no parameters)
on helloWorld()
    display dialog "Hello World"
end helloWorld

-- Positional parameters
on minimumValue(x, y)
    if x < y then return x
    return y
end minimumValue

-- Labeled parameters (English-like)
on rock around the clock
    display dialog (clock as text)
end rock

-- Patterned positional parameters
on displayPoint({x, y})
    display dialog ("x = " & x & ", y = " & y)
end displayPoint

-- Interleaved parameters (Objective-C style, 10.10+)
on areaOfRectangleWithWidth:w height:h
    return w * h
end areaOfRectangleWithWidth:height:

-- With type specification
on factorial(x as integer)
    if x > 0 then return x * factorial(x - 1)
    return 1
end factorial

-- With default value (10.10+)
on make new theClass with data theData : missing value
    -- theData defaults to missing value if not provided
end make
```

### Calling Handlers

```applescript
helloWorld()                          -- no params
minimumValue(5, 105)                 -- positional
rock around the current date          -- labeled
displayPoint({3, 8})                  -- patterned
its areaOfRectangleWithWidth:5 height:10  -- interleaved (must use tell/its/my)

-- Inside a tell block, use "of me" or "my"
tell application "TextEdit"
    my minimumValue(12, 400)         -- "my" required!
end tell
```

### Return Values

```applescript
on factorial(x)
    if x > 0 then
        return x * factorial(x - 1)
    else
        return 1
    end if
end factorial

factorial(10) -- result: 3628800
```

If no `return` statement, the value of the last statement is returned.

### Passing by Reference vs Value

- **Mutable** (passed by reference): `date`, `list`, `record`, `script`
- **Immutable** (effectively by value): `integer`, `real`, `text`, `boolean`, etc.

### Special Handlers

```applescript
-- run handler (executed when script runs)
on run
    display dialog "Script started"
end run

-- open handler (for droplets — receives dropped files)
on open fileList
    repeat with f in fileList
        -- process each file
    end repeat
end open

-- idle handler (for stay-open applets — called periodically)
on idle
    -- do periodic work
    return 60 -- return seconds until next idle call (0 = quit)
end idle

-- quit handler
on quit
    -- cleanup
    continue quit
end quit
```

## Script Objects

### Defining Script Objects

```applescript
script John
    property HowManyTimes : 0
    
    to sayHello to someone
        set HowManyTimes to HowManyTimes + 1
        return "Hello " & someone
    end sayHello
end script

-- Using it
tell John to sayHello to "Herb"  -- "Hello Herb"
```

### Inheritance

```applescript
script Alex
    on sayHello()
        return "Hello, " & getName()
    end sayHello
    
    on getName()
        return "Alex"
    end getName
end script

script AlexJunior
    property parent : Alex    -- inherits from Alex
    
    on getName()
        return "Alex Jr"
    end getName
end script

tell Alex to sayHello()        -- "Hello, Alex"
tell AlexJunior to sayHello()  -- "Hello, Alex Jr" (inherited sayHello, own getName)
```

Key inheritance rules:
- Use `my` or `of me` to refer to inherited properties from within a child
- Parent-child property changes are **dynamic** (changing parent changes child's inherited value)
- A child can have only **one** parent

### Script Libraries (OS X 10.9+)

Save a script in a `Script Libraries` folder, then reference it:
```applescript
tell script "My Library" to doSomething()
```

Search locations (in order):
1. Script bundle's `Resources` directory
2. Running application's `Resources` directory
3. `OSA_LIBRARY_PATH` environment variable paths
4. `~/Library/Script Libraries/`
5. `/Library/Script Libraries/`
6. `/System/Library/Script Libraries/`

## Classes Reference

AppleScript built-in classes. Full details in `references/applescript-classes.md`.

### Quick Reference

| Class | Description | Key Properties |
|-------|-------------|----------------|
| `alias` | Reference to existing file | `class`, `POSIX path` |
| `application` | An application | `name`, `version`, `frontmost`, `running`, `id` |
| `boolean` | true/false | `class` |
| `class` | Type identifier | `class` |
| `constant` | Predefined value | `class` |
| `date` | Date and time | `day`, `weekday`, `month`, `year`, `time`, `date string`, `time string` |
| `file` | File reference (can be non-existent) | `class`, `POSIX path` |
| `integer` | Whole number (max 536870911) | `class` |
| `list` | Ordered collection | `class`, `length`, `rest`, `reverse`, `item` elements |
| `number` | Synonym for integer or real | `class` |
| `real` | Floating-point number | `class` |
| `record` | Unordered labeled properties | `class` |
| `reference` | Object specifier wrapper | `class`, `contents` |
| `script` | Script object | `class`, `name`, `id`, `version`, `parent` |
| `text` | Unicode string | `class`, `id`, `length`, `quoted form` |
| `unit types` | Measurement units | convert via `as` |

### Text Class Details

```applescript
-- Special string characters
"Line1" & return & "Line2"    -- return = newline
"Tab" & tab & "here"            -- tab character
"He said " & quote & "hi" & quote  -- quote = double quote char

-- Text properties
length of "Hello"              -- 5
words of "Hello World Foo"     -- {"Hello", "World", "Foo"}
characters of "ABC"            -- {"A", "B", "C"}
paragraphs of "Line1\nLine2"  -- {"Line1", "Line2"}

-- quoted form (for shell commands)
quoted form of "/path with spaces/file" -- shell-escaped
```

### Date Class Details

```applescript
set theDate to current date
-- result: date "Friday, November 9, 2007 11:35:50 AM"

weekday of theDate    -- Friday
day of theDate         -- 9
month of theDate       -- November
year of theDate        -- 2007
time of theDate        -- 43118 (seconds since midnight)
date string of theDate -- "Friday, November 9, 2007"
time string of theDate -- "11:35:50 AM"

-- Date arithmetic (in seconds)
set futureDate to current date + 4 * days + 3 * hours + 2 * minutes
-- Constants: minutes=60, hours=3600, days=86400, weeks=604800

-- Create date from string
set myDate to date "3/4/2008"
set myDate to date "Nov 19, 2007 3:00 PM"
```

### List Operations

```applescript
set myList to {"a", "b", "c", 1, 2, 3}

count myList                  -- 6
length of myList              -- 6
item 2 of myList              -- "b"
items 2 thru 4 of myList      -- {"b", "c", 1}
first item of myList           -- "a"
last item of myList            -- 3
rest of myList                -- {"b", "c", 1, 2, 3}
reverse of myList             -- {3, 2, 1, "c", "b", "a"}

-- Adding items
set beginning of myList to 0   -- {0, "a", "b", ...}
set end of myList to "end"    -- {..., 3, "end"}

-- Concatenation
{1, 2} & {3, 4}               -- {1, 2, 3, 4}
{1, 2} & "hello"              -- {1, 2, "hello"}
```

## Commands Reference

Full command details in `references/applescript-commands.md`. Most commonly used:

### Core Commands

```applescript
-- get / set
get name of front window of application "Finder"
set myName to "John"

-- copy (creates independent copy)
copy myList to backupList

-- count / number of
count items of myList
number of words in "hello world"

-- run
run script "display dialog \"hi\""
```

### Display and User Interaction

```applescript
-- Dialog
display dialog "Hello World" buttons {"OK", "Cancel"} default button "OK" giving up after 3
-- Returns: {button returned:"OK"}

-- Alert
display alert "Warning" message "Something went wrong" as critical

-- Notification
display notification "Task complete" with title "My Script" sound name "Glass"

-- Say (text-to-speech)
say "Hello, how are you?"
say "The time is " & time string of (current date)

-- Beep
beep 3  -- three system alert sounds

-- Delay
delay 3       -- wait 3 seconds
delay 0.5     -- wait half a second

-- Log (Script Editor only)
log "Debug: x = " & x
```

### File Commands

```applescript
-- Choose file/folder
set aFile to choose file with prompt "Select a file:" of type {"public.rtf"} invisibles false
set aFolder to choose folder with prompt "Select a folder:"
set newName to choose file name with prompt "Save as:" default name "Report.rtf"

-- File info
info for alias "HD:Users:file.txt"

-- Path to special folders
path to desktop folder
path to documents folder
path to applications folder
path to home folder
path to downloads folder
path to pictures folder
path to library folder
path to system folder

-- Read/write files
set fp to open for access POSIX file "/tmp/test.txt" with write permission
write "Hello World" to fp
close access fp

set fileContents to read POSIX file "/tmp/test.txt"
-- Read specific lines
set firstLine to read POSIX file "/tmp/test.txt" from 1 to 20  -- first 20 bytes
```

### Clipboard

```applescript
set the clipboard to "Hello"
set clipContent to the clipboard as text
clipboard info  -- info about clipboard contents
```

### System / Application Control

```applescript
-- Activate (bring to front)
tell application "TextEdit" to activate

-- Check if running (doesn't launch)
if application "iTunes" is running then
    -- do something
end if

-- Launch
tell application "TextEdit" to launch

-- Quit
tell application "TextEdit" to quit

-- Open file
tell application "TextEdit" to open POSIX file "/path/to/file.rtf"

-- System Events (powerful system automation)
tell application "System Events"
    -- Get process info
    name of every process whose foreground is true
    -- Keystroke / UI scripting
    keystroke "Hello"
    keystroke "c" using command down
    -- Click menu items
    click menu item "Save" of menu "File" of menu bar 1 of process "TextEdit"
end tell
```

## Operators

Full operator details in `references/applescript-operators.md`.

### Arithmetic

```applescript
3 + 7       -- 10 (addition)
3 - 7       -- -4 (subtraction)
3 * 7       -- 21 (multiplication)
7 / 2       -- 3.5 (division, returns real)
7 div 2     -- 3 (integer division, truncates)
7 mod 2     -- 1 (modulo/remainder)
3 ^ 2       -- 9.0 (exponentiation, returns real)
-7          -- -7 (unary minus)
```

### Comparison

```applescript
3 = 3          -- true (equal)
3 is not 3     -- false (not equal, also: ne)
3 > 2          -- true
3 >= 3         -- true (also: is greater than or equal to)
3 < 4          -- true
3 <= 3         -- true (also: is less than or equal to)
```

### Logical

```applescript
true and false   -- false (short-circuits)
true or false    -- true (short-circuits)
not true         -- false
```

### Containment

```applescript
{"a", "b", "c"} contains "b"              -- true
{"a", "b", "c"} contains {"b", "c"}       -- true (sublist)
"operand" contains "era"                  -- true (substring)
{name:"Matt"} contains {name:"Matt"}      -- true (record subset)
{"a", "b"} is contained by {"a", "b", "c"} -- true
"Hello" starts with "Hel"                  -- true
"World" ends with "rld"                    -- true
```

### Concatenation (&)

```applescript
"dump" & "truck"        -- "dumptruck" (text + text = text)
"Route " & 66           -- "Route 66" (text + other = text, coerces right)
66 & "Route "           -- {66, "Route "} (non-text + text = LIST)
{1, 2} & {3, 4}         -- {1, 2, 3, 4} (list + list = list)
{a:1} & {b:2}           -- {a:1, b:2} (record + record = record)
true & false            -- {true, false} (other = list)
```

### Coercion (as)

```applescript
2 as text               -- "2"
"1.5" as real           -- 1.5
42 as list              -- {42}
{1, 2, 3} as text       -- "123" (uses text item delimiters)
```

### Operator Precedence (highest to lowest)

| Order | Operators | Associativity |
|-------|-----------|---------------|
| 1 | `( )` | Innermost first |
| 2 | `+` `-` (unary) | - |
| 3 | `^` | Right to left |
| 4 | `*` `/` `div` `mod` | Left to right |
| 5 | `+` `-` | Left to right |
| 6 | `&` | Left to right |
| 7 | `as` | Left to right |
| 8 | `<` `<=` `>` `>=` | None |
| 9 | `=` | None |
| 10 | `not` | Unary |
| 11 | `and` | Left to right |
| 12 | `or` | Left to right |

## Reference Forms

Ways to specify objects in containers. Full details in `references/applescript-reference-forms.md`.

| Form | Syntax | Example |
|------|--------|---------|
| **Index** | `class index` | `paragraph 1`, `word 3` |
| **Name** | `class named "name"` | `folder "Documents"` |
| **ID** | `class id idValue` | `window id 283` |
| **Every** | `every class` / `pluralClass` | `every word`, `paragraphs` |
| **Range** | `class start thru end` | `words 2 thru 5` |
| **Filter** | `class whose boolean` | `windows whose name is "X"` |
| **Arbitrary** | `some class` | `some word of document 1` |
| **Relative** | `before` / `after` / `beginning of` / `end of` | `before paragraph 4` |

### Index Reference
```applescript
item 1 of myList           -- first item
item -1 of myList          -- last item (negative indices count from end)
word 2 of "hello world"   -- "world"
paragraph 1 of document 1 -- first paragraph
```

### Name Reference
```applescript
folder "Applications" of startup disk
document "Report.rtf" of application "TextEdit"
window "Main" of application "Finder"
```

### Filter (whose) Reference
```applescript
-- Get all Finder windows not named "Old"
every window whose name is not "Old Report.rtf"

-- Files matching condition
every file whose name starts with "temp" and size > 1000
```

## Common Patterns and Recipes

### Read a File

```applescript
-- Read entire file
set fileContent to read POSIX file "/path/to/file.txt"

-- Read lines
set fileLines to paragraphs of (read POSIX file "/path/to/file.txt")
```

### Write a File

```applescript
set theFile to POSIX file "/tmp/output.txt"
set fp to open for access theFile with write permission
set eof fp to 0  -- truncate
write "Hello World\n" to fp
close access fp
```

### List Files in Folder

```applescript
-- Via Finder
tell application "Finder"
    set fileList to name of every file of folder "Documents" of home
end tell

-- Via System Events (faster, no UI)
tell application "System Events"
    set fileList to name of every file of folder "~/Documents"
end tell

-- Via shell (simplest)
set fileList to paragraphs of (do shell script "ls ~/Documents")
```

### Run Shell Command

```applescript
-- do shell script (Standard Additions)
set result to do shell script "echo 'Hello'"
-- result: "Hello"

-- With input
set result to do shell script "wc -l" with input "line1\nline2\nline3"

-- With administrator privileges
do shell script "softwareupdate -i -a" with administrator privileges

-- Multiple commands with pipes
set result to do shell script "ls -la /tmp | grep -i cache | sort -r"
```

### Send Notification

```applescript
display notification "Scan complete: 42 files processed" with title "Job Done" subtitle "Scanner" sound name "Glass"
```

### Open URL in Browser

```applescript
-- Default browser
open location "https://example.com"

-- Specific browser
tell application "Safari"
    activate
    open location "https://example.com"
end tell
```

### Send Email via Mail

```applescript
tell application "Mail"
    set newMsg to make new outgoing message with properties {subject:"Test", content:"Hello", visible:true}
    tell newMsg
        make new to recipient at end of to recipients with properties {address:"user@example.com"}
    end tell
    send newMsg
end tell
```

### Parse Text

```applescript
-- Split by delimiter
set AppleScript's text item delimiters to ","
set items_list to text items of "a,b,c,d"
-- result: {"a", "b", "c", "d"}
set AppleScript's text item delimiters to ""

-- Find and replace
on replaceText(findText, replaceText, sourceText)
    set AppleScript's text item delimiters to findText
    set pieces to text items of sourceText
    set AppleScript's text item delimiters to replaceText
    set result to pieces as text
    set AppleScript's text item delimiters to ""
    return result
end replaceText

replaceText("World", "AppleScript", "Hello World!")
-- result: "Hello AppleScript!"
```

## Error Handling

### Common Error Numbers

| Number | Meaning |
|--------|---------|
| -128 | User canceled (from `display dialog`, `choose file`, etc.) |
| -2700 | Unknown error (default for `error` with no number) |
| -2750 | Variable not defined |
| -1700 | Can't coerce (type conversion failed) |
| -1728 | Can't find object (object specifier doesn't resolve) |
| -10004 | A script command failed |

### Pattern: Handle Cancel Gracefully

```applescript
try
    set userChoice to choose file with prompt "Select a file:"
on error number -128
    -- User clicked Cancel — exit silently
    return
end try
-- Continue with userChoice...
```

### Pattern: Reset State on Error

```applescript
set savedDelimiters to AppleScript's text item delimiters
try
    set AppleScript's text item delimiters to {":"}
    -- do work
on error errMsg number errNum
    set AppleScript's text item delimiters to savedDelimiters
    error errMsg number errNum
end try
set AppleScript's text item delimiters to savedDelimiters
```

Full error code list in `references/applescript-errors.md`.

## Debugging

### Logging
```applescript
-- In Script Editor, log shows in Event Log pane
log "Current value of x: " & x

-- Use display dialog as a breakpoint
display dialog "In factorial routine; x = " & (x as string)

-- Use say for audio feedback
say "Processing complete"
```

### Console Output from osascript

```bash
# osascript output goes to stdout
osascript -e 'return "hello"'   # prints: hello

# Log statements go to stderr in terminal
osascript -e 'log "debug message"' 2>&1
```

## Remote Applications

AppleScript can target applications on remote Macs via eppc:

```applescript
-- eppc format: eppc://[user[:password]@]host
set remoteMac to "eppc://userName:pwd@MacName.local"
tell app "Finder" of machine remoteMac to close front window

-- Using terms from (for compilation against local version)
using terms from application "Finder"
    tell remoteFinder
        open application file id "com.apple.TextEdit"
    end tell
end using terms from
```

Requirements: Remote Apple Events enabled in Sharing preferences, network connection, admin auth.

## Folder Actions

Folder Actions are scripts attached to folders that trigger when the folder is modified:

```applescript
-- Triggered when items are added to the folder
on adding folder items to thisFolder after receiving addedItems
    repeat with f in addedItems
        -- process each new file
    end repeat
end adding folder items to

-- Triggered when items are removed
on removing folder items from thisFolder after losing removedItems
    -- handle removal
end removing folder items from
```

Attach via: Finder > right-click folder > Folder Actions Setup...

## Common Pitfalls

1. **Forgetting `my` / `of me` in tell blocks.** When calling a script-defined handler inside a `tell` block, you MUST use `my handlerName()` or `handlerName() of me`. Without it, AppleScript sends the command to the target application, which doesn't understand it, causing an error.

2. **Not resetting `text item delimiters`.** This is a global property. If you change it and don't restore it, all subsequent text operations in the same session are affected. Always use try/on error to restore.

3. **Using `set` instead of `copy` for mutable objects.** `set` creates a reference; `copy` creates an independent deep copy. For lists, records, dates: use `copy` when you need an independent copy.

4. **Not handling user cancel (-128).** Commands like `choose file`, `display dialog`, `choose folder` signal error -128 when the user clicks Cancel. Wrap in try/on error or your script will halt with an ugly error.

5. **Case insensitivity surprises.** AppleScript identifiers are case-insensitive (`myVar` = `MyVar`), but text comparisons ignore case by default. Use `considering case` when case matters.

6. **Confusing `it` and `me`.** Inside a `tell` block, `it` = the target application, `me` = your script. Use `my` to access script properties/handlers from within a tell block.

7. **Property persistence.** Properties persist across runs but reset on recompile. Don't rely on property values for critical state — use a file or explicit initialization.

8. **Integer limits.** AppleScript integers are limited to plus or minus 536870911 (2^29-1). Larger integers are silently converted to `real` (floating point).

9. **Date string format depends on System Preferences.** `date "3/4/2008"` is interpreted according to the user's locale settings — March 4 in US, April 3 in Europe. Use unambiguous formats or construct dates from components.

10. **`do shell script` is synchronous.** It blocks until the shell command finishes. For long-running commands, use `> /dev/null 2>&1 &` to background them, or use a background terminal process.

## Verification Checklist

- [ ] Script compiles without errors (`osascript -e 'tell application "Finder" to count every disk'`)
- [ ] All `tell` blocks have matching `end tell`
- [ ] Handlers called inside `tell` blocks use `my` or `of me`
- [ ] `text item delimiters` are saved and restored in try/error blocks
- [ ] User cancel (error -128) is handled for interactive commands
- [ ] Files opened with `open for access` are closed with `close access` (even on error)
- [ ] No keywords reused as variable names
- [ ] `set` vs `copy` chosen correctly for mutable objects

## Reference Files

- `references/applescript-classes.md` — Full class reference (alias through unit types)
- `references/applescript-commands.md` — Full command reference (all Standard Additions commands)
- `references/applescript-operators.md` — Complete operator reference with examples
- `references/applescript-control-statements.md` — All control statements in detail
- `references/applescript-reference-forms.md` — All reference forms with syntax
- `references/applescript-keywords.md` — Complete keyword list with descriptions
- `references/applescript-errors.md` — Error numbers and messages