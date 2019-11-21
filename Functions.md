#### println(any message)
Prints the value passed in as the message argument.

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