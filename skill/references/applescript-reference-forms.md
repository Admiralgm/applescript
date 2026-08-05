# AppleScript Reference Forms

Complete reference forms from the AppleScript Language Guide. A reference form specifies the syntax for identifying an object or group of objects in a container.

## Index

Specifies an object by its position number in a container.

### Syntax
```applescript
class index
```

`index` is an integer. Can use ordinal names: `first`, `second`, `third`, ... `tenth`, `last`, `middle`, `front`, `back`, `beginning`, `end`.

### Examples
```applescript
item 1 of myList              -- first item
item 3 of {"soup", 2, "nuts"}  -- "nuts" (integer 2)
item -1 of myList              -- last item (negative counts from end)
word 2 of "hello world"       -- "world"
paragraph 1 of document 1     -- first paragraph

-- Ordinal names
first item of myList
last item of myList
middle item of myList

-- By class
integer 1 of {"oatmeal", 42, "new"}  -- 42 (first integer)
```

---

## Name

Specifies an object by its name.

### Syntax
```applescript
class named "name"
-- or simply:
class "name"
```

### Examples
```applescript
folder "Applications" of startup disk
document "Report.rtf" of application "TextEdit"
window "Main" of application "Finder"
folder "Documents" of home
```

---

## ID

Specifies an object by its unique ID.

### Syntax
```applescript
class id idValue
```

### Examples
```applescript
window id 283 of application "TextEdit"
file id "com.apple.TextEdit"  -- by bundle ID
```

---

## Every

Specifies every object of a class in a container.

### Syntax
```applescript
every class
-- or plural:
pluralClass
```

### Value
Returns a list of all matching objects. Empty list `{}` if none.

### Examples
```applescript
every word of "That's all, folks"  -- {"That's", "all", "folks"}
words of "That's all, folks"       -- same (plural form)
every item of folder "Users" of startup disk
items of folder "Users" of startup disk  -- same (plural)

-- Property of every object returns a list
name of every window of application "Finder"  -- list of names
```

---

## Range

Specifies a range of objects.

### Syntax
```applescript
class start [index] thru end [index]
class start [index] through end [index]
```

Boundary specifiers: `beginning`, `end`, `before`, `after`, or index numbers.

### Examples
```applescript
words 2 thru 5 of "one two three four five six"  -- {"two", "three", "four", "five"}
items 1 through 3 of myList
paragraphs 1 thru 5 of front document

-- Insertion points (for commands like duplicate/move)
before paragraph 4      -- insertion point before paragraph 4
after word 3            -- insertion point after word 3
beginning of document 1 -- insertion at beginning
end of document 1       -- insertion at end
```

---

## Filter (whose)

Specifies objects matching a Boolean condition. **Application objects only** — cannot filter AppleScript `list`, `record`, or `text`.

Also known as a "whose clause." Synonyms: `whose`, `where`, `that`.

### Syntax
```applescript
objectSpecifier (whose | where) booleanTest
```

### Value
Returns a list of matching objects. Empty list `{}` if none match.

### Examples
```applescript
-- Windows not named "Old Report"
every window whose name is not "Old Report.rtf"

-- Files with specific condition
every file whose name starts with "temp" and size > 1000

-- Zoomed windows
every window whose zoomed is true

-- Abbreviated
windows of application "TextEdit" whose name is not "Old Report.rtf"
```

### Discussion
- A `whose` clause is often the fastest way to filter
- Can be replaced by a `repeat` loop, but filter is usually more efficient
- To specify a container after a filter, enclose in parentheses:
  ```applescript
  (files whose file type is not "APPL") in folder "HD:SomeFolder:"
  ```
- Use `it` within the Boolean test to refer to the current element being tested

---

## Arbitrary

Specifies an arbitrary (random) object in a container.

### Syntax
```applescript
some class
```

### Examples
```applescript
some word of document 1  -- any word from the first document
some signature of application "Mail"  -- random signature
some item of myList  -- random item
```

Not useful for systematic processing — use `repeat` for that.

---

## Relative

Specifies a position relative to another object. Used for insertion points.

### Syntax
```applescript
before class
after class
in front of class    -- synonym for before
in back of class      -- synonym for after
behind class         -- synonym for after
```

### Examples
```applescript
-- Insertion points
before paragraph 4
after word 3
in front of document 1
end of document 1

-- Used with duplicate/move commands
tell front document of application "TextEdit"
    duplicate paragraph 1 to before paragraph 4
end tell
```

---

## Middle

Specifies the middle element of a container.

### Syntax
```applescript
middle class
```

### Example
```applescript
middle item of {1, 2, 3, 4, 5}  -- 3
middle word of "one two three four five"  -- "three"
```

---

## All Reference Forms Summary

| Form | Syntax | Purpose |
|------|--------|---------|
| Index | `class N` | By position number |
| Name | `class "name"` | By name |
| ID | `class id value` | By unique ID |
| Every | `every class` / `pluralClass` | All objects |
| Range | `class N thru M` | Range of objects |
| Filter | `class whose boolean` | Matching condition |
| Arbitrary | `some class` | Random object |
| Relative | `before`/`after`/`beginning`/`end` | Insertion point |
| Middle | `middle class` | Center element |