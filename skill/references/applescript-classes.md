# AppleScript Classes Reference

Complete class reference extracted from the AppleScript Language Guide.

## alias

A persistent reference to an existing file, folder, or volume in the file system.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `alias` |
| `POSIX path` | read only | `text` | POSIX-style path |

### Coercions Supported
- To `text`
- To single-item `list`

### Examples
```applescript
set zApp to choose application as alias
class of zApp          -- alias
zApp as text           -- "Leopard:System:Library:CoreServices:Finder.app:"
zApp as list           -- {alias "..."}
POSIX path of zApp     -- "/System/Library/CoreServices/Finder.app/"
```

### Special Considerations
- Can only create an alias to a file/folder that **already exists**
- AppleScript 2.0 resolves aliases at run time (not compile time)

---

## application

An application on a local machine or an available server.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `application` |
| `frontmost` | read only | `boolean` | Is application frontmost? |
| `id` | read only | `text` | Bundle identifier or four-char signature code |
| `name` | read only | `text` | Application name |
| `running` | read only | `boolean` | Is application running? (AppleScript 2.0+) |
| `version` | read only | `text` | Application version |

### Coercions
- To single-item `list`

### Examples
```applescript
-- Check if running without launching
if application "iTunes" is running then
    tell application "iTunes" to pause
end if

-- Specify by bundle id
application id "com.apple.TextEdit"

-- Specify by signature
application id "ttxt"

-- Specify by path
application "/Applications/TextEdit.app"
```

---

## boolean

A logical truth value (`true` or `false`).

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `boolean` |

### Operators
`and`, `or`, `not`, `&`, `=`, `≠`

### Coercions
- To `integer` (true=1, false=0)
- To single-item `list`
- To `text`

### Examples
```applescript
true
false
paragraphCount > 2
true & false  -- {true, false}
```

---

## class

Specifies the class of an object or value.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `class` |

### Operators
`&`, `=`, `≠`, `as`

### Coercions
- To single-item `list`
- To `text`

### Examples
```applescript
class of text       -- class
class of integer    -- class
class of true        -- boolean
class of "Some text" -- text
class of {1, 2, "hello"} -- list
"1.5" as real        -- 1.5 (coercion using `as`)
```

---

## constant

A word with a predefined value. Constants are defined by applications and AppleScript, not by scripts.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `constant` |

### Operators
`&`, `=`, `≠`, `as`

### Coercions
- To single-item `list`
- To `text`

### Examples
```applescript
considering punctuation but ignoring hyphens and white space
    "bet-the farm," = "BetTheFarm,"  -- true
end considering
class of hyphens  -- constant
```

---

## date

Specifies the day of the week, date (month, day, year), and time (hours, minutes, seconds).

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `date` |
| `day` | read/write | `integer` | Day of the month |
| `weekday` | read only | `constant` | Monday through Sunday |
| `month` | read/write | `constant` | January through December |
| `year` | read/write | `integer` | Year (e.g., 2004) |
| `time` | read/write | `integer` | Seconds since midnight |
| `date string` | read only | `text` | Date portion (e.g., "Friday, November 9, 2007") |
| `time string` | read only | `text` | Time portion (e.g., "3:20:24 PM") |

### Operators
`&`, `+`, `–`, `=`, `≠`, `>`, `≥`, `<`, `≤`, `comes before`, `comes after`, `as`

Date arithmetic uses time differences in seconds:
```applescript
date + timeDifference  -- result: date
date - date            -- result: timeDifference
date - timeDifference  -- result: date
```

Time constants:
- `minutes` = 60
- `hours` = 60 * minutes = 3600
- `days` = 24 * hours = 86400
- `weeks` = 7 * days = 604800

### Coercions
- To single-item `list`
- To `text`

### Examples
```applescript
set theDate to current date
weekday of theDate    -- Friday
day of theDate         -- 9
month of theDate       -- November
year of theDate        -- 2007
time of theDate        -- 43118
date string of theDate -- "Friday, November 9, 2007"
time string of theDate -- "11:58:38 AM"

-- Date arithmetic
set futureDate to current date + 4 * days + 3 * hours + 2 * minutes
-- Date from string (format depends on System Preferences)
set myDate to date "3/4/2008"
set myDate to date "Nov 19, 2007 3:00 PM"

-- Specify time relative to date
date "2:30 am" of date "Jan 1, 2008"
date "Nov 19, 2007" relative to date "3PM"
date "1:30 pm" in date "April 1, 2008"
```

