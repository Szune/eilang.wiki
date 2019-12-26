# modu io
**Table of contents**
1. [io::get_drives()](#1-ioget_drives)
1. [io::is_file(string fileName)](#2-iois_filestring-filename)
1. [io::is_dir(string directory)](#3-iois_dirstring-directory)
1. [io::get_items(string directory)](#4-ioget_itemsstring-directory)
1. [io::get_dirs(string directory)](#5-ioget_dirsstring-directory)
1. [io::get_files(string directory)](#6-ioget_filesstring-directory)
## Functions
#### 1. io::get_drives()
Returns a list of the drive names of all logical drives on the computer.

Example:
```eilang
println(io::get_drives());
```

#### 2. io::is_file(string fileName)
Returns whether the item is a file.

Example:
```eilang
println(io::is_file('C:\\windows\\system32\\cmd.exe'));
```

#### 3. io::is_dir(string directory)
Returns whether the item is a directory.

Example:
```eilang
println(io::is_dir('C:\\windows\\system32')); 
```

#### 4. io::get_items(string directory)
Returns a list of files and directories inside the specified directory.

Example:
```eilang
println(io::get_items('C:\\')); 
```

#### 5. io::get_dirs(string directory)
Returns a list of directories inside the specified directory.

Example:
```eilang
println(io::get_dirs('C:\\')); 
```

#### 6. io::get_files(string directory)
Returns a list of files inside the specified directory.

Example:
```eilang
println(io::get_files('C:\\')); 
```