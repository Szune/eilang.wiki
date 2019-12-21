#### print(any message)
Prints the value passed in as the message argument.

Example:
```eilang
println('hello world');
```

#### println(any message)
Prints the value passed in as the message argument and appends a newline.

Example:
```eilang
println('hello world');
```

#### input()
Reads a line from the console and returns it as a string.

Example:
```eilang
var text = input();
println($"input was: {text}");
```

#### sleep(int milliseconds)
Sleeps the script thread for the specified amount of milliseconds.

Example:
```eilang
# sleep for 2 seconds
sleep(2000);
```

#### assert(bool assert, [string message])
Asserts that the value passed to the parameter 'assert' is true, with an optional message if specified.

Example:
```eilang
# assert with a message
assert(1 == 1, "1 is expected to be 1");

# assert with the standard message
assert(true != false);
```

#### eval(string code)
Runs the specified code in a new script interpreter and returns the result.

Example:
```eilang
var message = eval("ret 'hello';");
println(message); # prints hello
```

#### exit([string message | int exit_code ])
Exits the script with either a specific message or exit code, or without a message.

Example:
```eilang
# exit with an exit code
exit(-1);

# exit with a message
exit("warning: something happened");

# exit without a message or exit code
exit();
```

#### type(instance object)
Returns a [[ TypeInfo | TypeInfo-class ]] containing information about the class of the instance.

Example:
```eilang
typ test {
  fun add() {
    ret 1385 + 897345;
  }
}
var instance = *test();
var test_type = type(instance);
println(test_type.name);
println(test_type.functions);

var typeinfo_type = type(test_type);
println(typeinfo_type.name);
println(typeinfo_type.variables);
```

