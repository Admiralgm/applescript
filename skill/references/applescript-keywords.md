# AppleScript Keywords (Reserved Words)

Complete list of AppleScript reserved words with descriptions.

**Do not reuse these as variable names or identifiers.**

## Complete Keyword List

| Keyword | Description |
|---------|-------------|
| `about` | Handler parameter label |
| `above` | Handler parameter label |
| `after` | Relative reference form; `comes after` / `does not come after` operator |
| `against` | Handler parameter label |
| `and` | Logical AND operator |
| `apart from` | Handler parameter label |
| `around` | Handler parameter label |
| `as` | Coercion operator |
| `aside from` | Handler parameter label |
| `at` | Handler parameter label |
| `back` | Index/Relative reference; `in back of` = `after`/`behind` |
| `before` | Relative reference form; `comes before` / `does not come before`; = `in front of` |
| `beginning` | Insertion location at beginning of container (Range reference form) |
| `behind` | = `after` / `in back of` |
| `below` | Handler parameter label |
| `beneath` | Handler parameter label |
| `beside` | Handler parameter label |
| `between` | Handler parameter label |
| `but` | Used in `considering`/`ignoring` statements |
| `by` | Binary containment operator; handler parameter label |
| `considering` | Control statement (text comparison / application responses) |
| `contain`, `contains` | Binary containment operator |
| `continue` | Invokes parent's handler (inheritance) |
| `copy` | AppleScript command (creates independent copy) |
| `div` | Integer division operator |
| `does` | Used with operators: `does not equal`, `does not come before`, `does not contain` |
| `eighth` | Index position |
| `else` | Used with `if` statement |
| `end` | Marks end of script, handler, or compound statement; insertion location at end of container |
| `equal`, `equals` | Binary comparison operator |
| `error` | Error signaling/handling statement |
| `every` | Every reference form |
| `exit` | Terminates `repeat` loop |
| `false` | Boolean literal |
| `fifth` | Index position |
| `first` | Index position (same as index 1) |
| `for` | Handler parameter label |
| `fourth` | Index position |
| `from` | Range reference form; handler parameter label |
| `front` | `in front of` = `before`; also index position |
| `get` | AppleScript command (retrieve value) |
| `given` | Special handler parameter label |
| `global` | Declares global variable scope |
| `if` | Conditional control statement |
| `ignoring` | Control statement (text comparison / application responses) |
| `in` | Object specifier construction; Relative reference form |
| `instead of` | Handler parameter label |
| `into` | `put into` (deprecated `copy` synonym); handler parameter label |
| `is` | Used with comparison operators (`is equal to`, `is not`, `is less than`, etc.) |
| `it` | Current target (`of it`) |
| `its` | = `of it` |
| `last` | Index position (last element) |
| `local` | Declares local variable scope |
| `me` | Current script (`of me`) |
| `middle` | Index position (middle element) |
| `mod` | Modulo/remainder operator |
| `my` | = `of me` |
| `ninth` | Index position |
| `not` | Logical negation operator |
| `of` | Object specifier construction; used with many terms |
| `on` | Handler definition keyword (`on handlerName`); handler parameter label |
| `onto` | Handler parameter label |
| `or` | Logical OR operator |
| `out of` | Handler parameter label |
| `over` | Handler parameter label |
| `prop`, `property` | Property definition (`prop` is abbreviation for `property`) |
| `put` | `put into` (deprecated `copy` synonym) |
| `ref`, `reference` | `ref` is abbreviation for `reference` |
| `repeat` | Loop control statement |
| `return` | Exits handler, optionally returns value |
| `returning` | **Deprecated** |
| `script` | Declares script object; class of script object |
| `second` | Index position |
| `set` | AppleScript command (assign value) |
| `seventh` | Index position |
| `since` | Handler parameter label |
| `sixth` | Index position |
| `some` | Arbitrary reference form (random object) |
| `tell` | Control statement (send commands to target) |
| `tenth` | Index position |
| `that` | = `whose` (filter reference form) |
| `the` | Syntactic no-op (makes statements look more like natural language) |
| `then` | Used with `if` statement |
| `third` | Index position |
| `through`, `thru` | Range reference form (`thru` is abbreviation for `through`) |
| `timeout` | `with timeout` control statement |
| `times` | Used with `repeat` statement |
| `to` | Used in `copy`/`set`; Range reference form; `a reference to`; `repeat with...to`; operator labels |
| `transaction` | `with transaction` control statement |
| `true` | Boolean literal |
| `try` | Error-handling statement |
| `until` | Used with `repeat until` |
| `use` | Requirement statement (import libraries/frameworks) |
| `where` | Filter reference form (= `whose`) |
| `while` | Used with `repeat while` |
| `whose` | Filter reference form (= `where`) |
| `with` | Boolean parameter = `true`; `with properties`; `with timeout`; `with transaction` |
| `without` | Boolean parameter = `false` |

## Handler Parameter Labels (AppleScript-Defined)

These labels can be used in handler definitions without the special `given` keyword:

```
about  above  against  apart from  around  aside from  at  below  beneath
beside  between  by  for  from  instead of  into  on  onto  out of  over
since  thru (through)  under
```

User-defined labels require the `given` keyword:
```applescript
to findNumbers of numberList above minLimit given rounding:roundBoolean
```