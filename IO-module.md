# modu io
**Table of contents**
1. [io::open_file(string fileName, [bool append])](#1-ioopen_filestring-filename-bool-append)
1. [io::get_drives()](#2-ioget_drives)
1. [io::is_file(string fileName)](#3-iois_filestring-filename)
1. [io::is_dir(string directory)](#4-iois_dirstring-directory)
1. [io::get_items(string directory)](#5-ioget_itemsstring-directory)
1. [io::get_dirs(string directory)](#6-ioget_dirsstring-directory)
1. [io::get_files(string directory)](#7-ioget_filesstring-directory)
## Functions
#### 1. io::open_file(string fileName, [bool append])
Opens the specified file for reading text and returns a [[ FileHandle | FileHandle-class ]] to that file.
If append is true, reading from the file will not be possible and writing to the file will append the text to the file instead of overwriting.

Example:
```eilang
# 'use' statements close the file handle at the end of the block
# open 'file_test.txt' for reading
use (var f = io::open_file('file_test.txt', false)) {
    while (!f.is_eof()) {
        println(f.readln());
    }
}
```

#### 2. io::get_drives()
Returns a list of the drive names of all logical drives on the computer.

Example:
```eilang
println(io::get_drives());
```

#### 3. io::is_file(string fileName)
Returns whether the item is a file.

Example:
```eilang
println(io::is_file('C:\\windows\\system32\\cmd.exe'));
```

#### 4. io::is_dir(string directory)
Returns whether the item is a directory.

Example:
```eilang
println(io::is_dir('C:\\windows\\system32')); 
```

#### 5. io::get_items(string directory)
Returns a list of files and directories inside the specified directory.

Example:
```eilang
println(io::get_items('C:\\')); 
```

#### 6. io::get_dirs(string directory)
Returns a list of directories inside the specified directory.

Example:
```eilang
println(io::get_dirs('C:\\')); 
```

#### 7. io::get_files(string directory)
Returns a list of files inside the specified directory.

Example:
```eilang
println(io::get_files('C:\\')); 
```