# typ String
**Table of contents**
1. [instance.len()](#instancelen)
1. [instance.at(int index)](#instanceatint-index)
1. [instance.view(int start, int end)](#instanceviewint-start-int-end)
1. [instance.index_of(string find, int start_index)](#instanceindex_ofstring-find-int-start_index)
1. [instance.replace(string to_replace, string replace_with)](#instancereplacestring-to_replace-string-replace_with)
1. [instance.split(string separator)](#instancesplitstring-separator)
1. [instance.int()](#instanceint)
## Functions
#### instance.len()
Returns the amount of characters in the string.

Example:
```eilang
var str = "hello world";
println(str.len()); # prints 11
```

#### instance.at(int index)
Returns the character at the specified index.

Example:
```eilang
var str = "hello world";
println(str.at(6)); # prints w
println(str[6]); # prints w
```

#### instance.view(int start, int end)
Returns a new string from the specified start to the specified end.

Example:
```eilang
var str = "hello world";
println(str.view(6, 11)); # prints world
```

#### instance.index_of(string find, int start_index)
Returns the index of the first occurrence of the value in the string.

Example:
```eilang
var str = "hello world";
println(str.index_of("o", 0)); # prints 4
println(str.index_of("o", 6)); # prints 7
```

#### instance.replace(string to_replace, string replace_with)
Returns a copy of the string with all occurrences of the argument 'to_replace' replaced with the value of argument 'replace_with'.

Example:
```eilang
var str = "bye world";
println(str.replace("bye", "hello")); # prints hello world
```

#### instance.split(string separator)
Returns a list of the split up parts of the string.

Example:
```eilang
var str = "hello world";
var split = str.split(" ");
println(split); # prints '[hello, world]'
println(split[0]); # prints 'hello'
```

#### instance.int()
Tries to parse and return the string as an integer.

Example:
```eilang
var str = "1";
var num = str.int();
var list = [1,2];
println(list[num]); # prints 2
```