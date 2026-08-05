# AppleScript Control Statements Reference

Complete control statement reference from the AppleScript Language Guide.

## considering / ignoring (text comparison)

Specify how AppleScript treats attributes in text comparisons.

### Syntax
```applescript
considering attribute [, attribute ... and attribute] [but ignoring attribute [, attribute ... and attribute]]
    [statement]...
end considering

ignoring attribute [, attribute ... and attribute] [but considering attribute [, attribute ... and attribute]]
    [statement]...
end ignoring
```

### Attributes
| Attribute | Effect when ignored |
|-----------|-------------------|
| `case` | Uppercase = lowercase |
| `diacriticals` | Accents ignored (résumé = resume) |
| `hyphens` | Hyphens removed (anti-war = antiwar) |
| `numeric strings` | "1.10.1" > "1.9.4" = true (default: ignored) |
| `punctuation` | Punctuation marks removed |
| `white space` | Spaces, tabs, returns removed |

**Default**: `case` and `numeric strings` are **ignored**; all others are **considered**.

### Examples
```applescript
"Hello Bob" = "HelloBob"           -- false
ignoring white space
    "Hello Bob" = "HelloBob"       -- true
end ignoring

"BOB" = "bob"                      -- true (case ignored by default)
considering case
    "BOB" = "bob"                  -- false
end considering

"a" = "á"                          -- false
ignoring diacriticals
    "a" = "á"                      -- true
end considering

-- Multiple attributes
ignoring case and diacriticals
    "Babs" = "bábs"               -- true
end ignoring
```

### Nesting
```applescript
-- Inner takes precedence for same attribute
ignoring case
    considering case
        "BOB" = "bob"             -- false (inner wins)
    end considering
end ignoring
```

### Special Considerations
- Fully Unicode-aware (e.g., `ignoring case` makes "Горбач" = "ГОРБАЧ")
- `text item delimiters` respect considering/ignoring in AppleScript 2.0 (case-insensitive by default)
- Use `considering case` to enforce case-sensitive delimiters

---

## considering / ignoring (application responses)

Permits a script to continue without waiting for application responses.

### Syntax
```applescript
considering application responses
    [statement]...
end [considering]

ignoring application responses
    [statement]...
end [ignoring]
```

### Examples
```applescript
tell application "Finder"
    ignoring application responses
        empty the trash
    end ignoring
end tell

-- Mix: ignore most, but wait for specific
tell application "Finder"
    ignoring application responses
        empty the trash
        considering application responses
            set itemName to name of first item of startup disk
        end considering
    end ignoring
end tell
```

---

## error

Signals an error, invoking the error handling mechanism.

### Syntax
```applescript
error [errorMessage] [number errorNumber] [partial result resultList] [from offendingObject] [to expectedType]
```

### Parameters
- `errorMessage` — text describing the error (optional, defaults to "")
- `errorNumber` — integer error number (optional, defaults to -2700)
  - Use positive numbers 500-10000 for custom errors
  - Avoid conflicting with AppleScript/macOS error numbers
- `resultList` — partial results (rare)
- `offendingObject` — object that caused the error
- `expectedType` — expected class if coercion failed

### Examples
```applescript
-- Simple error
error "File not found" number 500

-- Resignal with original info
try
    word 5 of "one two three"
on error eStr number eNum partial result rList from badObj to expectedType
    display dialog "Handling: " & eStr
    -- Resignal:
    error eStr number eNum partial result rList from badObj to expectedType
end try

-- Resignal with custom message
try
    word 5 of "one two three"
on error
    error "There are not enough words."
end try
```

---

## if (simple)

Executes a statement if a Boolean expression is true.

### Syntax
```applescript
if boolean then statement
```

### Example
```applescript
if ageOfCat > 1 then display dialog "This is not a kitten."
```

---

## if (compound)

Executes groups of statements based on Boolean expressions.

### Syntax
```applescript
if boolean [then] [statement]...
[else if boolean [then] [statement]...]...
[else [statement]...]
end [if]
```

### Examples
```applescript
if currentTemp < 60 then
    set response to "It's a little chilly today."
else if currentTemp > 80 then
    set response to "It's getting hotter today."
else
    set response to "It's a nice day today."
end if
display dialog response
```

Can have unlimited `else if` clauses. First true branch executes, then exits the if statement.

---

## repeat (forever)

Repeats until `exit repeat` or `return`.

### Syntax
```applescript
repeat
    [statement]...
end [repeat]
```

### Example
```applescript
repeat
    -- perform operations
    if someBooleanTest then
        exit repeat
    end if
end repeat
```

**Warning**: Will loop forever unless you have an exit mechanism.

---

## repeat (number) times

Repeats a specific number of times.

### Syntax
```applescript
repeat integer [times]
    [statement]...
end [repeat]
```

### Example
```applescript
on raiseToTheNth(x, power)
    set returnVal to x
    repeat power - 1 times
        set returnVal to returnVal * x
    end repeat
    return returnVal
end raiseToTheNth
```

