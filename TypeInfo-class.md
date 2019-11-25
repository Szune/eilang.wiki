# typ TypeInfo
## Variables
#### instance.name
Returns the name of the class that the TypeInfo points to.

Example:
```eilang
typ test {
  a: any;
  fun b() { }
} 

var inst = *test();
var ty = type(inst);
println(ty.name); # prints 'test'
```

#### instance.module
Returns the module of the class that the TypeInfo points to.

Example:
```eilang
typ test {
  a: any;
  fun b() { }
} 

var inst = *test();
var ty = type(inst);
println(ty.module); # prints '.global' (the global module)
```

#### instance.full_name
Returns the full name of the class that the TypeInfo points to.

Example:
```eilang
typ test {
  a: any;
  fun b() { }
} 

var inst = *test();
var ty = type(inst);
println(ty.full_name); # prints '.global::test'
```

#### instance.variables
Returns a list of the names of all the variables of the instance that the TypeInfo points to.
Note that two instances of the same class may not have the same variables.

Example:
```eilang
typ test {
  a: any;
  fun b() { }
} 

var inst = *test();
var ty = type(inst);
println(ty.variables); # prints '[a]' (a list containing the one variable)
```

#### instance.functions
Returns a list of the names of all the functions of the instance that the TypeInfo points to.

Example:
```eilang
typ test {
  a: any;
  fun b() { }
} 

var inst = *test();
var ty = type(inst);
println(ty.functions); # prints '[b]' (a list containing the one function)
```