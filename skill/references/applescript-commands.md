# AppleScript Commands Reference

Complete command reference from the AppleScript Language Guide. These commands are available to any script — either built into AppleScript or provided by Standard Additions.

## AppleScript Suite

### activate

Brings an application to the front, opens it if on local machine and not running.

```applescript
activate application "TextEdit"
tell application "TextEdit" to activate
```

### log

Displays a value in the Event Log (Script Editor only).

```applescript
log "Debug message: " & x
log currentWord
```

---

## Clipboard Commands

### clipboard info

Returns information about clipboard contents.

```applescript
clipboard info                         -- all types
clipboard info for Unicode text        -- specific type
-- Returns: list of {class, size} for each data type
```

### set the clipboard to

Places data on the clipboard.

```applescript
set the clipboard to "Hello World"
set the clipboard to (read POSIX file "/path/to/image.png" as «class PNGf»)
```

### the clipboard

Returns clipboard contents.

```applescript
set clipContent to the clipboard as text
```

---

## File Commands

### info for

Returns information about a file or folder.

```applescript
info for alias "HD:Users:file.txt"
-- Returns record: {name, size, type, creator, file type, ...}
```

### list disks

Returns list of mounted volumes. **Deprecated** — use System Events.

```applescript
-- Deprecated:
list disks
-- Preferred:
tell application "System Events" to get name of every disk
```

### list folder

Returns contents of a folder. **Deprecated** — use System Events.

```applescript
-- Deprecated:
list folder "HD:Users:"
-- Preferred:
tell application "System Events" to get name of every disk item of folder "/Users"
```

### mount volume

Mounts an AppleShare volume.

```applescript
mount volume "afp://server/sharepoint"
mount volume "smb://server/share" on server "server" as user name "user" with password "pwd"
```

### path to (application)

Returns full path to a specified application.

```applescript
path to application "TextEdit"
-- result: alias "HD:Applications:TextEdit.app:"
```

### path to (folder)

Returns full path to a specified special folder.

```applescript
path to desktop folder
path to documents folder
path to applications folder
path to home folder
path to downloads folder
path to pictures folder
path to music folder
path to movies folder
path to library folder
path to system folder
path to startup disk
path to temporary items folder
path to preferences folder (from user domain)
```

### path to resource

Returns path to a specified resource.

```applescript
path to resource "Preferences.nib" in directory "Scripts"
```

---

## File Read/Write Suite

### close access

Closes a file opened with `open for access`.

```applescript
close access fp  -- fp is file descriptor from open for access
```

**Always close files, even on error:**
```applescript
set fp to open for access POSIX file "/tmp/data.txt"
try
    -- read/write operations
on error
    close access fp
end try
close access fp
```

### get eof

Returns length of file in bytes.

```applescript
get eof fp
get eof POSIX file "/tmp/data.txt"
```

### open for access

Opens a file for reading/writing. Returns a file descriptor.

```applescript
-- Read only (default)
set fp to open for access POSIX file "/tmp/input.txt"

-- Write permission
set fp to open for access POSIX file "/tmp/output.txt" with write permission
```

### read

Reads data from a file.

```applescript
-- Read entire file
set content to read POSIX file "/tmp/file.txt"

-- Read from offset
set content to read POSIX file "/tmp/file.txt" from 10

-- Read specific number of bytes
set content to read POSIX file "/tmp/file.txt" from 1 to 100

-- Read until delimiter
set content to read POSIX file "/tmp/file.txt" until return

-- Read with encoding
set content to read POSIX file "/tmp/file.txt" as «class utf8»
```

### write

Writes data to a file opened with `open for access`.

```applescript
write "Hello World" to fp
write myText to fp starting at eof  -- append
write myData to fp as «class utf8»
```

### set eof

Sets the length of a file (truncates or extends).

```applescript
set eof fp to 0  -- truncate file to empty
set eof fp to 100  -- set file to exactly 100 bytes
```

---

## User Interaction Commands

### beep

Plays the system alert sound.

```applescript
beep       -- one beep
beep 3     -- three beeps
```

### choose application

Lets user choose an application.

```applescript
set appChoice to choose application with prompt "Choose a browser:"
choose application as alias
choose application with multiple selections allowed
```

### choose file

Lets user choose a file.

```applescript
set aFile to choose file with prompt "Select:" of type {"public.rtf"} invisibles false
choose file of type "public.image" with prompt "Image:" default location (path to pictures folder)
choose file with multiple selections allowed
```

Parameters:
- `with prompt` — prompt text
- `of type` — list of UTIs (e.g., `{"public.html"}`, `"public.image"`)
- `default location` — alias for starting folder
- `invisibles` — show invisible files (default true, use `false`)
- `multiple selections allowed` — boolean
- `showing package contents` — boolean

Returns: alias (or list of aliases if multiple). Signals error -128 on cancel.

### choose file name

Lets user specify a new filename and location. Does not create the file.

```applescript
set theFile to choose file name with prompt "Save as:" default name "Report.rtf" default location (path to desktop folder)
```

Returns: `file` object. Signals error -128 on cancel.

### choose folder

Lets user choose a folder.

```applescript
set aFolder to choose folder with prompt "Select a folder:"
choose folder with multiple selections allowed
choose folder invisibles false
```

Returns: alias. Signals error -128 on cancel.

### choose from list

Lets user choose items from a list.

```applescript
set choice to choose from list {"Apple", "Banana", "Cherry"} with title "Fruit" with prompt "Pick one:" default items {"Apple"} OK button name "Select" multiple selections allowed true
```

Returns: list of selected items, or `false` if user clicks Cancel (unlike other choose commands, does NOT signal error -128).

