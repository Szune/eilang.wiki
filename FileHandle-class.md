# typ FileHandle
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

#### instance.writeln(string line)
Writes a line to the file pointed to by the `FileHandle`.

Example:
```eilang
# open 'file_test.txt' for writing
use (var f = io::open_file('file_test.txt', false)) {
    # write 1 line
    f.writeln("hello line!");
}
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