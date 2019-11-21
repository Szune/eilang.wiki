# typ FunctionPointer
## Functions
#### instance.call(...)
Calls the function pointed to by the `FunctionPointer` with the arguments passed.

Example:
```eilang
fun add(v1, v2) {
    ret v1 + v2;
}

fun multiply(v1, v2) {
    ret v1 * v2;
}

var math = @add; # references the function 'add'
println(math.call(2, 3)); # calls the referenced function and prints the result (5)
math = @multiply;
println(math.call(2, 3)); # calls the referenced function and prints the result (6)
```