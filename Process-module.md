# modu proc
## Functions
#### proc::start(string processName, [string args])
Starts the specified process with the specified arguments.

Example:
```eilang
# open up the file explorer to the C: drive on Windows
proc::start("explorer", "C:\\");

# start firefox
proc::start("C:\\Program Files\\Mozilla Firefox\\firefox.exe");
```