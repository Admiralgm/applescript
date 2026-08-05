# AppleScript Operators Reference

Complete operator reference from the AppleScript Language Guide.

## Operator Summary

### Logical Operators

#### `and`
Logical conjunction. Result is `true` only if both operands are `true`. Short-circuits (if left is `false`, right is not evaluated).
- Operands: `boolean`
- Result: `boolean`

```applescript
(2 > 1) and (4 > 3)  -- true
true and false        -- false
```

#### `or`
Logical disjunction. Result is `true` if either operand is `true`. Short-circuits (if left is `true`, right is not evaluated).
- Operands: `boolean`
- Result: `boolean`

```applescript
(theString = "Yes") or (today = "Tuesday")
true or false  -- true
```

#### `not`
Logical negation. Unary operator.
- Operand: `boolean`
- Result: `boolean`

```applescript
not true   -- false
not false  -- true
not not not true  -- false (evaluated as not(not(not true)))
```

---

### Concatenation: `&`

Joins two values. Behavior depends on left-hand operand type:

#### text
```applescript
"dump" & "truck"          -- "dumptruck"
"Route " & 66             -- "Route 66" (coerces 66 to text)
item 1 of {"This"} & {"and", "that"}  -- "Thisandthat"
```

If left is `text`, right is coerced to text. If left is not text, result is a list.

#### record
```applescript
{name:"Matt", mileage:"8000"} & {name:"Steve", framesize:58}
-- result: {name:"Matt", mileage:"8000", frameSize:58}
```
If both records have same property, left-hand value wins.

#### Other classes (produces list)
```applescript
1 & 2                    -- {1, 2}
{"this"} & "hello"       -- {"this", "hello"}
{"this"} & {a:1, b:2}    -- {"this", 1, 2}
{1, 2} & {3, 4}          -- {1, 2, 3, 4}
{{1, 2}} & {{3, 4}}      -- {{1, 2}, {3, 4}} (list of lists)
true & false             -- {true, false}
```

---

### `a reference to`

Creates a reference object (wraps an object specifier). Abbreviations: `a ref to`, `ref to`, `ref`.

```applescript
tell app "Finder" to set diskRef to a ref to startup disk
set itemRef to a reference to item 3 of {1, "hello", 755, 99}
set newTotal to itemRef + 45  -- 800 (auto-resolves)
contents of itemRef           -- 755 (explicit resolve)
```

References track changes to the specified object (like a pointer).

---

### `as` (Coercion)

Converts a value to another class.

```applescript
2 as text               -- "2"
"1.5" as real           -- 1.5
42 as list              -- {42}
{1, 2, 3} as text       -- "123"

-- List of classes (10.10+): tries each in order
x as {integer, text}    -- tries integer first, then text
1.5 as {integer, text}  -- 2 (integer coercion succeeds)
1.5 as {text, integer}  -- "1.5" (text coercion first)
```

---

### Containment: `contains`, `is contained by`

#### list
```applescript
{"this", "is", 2, "cool"} contains {"is", 2}    -- true (sublist, same order)
{"this", "is", 2, "cool"} contains {2, "is"}    -- false (wrong order)
{"a", "b", "c"} contains "b"                    -- true (single value = 1-item list)
{"this", "is", {2}, "cool"} contains 2          -- false (nested list doesn't match)
```

#### record
```applescript
{name:"Matt", mileage:"8000", description:"fast"} contains {description:"fast", name:"Matt"}
-- true (order doesn't matter)
```

#### text
```applescript
"operand" contains "era"    -- true (substring)
"operand" contains "dna"    -- false
"Hello" is contained by "Hello World"  -- true
```

---

### Comparison: `starts with`, `ends with`

```applescript
"Hello" starts with "Hel"    -- true
"World" ends with "rld"     -- true
{1, 2, 3} starts with {1, 2}  -- true
{1, 2, 3} ends with {2, 3}    -- true
```

---

### Equality: `=`, `≠`

Also: `is equal to`, `is not equal to`, `equals`, `does not equal`.

```applescript
3 = 3          -- true
3 ≠ 3          -- false
"hello" = "Hello"  -- true (case ignored by default)
considering case
    "hello" = "Hello"  -- false
end considering
```

Associativity: **None** (cannot chain: `3 = 3 = 3` is illegal).

---

### Comparison: `>`, `≥`, `<`, `≤`

Also: `is greater than`, `is greater than or equal to`, `is less than`, `is less than or equal to`, `comes before`, `comes after`.

```applescript
3 > 2          -- true
3 ≥ 3          -- true (also: >=, is greater than or equal to)
3 < 4          -- true
3 ≤ 3          -- true (also: <=, is less than or equal to)
date "1/1/2020" comes before date "1/1/2021"  -- true
```

For dates: later time is "greater" than earlier time.

Associativity: **None** (cannot chain comparisons).

---

### Arithmetic: `+`, `-`, `*`, `/`, `div`, `mod`, `^`

```applescript
3 + 7       -- 10
3 - 7       -- -4
3 * 7       -- 21
7 / 2       -- 3.5 (always returns real)
7 div 2     -- 3 (integer division, truncates toward zero)
-7 div 2    -- -3 (truncates toward zero, NOT floor)
7 mod 2     -- 1 (remainder, sign follows dividend)
-7 mod 2    -- -1
3 ^ 2       -- 9.0 (exponentiation, returns real)
-7          -- -7 (unary minus)
```

`div` vs `/`: `div` returns integer (truncated), `/` always returns real.

---

## Operator Precedence (highest to lowest)

| Order | Operators | Associativity | Type |
|-------|-----------|---------------|------|
| 1 | `( )` | Innermost to outermost | Grouping |
| 2 | `+` `-` (unary) | — | Sign |
| 3 | `^` | Right to left | Exponentiation |
| 4 | `*` `/` `div` `mod` | Left to right | Multiplication/Division |
| 5 | `+` `-` | Left to right | Addition/Subtraction |
| 6 | `&` | Left to right | Concatenation |
| 7 | `as` | Left to right | Coercion |
| 8 | `<` `≤` `>` `≥` | None | Comparison |
| 9 | `=` `≠` | None | Equality |
| 10 | `not` | Unary | Negation |
| 11 | `and` | Left to right | Logical AND |
| 12 | `or` | Left to right | Logical OR |

### Precedence Examples

```applescript
12 + 2 * 5        -- 22 (* before +)
(12 + 2) * 5      -- 70 (parentheses override)
3 ^ 2 ^ 3         -- 3^8 = 6561 (right-to-left for ^)
not not not true  -- false (unary, closest to operand first)
1 + 2 = 3         -- true (+ before =)
1 + 2 * 3 as text -- "7" (* before + before as)
```

### Unary operators of same precedence

Evaluated closest-to-operand first:
```applescript
not not not true  -- evaluated as: not(not(not true)) = not(not false) = not true = false
```

### Parentheses

Override precedence, innermost evaluated first:
```applescript
((1 + 2) * 3) + 4  -- 13
```