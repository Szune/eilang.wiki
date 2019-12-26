# modu dir
**Table of contents**
1. [dir::make(string directoryName)](#1-dirmakestring-filename)
1. [dir::move(string source, string destination)](#2-dirmovestring-source-string-destination)
## Functions
#### 1. dir::make(string fileName)
Creates the specified directory.

Example:
```eilang
# create 'file_test.txt'
dir::make("C:\\eilang");
```

#### 2. dir::move(string source, string destination)
Moves the directory from the source location to the destination location.

Example:
```eilang
# move 'eilang' from C:\ to C:\PerfLogs
dir::move("C:\\eilang", "C:\\PerfLogs\\eilang");
```