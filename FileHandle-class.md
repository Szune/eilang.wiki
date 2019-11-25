# typ FileHandle
**Table of contents**
1. [instance.readln()](#instancereadln)
1. [instance.read()](#instanceread)
1. [instance.is_eof()](#instanceis_eof)
1. [instance.writeln(string line)](#instancewritelnstring-line)
1. [instance.write(string text)](#instancewritestring-text)
1. [instance.clear()](#instanceclear)
1. [instance.close()](#instanceclose)
## Functions
#### instance.readln()
Reads a line and returns it as a string.

Example:
```eilang
# open 'file_test.txt' for reading
use (var f = io::open_file('file_test.txt', false)) {
    # read 1 line and print it
    println(f.readln());
}
```

#### instance.read()
Reads a character and returns it as a string.

Example:
```eilang
use (var f = io::open_file('file_test.txt', false)) {
    # read 1 character and print it
    println(f.read());
}
```

#### instance.is_eof()
Returns whether the file handle is at the end of the file.

Example:
```eilang
fun read_to_end(fileName) {
  var full = "";
  use (var f = io::open_file(fileName)) {
    if(!f.is_eof()) {
      full += f.readln();
    }
    while(!f.is_eof()) {
      var read = f.readln();
      full += '\n' + read;
    }
  }
  ret full;
}
```

#### instance.writeln(string line)
Writes the specified line to the file pointed to by the `FileHandle` and appends a newline.

Example:
```eilang
# open 'file_test.txt' for writing
use (var f = io::open_file('file_test.txt', false)) {
    # write 1 line
    f.writeln("hello line!");
}
```

#### instance.write(string text)
Writes the specified text to the file pointed to by the `FileHandle`.

Example:
```eilang
# open 'file_test.txt' for writing
use (var f = io::open_file('file_test.txt', false)) {
    # write some text
    f.write("1");
    f.writeln("2");
    f.write("3");
}
# wrote:
# 12
# 3
```

#### instance.clear()
Removes all the contents of the file.

Example:
```eilang
# open 'file_test.txt' for writing
use (var f = io::open_file('file_test.txt', false)) {
    # make sure the only thing that exists in the file is what we write to it
    f.clear();
    # write 1 line
    f.writeln("hello line!");
}
```

#### instance.close()
Closes the file handle. Prefer the 'use' syntax sugar.

Example:
```eilang
# prefer using 'use'
use (var f1 = io::open_file('file_test.txt', false)) {
    f1.writeln("hello line!");
} # file is closed here

# if absolutely necessary, use close:
var f2 = io::open_file('file_test.txt', false);
# do things
f2.close();
```