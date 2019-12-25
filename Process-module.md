# modu proc
**Table of contents**
1. [proc::start(string processName, [string args])](#1-procstartstring-processname-string-args)
1. [proc::kill(string processName)](#2-prockillstring-processname)
1. [proc::kill_wait(string processName)](#3-prockill_waitstring-processname)
1. [proc::get(string processName)](#4-procgetstring-processname)
## Functions
#### 1. proc::start(string processName, [string args])
Starts the specified process with the specified arguments.

Example:
```eilang
# open up the file explorer to the C: drive on Windows
proc::start("explorer", "C:\\");

# start firefox
proc::start("C:\\Program Files\\Mozilla Firefox\\firefox.exe");
```

#### 2. proc::kill(string processName)
Kills the specified process and returns immediately.

Example:
```eilang
proc::kill("explorer");
```

#### 3. proc::kill_wait(string processName)
Kills the specified process and waits for it to exit before returning.

Example:
```eilang
proc::kill_wait("explorer");
```

#### 4. proc::get(string processName)
Returns a list of found processes, each being a map with keys 'id', 'name' and 'hwnd'.

Example:
```eilang
var first_notepad = proc::get("notepad")[0]['hwnd'];
```