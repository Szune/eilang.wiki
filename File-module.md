# modu file
**Table of contents**
1. [file::open(string fileName, [bool append])](#1-fileopen_filestring-filename-bool-append)
1. [file::make(string fileName)](#2-filemakestring-filename)
1. [file::move(string source, string destination)](#3-filemovestring-source-string-destination)
## Functions
#### 1. file::open_file(string fileName, [bool append])
Opens the specified file for reading text and returns a [[ FileHandle | FileHandle-class ]] to that file.
If append is true, reading from the file will not be possible and writing to the file will append the text to the file instead of overwriting.

Example:
```eilang
# 'use' statements close the file handle at the end of the block
# open 'file_test.txt' for reading
use (var f = file::open('file_test.txt', false)) {
    while (!f.is_eof()) {
        println(f.readln());
    }
}
```

#### 2. file::make(string fileName)
Creates the specified file.

Example:
```eilang
# create 'file_test.txt'
file::make("file_test.txt");
```

#### 3. file::make(string fileName)
Creates the specified file.

Example:
```eilang
# create 'file_test.txt'
file::make("file_test.txt");
```

#### 3. file::move(string source, string destination)
Moves the file from the source location to the destination location.

Example:
```eilang
# move 'file_test.txt' from C: to D:
file::move("C:\\file_test.txt", "D:\\file_test.txt");
```