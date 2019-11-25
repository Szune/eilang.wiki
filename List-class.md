# typ List
**Table of contents**
1. [instance.len()](#instancelen)
1. [instance.add(instance item)](#instanceaddinstance-item)
1. [instance.insert(int index, instance item)](#instanceinsertint-index-instance-item)
1. [instance.remove(instance item)](#instanceremoveinstance-item)
1. [instance.remove_at(int index)](#instanceremove_atint-index)
1. [instance.clear()](#instanceclear)
## Functions
#### instance.len()
Returns the amount of items currently in the list.

Example:
```eilang
var list = [];
println(list.len()); # prints 0
list.add(10);
println(list.len()); # prints 1
```

#### instance.add(instance item)
Adds the item at the end of the list.

Example:
```eilang
var list = [];
list.add('hello');
println(list[0]); # prints 'hello'
```

#### instance.insert(int index, instance item)
Inserts the item at the specified index.

Example:
```eilang
var list = [1,2,3];
list.insert(2, 4);
println(list); # prints [1, 2, 4, 3]
```

#### instance.remove(instance item)
Removes the specified item from the list.

Example:
```eilang
var list = [1,2,3];
list.remove(2);
println(list); # prints [1, 3]
```

#### instance.remove_at(int index)
Removes the item at the specified index from the list.

Example:
```eilang
var list = [1,2,3];
list.remove_at(2);
println(list); # prints [1, 2]
```

#### instance.clear()
Clears the list.

Example:
```eilang
var list = [1,2,3];
list.clear();
println(list.len()); # prints 0
```