If integer < 1, body is not executed.

---

## repeat until

Repeats until a condition is true. Tests **before** executing.

### Syntax
```applescript
repeat until boolean
    [statement]...
end [repeat]
```

### Example
```applescript
set userDone to false
repeat until userDone
    set userDone to enterDataRecord()
end repeat
```

If condition is true on entry, body never executes.

---

## repeat while

Repeats while a condition is true. Tests **before** executing.

### Syntax
```applescript
repeat while boolean
    [statement]...
end [repeat]
```

### Example
```applescript
set x to 0
repeat while x < 10
    set x to x + 1
end repeat
```

---

## repeat with loopVariable (from startValue to stopValue)

Iterates from start to stop, incrementing by 1 (or step value).

### Syntax
```applescript
repeat with loopVariable from startValue to stopValue [by stepValue]
    [statement]...
end [repeat]
```

### Example
```applescript
repeat with i from 1 to 10
    log i
end repeat

repeat with i from 10 to 1 by -1
    log i
end repeat
```

---

## repeat with loopVariable (in list)

Iterates over items in a list.

### Syntax
```applescript
repeat with loopVariable in list
    [statement]...
end [repeat]
```

### Example
```applescript
set wordList to words in "Where is the hammer?"
repeat with currentWord in wordList
    log currentWord
    if contents of currentWord is equal to "hammer" then
        display dialog "I found the hammer!"
    end if
end repeat
```

**Important**: `currentWord` is a **reference** to the list item. Use `contents of currentWord` to get the actual value for comparison.

---

## exit

Terminates a repeat loop.

### Syntax
```applescript
exit [repeat]
```

### Example
```applescript
repeat
    if doneFlag then exit repeat
end repeat
```

Only valid inside a `repeat` statement.

---

## tell

Sends commands to a target object (usually an application).

### Syntax (simple)
```applescript
tell application "Finder" to empty trash
```

### Syntax (block)
```applescript
tell application "Finder"
    [statement]...
end [tell]
```

### Examples
```applescript
tell application "Finder"
    set savedName to name of front window
    close window savedName
end tell

-- Nested
tell application "TextEdit"
    tell front document
        set word 1 to "Hello"
    end tell
end tell

-- Tell a script object
tell John to sayHello to "Herb"
```

---

## try

Error handling block.

### Syntax
```applescript
try
    [statement]...
on error [errorMessage] [number errorNumber] [partial result resultList] [from offendingObject] [to expectedType]
    [statement]...
end [try]
```

### Examples
```applescript
-- Basic try
try
    set x to word 5 of "one two three"
on error
    set x to "default"
end try

-- With error info
try
    set x to word 5 of "one two three"
on error eStr number eNum
    display dialog "Error " & eNum & ": " & eStr
end try

-- Full error info
try
    someCommand()
on error eStr number eNum partial result rList from badObj to expectedType
    -- handle error
    -- optionally resignal:
    error eStr number eNum partial result rList from badObj to expectedType
end try

-- Simple error handler (no parameters)
try
    riskyStatement()
on error
    -- just handle, ignore error details
end try
```

---

## return

Exits a handler and optionally returns a value.

### Syntax
```applescript
return [expression]
```

### Examples
```applescript
on factorial(x)
    if x > 0 then
        return x * factorial(x - 1)
    else
        return 1
    end if
end factorial

-- Return without value (just exits)
return

-- If no return, value of last statement is returned
on implicit()
    42  -- this value is returned
end implicit
```

---

## continue

Invokes the handler with the same name in the parent object.

### Syntax
```applescript
continue handlerName [parameterList]
```

### Example
```applescript
-- Override beep, but allow passing through
on beep numTimes
    set x to display dialog "Start beeping?" buttons {"Yes", "No"}
    if button returned of x is "Yes" then
        continue beep numTimes  -- Let AppleScript handle the actual beep
    end if
end beep

beep 3  -- invokes local handler, shows dialog, then beeps
```

---

## with timeout

Sets a timeout for application commands.

### Syntax
```applescript
with timeout of integer [seconds]
    [statement]...
end [timeout]
```

### Example
```applescript
with timeout of 30 seconds
    tell application "Finder" to empty trash
end timeout

-- To prevent timeout entirely
with timeout of 0 seconds
    -- never times out (waits forever)
end timeout
```

---

## with transaction

Groups commands in a transaction (for applications that support it).

### Syntax
```applescript
with transaction
    [statement]...
end [transaction]
```

---

## use (OS X 10.10+)

Imports a script library, framework, or scripting addition.

### Syntax
```applescript
use application "AppName" -- import commands
use scripting additions    -- import Standard Additions explicitly
use framework "Framework"  -- import Objective-C framework
use script "LibName" version "1.0"  -- import script library with version
```

### Example
```applescript
use application "Mail"
use framework "Foundation"
use scripting additions

-- Now Mail's commands and Foundation classes are available
extract address from "John Doe <jdoe@example.com>"
```