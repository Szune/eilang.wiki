# modu env
**Table of contents**
1. [env::get_args()](#envget_args)
2. [env::get_bin_dir()](#envget_bin_dir)
3. [env::get_current_dir()](#envget_current_dir)
## Functions
#### env::get_args()
Returns a list of the command line arguments that were passed to the script.

Example:
```eilang
println(env::get_args());
```
#### env::get_bin_dir()
Returns the directory where the eilang binary resides as a string.

Example:
```eilang
println(env::get_bin_dir());
```
#### env::get_current_dir()
Returns the current working directory as a string.

Example:
```eilang
println(env::get_bin_dir());
```