# modu io
## Functions
#### io::open_file(string fileName, [bool append])
Opens the specified file for reading text and returns a [[ FileHandle | FileHandle-class ]] to that file.
If append is true, reading from the file will not be possible and writing to the file will append the text to the file instead of overwriting.

Example:
```eilang
# 'use' statements close the file handle at the end of the block
# open up 'file_test.txt' for reading
use (var f = io::open_file('file_test.txt', false)) {
    while (!f.is_eof()) {
        println(f.readln());
    }
}
```