### choose color

Lets user pick a color.

```applescript
set theColor to choose color default color {65535, 0, 0}
-- Returns: {R, G, B} as integers 0-65535
```

### choose URL

Lets user specify a URL.

```applescript
set theURL to choose URL showing {"Web servers", "File servers"}
set theURL to choose URL showing "Web servers" with editable URL
```

### delay

Waits for a specified number of seconds.

```applescript
delay 3       -- 3 seconds
delay 0.5     -- half a second
delay 0.05    -- ~3 frames at 60fps
```

Not more precise than 1/60th of a second. Not suitable for real-time tasks.

### display alert

Displays a standard alert.

```applescript
display alert "Warning" message "Disk is almost full" as warning
display alert "Error" message "File not found" as critical buttons {"OK", "Retry"} default button "Retry" giving up after 10
```

Alert types: `informational` (default), `warning`, `critical`.

Returns: `{button returned:"OK", gave up:false}`.

### display dialog

Displays a dialog box.

```applescript
display dialog "Hello World"
display dialog "Continue?" buttons {"Yes", "No"} default button "Yes" with icon caution
display dialog "Enter name:" default answer "" buttons {"OK", "Cancel"}
display dialog "Auto-dismiss" giving up after 3
```

Parameters:
- `default answer` — text field for user input
- `buttons` — list of button names (max 3)
- `default button` — name or number of default button
- `cancel button` — name or number of cancel button
- `with icon` — `note`, `caution`, `stop`, or alias to icon
- `giving up after` — auto-dismiss after N seconds

Returns: `{button returned:"OK", text returned:"input text"}` (text returned only if default answer used).

Signals error -128 if user clicks Cancel (or cancel button).

### display notification

Displays a macOS notification.

```applescript
display notification "Task complete" with title "My Script" subtitle "Phase 1" sound name "Glass"
```

### say

Text-to-speech.

```applescript
say "Hello, how are you?"
say "The time is " & time string of (current date)
say "Using the best voice" using "Alex" speaking rate 200
say "Save to file" saving to POSIX file "/tmp/output.aiff"
```

---

## Miscellaneous Commands

### current date

Returns current date and time as a `date` object.

```applescript
set now to current date
-- result: date "Friday, November 9, 2007 11:35:50 AM"
```

### do shell script

Executes a shell command and returns stdout.

```applescript
set result to do shell script "echo 'Hello'"
-- result: "Hello"

-- With input
set result to do shell script "wc -l" with input "line1
line2
line3"

-- With administrator privileges (prompts for password)
do shell script "softwareupdate -i -a" with administrator privileges

-- Multiple commands
set result to do shell script "ls -la /tmp | head -5"

-- Background a long-running process
do shell script "long_running_cmd > /dev/null 2>&1 &"
```

### get volume settings / set volume

```applescript
set volSettings to get volume settings
-- Returns: {output volume:50, input volume:0, alert volume:75, output muted:false}

set volume 50  -- output volume 0-100
set volume output volume 75
set volume with output muted
set volume without output muted
```

### open location

Opens a URL in the default browser.

```applescript
open location "https://example.com"
open location "mailto:user@example.com"
open location "file:///Applications/"
```

### round

Rounds a number.

```applescript
round 2.5         -- 3 (round to nearest, .5 rounds up)
round 2.4         -- 2
round 2.5 rounding as taught in school  -- 3
round -2.5 rounding down  -- -3
round 2.5 rounding toward zero  -- 2
```

Rounding options: `as taught in school`, `down`, `toward zero`, `up`, `away from zero`, `to nearest` (default).

### run

Runs a script or script object.

```applescript
run script "display dialog \"Hello\""
run myScriptObject
tell John to run
```

### summarize

Not a built-in command. Listed for reference only.

### time to GMT

Returns difference between local time and GMT in seconds.

```applescript
set gmtOffset to time to GMT
-- result: -28800 (for Pacific Time, -8 hours)
```

---

## String/Text Commands

### offset of

Finds position of first occurrence of a substring.

```applescript
set pos to offset of "World" in "Hello World"
-- result: 7
```

### POSIX path

Returns POSIX path of an alias or file (also a property).

```applescript
POSIX path of alias "HD:Users:file.txt"
-- result: "/Users/file.txt"
```

---

## Core AppleScript Commands

### get

Retrieves the value of an object specifier.

```applescript
get name of front window of application "Finder"
get item 1 of myList
-- Implicit get (just the specifier):
name of front window of application "Finder"
```

### set

Assigns a value to a variable or property.

```applescript
set myName to "John"
set x to 42
set name of front document to "New Title"
set the clipboard to "text"

-- Pattern assignment
set {p, q, r} to {8, 94133, {firstName:"John", lastName:"Chapman"}}
-- p=8, q=94133, r={firstName:"John", lastName:"Chapman"}
set {p, q, {lastName:r}} to {8, 94133, {firstName:"John", lastName:"Chapman"}}
-- p=8, q=94133, r="Chapman"
```

### copy

Creates an independent deep copy.

```applescript
copy myList to backupList
copy 42 to myNumber
copy {1, 2, {a:3}} to theCopy  -- deep copy
```

### count

Counts elements in an object.

```applescript
count myList                     -- number of items
count words of "hello world"    -- 2
number of myList                 -- equivalent to count
count paragraphs of front document of application "TextEdit"
```

### run

Runs a script.

```applescript
run script "return 42"
tell application "Finder" to run
```

### mount volume (detailed)

```applescript
mount volume "afp://server/sharepoint" on server "server" in AppleTalk zone "zone" as user name "user" with password "pwd"
```