---

## file

A reference to a file, folder, or volume. Same as `alias` but can refer to non-existent items.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `file` |
| `POSIX path` | read only | `text` | POSIX-style path |

### Coercions
- To `text`
- To single-item `list`

### Examples
```applescript
set fp to open for access file "Leopard:Users:myUser:NewFile"
close access fp

-- POSIX file (pseudo-class, evaluates to file object)
set notesFile to POSIX file "/Users/myUser/Feb_Notes.rtf"
```

---

## integer

A number without a fractional part.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `integer` |

### Operators
`+`, `-`, `*`, `÷` (or `/`), `div`, `mod`, `^`, `=`, `≠`, `>`, `≥`, `<`, `≤`

### Limits
- Maximum: ±536870911 (= ±(2^29 - 1))
- Minimum: -536870912 (= -2^29) — only as result of expression, not literal
- Larger integers silently converted to `real`

### Coercions
- To single-item `list`
- To `real`
- To `text`
- To `number` (no change)

### Examples
```applescript
1
set myResult to 3 - 2  -- -1
1000
7 div 2  -- 3 (integer division)
7 mod 2  -- 1 (remainder)
```

---

## list

An ordered collection of values (items). Each item can be any class.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `list` |
| `length` | read only | `integer` | Number of items |
| `rest` | read only | `list` | All items except first |
| `reverse` | read only | `list` | Items in reverse order |

### Elements
- `item` — values contained in the list

### Operators
`&`, `=`, `≠`, `starts with`, `ends with`, `contains`, `is contained by`

### Coercions
- Single-item list → any class the item can be coerced to
- Multi-item list → `text` (if all items can be coerced to text, uses `text item delimiters`)

### Examples
```applescript
{"it's", 2, true}
{ "it" & "'s", 1 + 1, 4 > 3 }  -- same value

class of {"this", "is", "a", "list"}  -- list
count {"a", "b", "c", 1, 2, 3}        -- 6
length of {"a", "b", "c", 1, 2, 3}    -- 6

item 2 of {"soup", 2, "nuts"}  -- 2
items 2 thru 4 of myList
first item of myList
last item of myList
rest of myList
reverse of myList

{1, 2} & {3, 4}  -- {1, 2, 3, 4}
{"This"} & {"and", "that"}  -- {"This", "and", "that"}
{{1, 2}} & {{3, 4}}  -- {{1, 2}, {3, 4}} (list of lists)

{5, "George", 11.43, "Bill"} as text  -- "5George11.43Bill"
```

---

## number

A synonym for `integer` or `real`. Identifying a value as `number` doesn't change its class.

### Coercions
- To `integer` (rounds fractional part)
- To `real`
- To single-item `list`
- To `text`

---

## real

A floating-point number.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `real` |

### Operators
`+`, `-`, `*`, `÷` (or `/`), `div`, `mod`, `^`, `=`, `≠`, `>`, `≥`, `<`, `≤`

### Coercions
- To `integer` (fractional part rounded)
- To single-item `list`
- To `text`
- To `number` (no change)

---

## record

An unordered collection of labeled properties.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `record` |

### Operators
`&` (concatenation), `=`, `≠`, `contains`, `is contained by`

### Coercions
- To `list` (all labels are lost, cannot coerce back to record)

### Examples
```applescript
{product:"pen", price:2.34}
{name:"Matt", mileage:"8000"} & {name:"Steve", framesize:58}
-- result: {name:"Matt", mileage:"8000", frameSize:58}

{name:"Matt", mileage:"8000", description:"fast"} contains {description:"fast", name:"Matt"}
-- true (all properties in right record are in left record)
```

---

## reference

An object that wraps an object specifier. Created with `a reference to` (or `a ref to`, `ref to`, `ref`).

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `reference` |
| `contents` | read/write | any | The value of the referenced object |

