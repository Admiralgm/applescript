# AppleScript Error Numbers and Messages

Common error numbers and their meanings. Use these in `try/on error` handlers.

## Common Error Numbers

| Number | Constant | Meaning |
|--------|----------|---------|
| -128 | `User canceled` | User clicked Cancel in dialog/choose command |
| -2700 | `Unknown error` | Default error number for `error` with no number |
| -1700 | `Can't make ... into type ...` | Coercion failed |
| -1701 | `Can't make ... into type ...` | Coercion failed (variant) |
| -1728 | `Can't find object` | Object specifier doesn't resolve to existing object |
| -2750 | `Can't find variable` | Variable not defined |
| -2751 | `Can't make ... into type ...` | Coercion error (variant) |
| -2753 | `Can't make ... into type ...` | Coercion error (variant) |
| -2754 | `Handler not defined` | Handler/command not found |
| -2755 | `Parameter not specified` | Missing required parameter |
| -2756 | `No result was specified` | Handler didn't return expected result |
| -30720 | `Invalid date` | Date string couldn't be parsed |
| -10000 | `AppleEvent handler failed` | Generic application command error |
| -10001 | `Invalid parameter` | Bad parameter value |
| -10002 | `Wrong parameter type` | Parameter class mismatch |
| -10003 | `Can't find object` | Object not found (variant) |
| -10004 | `Handler not defined` | Command not supported by target |
| -10005 | `Can't get object` | Object accessor failed |
| -10006 | `Can't set object` | Object setter failed |
| -10010 | `Handler not defined` | Message not understood |
| -10011 | `Internal error` | Application internal error |
| -10012 | `Invalid key form` | Key form not supported |
| -10013 | `Wrong number of parameters` | Too many/few parameters |
| -10014 | `Handler not defined` | Event handler not found |
| -10023 | `Can't get object` | Reference not valid |

## Handling User Cancel (Error -128)

This is the most common error to handle. Commands that signal -128:
- `display dialog` (when user clicks Cancel)
- `choose file`
- `choose folder`
- `choose file name`
- `choose application`
- `choose URL`
- `choose color`
- `choose remote application`

Exception: `choose from list` returns `false` (not error -128) when user cancels.

### Pattern: Handle Cancel Silently
```applescript
try
    set userChoice to choose file with prompt "Select:"
on error number -128
    return  -- exit silently
end try
-- Continue with userChoice
```

### Pattern: Handle Cancel with Message
```applescript
try
    set userChoice to choose file with prompt "Select:"
on error eStr number eNum
    if eNum is -128 then
        display dialog "You canceled. Goodbye."
        return
    else
        -- handle other errors
        display dialog "Error " & eNum & ": " & eStr
    end if
end try
```

## Signaling Custom Errors

```applescript
-- Custom error with message and number
error "File not found: " & filePath number 500

-- Error with all info
error "Type mismatch" number 501 partial result {someValue} from badObject to expectedClass

-- Re-raise caught error
try
    riskyCommand()
on error eStr number eNum
    -- do something, then resignal
    error eStr number eNum
end try
```

**Guidelines for custom error numbers:**
- Use positive numbers from 500 to 10,000
- Avoid numbers that conflict with AppleScript/macOS/Apple Event Manager
- Negative numbers are generally reserved by Apple

## Error Statement Parameters

```applescript
error [errorMessage] [number errorNumber] [partial result resultList] [from offendingObject] [to expectedType]
```

| Parameter | Description | Default |
|-----------|-------------|---------|
| `errorMessage` | Text describing error | `""` (empty) |
| `errorNumber` | Integer error code | -2700 (unknown) |
| `partial result` | List of partial results | (none) |
| `from` | Object that caused error | (none) |
| `to` | Expected class (for coercion errors) | (none) |

## Catching Specific Errors

```applescript
try
    someRiskyOperation()
on error eStr number eNum
    -- Handle specific error numbers
    if eNum is -128 then
        return  -- user canceled
    else if eNum is -1700 then
        -- coercion failed
        display dialog "Type conversion failed: " & eStr
    else if eNum is -1728 then
        -- object not found
        display dialog "Item not found: " & eStr
    else
        -- unknown error — resignal
        error eStr number eNum
    end if
end try
```

## Working with Errors — Detailed Examples

### Example 1: File Access with Cleanup
```applescript
set fp to ""
try
    set fp to open for access POSIX file "/tmp/data.txt" with write permission
    set eof fp to 0
    write "Hello World" to fp
on error eStr number eNum
    display dialog "Error: " & eStr
end try
-- Always close, even on error
if fp is not "" then close access fp
```

### Example 2: Nested Error Handling
```applescript
try
    try
        set dataFile to open for access POSIX file "/tmp/data.txt"
        set fileData to read dataFile
    on error innerErr number innerNum
        -- Inner handler: log and resignal
        log "Inner error: " & innerErr
        error innerErr number innerNum
    end try
on error outerErr number outerNum
    -- Outer handler: display
    display dialog "Failed: " & outerErr
end try
```

### Example 3: Custom Error with Recovery
```applescript
on processFile(filePath)
    try
        if filePath is "" then
            error "Empty file path" number 500
        end if
        set fileData to read POSIX file filePath
        return fileData
    on error eStr number eNum
        if eNum is 500 then
            -- Our custom error — try with default path
            return processFile("/tmp/default.txt")
        else
            -- Unknown error — resignal
            error eStr number eNum
        end if
    end try
end processFile
```