### Examples
```applescript
set itemRef to a reference to item 3 of {1, "hello", 755, 99}
-- itemRef is a reference (object specifier)
set newTotal to itemRef + 45  -- 800 (auto-resolves)
contents of itemRef           -- 755 (explicit resolve)

-- References track changes
tell application "iTunes"
    set trackRef to a reference to current track
    -- trackRef will refer to new track when current track changes
end tell
```

---

## script

A script object — can contain properties, handlers, and nested script objects.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `script` |
| `name` | read only | `text` | Library name (for script libraries) |
| `id` | read only | `text` | Library bundle ID |
| `version` | read only | `text` | Library version |
| `parent` | read/write | `script` | Parent script object (for inheritance) |

### Elements
- Can contain `property` definitions, `handler` definitions, nested `script` objects

### Examples
```applescript
script John
    property HowManyTimes : 0
    to sayHello to someone
        set HowManyTimes to HowManyTimes + 1
        return "Hello " & someone
    end sayHello
end script

tell John to sayHello to "Herb"  -- "Hello Herb"
get HowManyTimes of John          -- 1
```

---

## text

A Unicode string. AppleScript 2.0+ uses Unicode throughout.

### Properties
| Property | Access | Class | Description |
|----------|--------|-------|-------------|
| `class` | read only | `class` | Always `text` |
| `id` | read/write | `list` of `integer` | Unicode code point(s) |
| `length` | read only | `integer` | Number of characters |
| `quoted form` | read only | `text` | Shell-escaped version |

### Elements
- `character` — individual Unicode characters
- `word` — whitespace-delimited words
- `paragraph` — lines (delimited by return/linefeed)

### Special String Characters (Constants)
| Constant | Character |
|----------|----------|
| `space` | " " (space) |
| `tab` | "\t" (tab) |
| `return` | "\r" (carriage return) |
| `linefeed` | "\n" (line feed) |
| `quote` | "\"" (double quote) |

### Operators
`&`, `=`, `≠`, `>`, `≥`, `<`, `≤`, `starts with`, `ends with`, `contains`, `is contained by`, `comes before`, `comes after`, `as`

### Coercions
- To `integer` (only if text represents a number)
- To `real` (only if text represents a number)
- To single-item `list`

### Examples
```applescript
"Hello World"
length of "Hello"           -- 5
words of "Hello World Foo"  -- {"Hello", "World", "Foo"}
characters of "ABC"         -- {"A", "B", "C"}
paragraphs of "Line1
Line2"                      -- {"Line1", "Line2"}

-- id property (Unicode code points)
id of "A"      -- 65
id of "Ω"      -- 937
character id 65 -- "A"

-- quoted form (for shell commands)
quoted form of "/path with spaces/file"
-- result: "'/path with spaces/file'" (shell-escaped)

-- Concatenation
"dump" & "truck"  -- "dumptruck"
"Route " & 66     -- "Route 66" (coerces right to text)
```

---

## Coercion Table (Default Coercions)

| From | To | Notes |
|------|-----|-------|
| `alias` | `list` (single-item), `text` | |
| `application` | `list` (single-item) | Also an app class |
| `boolean` | `integer`, `list` (single-item), `text` | |
| `class` | `list` (single-item), `text` | |
| `constant` | `list` (single-item), `text` | |
| `date` | `list` (single-item), `text` | |
| `file` | `list` (single-item), `text` | POSIX file = file |
| `integer` | `list` (single-item), `real`, `text` | To `number` = no change |
| `list` (single-item) | any class the item can be coerced to | |
| `list` (multi-item) | `text` (if all items coercible to text) | Uses text item delimiters |
| `number` | `integer`, `list` (single-item), `real`, `text` | |
| `real` | `integer` (rounded), `list` (single-item) | To `number` = no change |
| `record` | `list` | Labels lost, cannot reverse |
| `reference` | any class the referenced object can be coerced to | |
| `script` | `list` (single-item) | |
| `text` | `integer`, `list` (single-item), `real` | Only if text represents a number |
| `unit types` | `integer`, `list` (single-item), `real`, `text` | Between same-category types |