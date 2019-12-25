# modu interop
## Functions
#### interop::call_func(string libPath, string func_name, type returnType, ... arguments)
Loads the library, gets the exported function and calls it with the specified arguments.

Example:
```eilang
# use win32 API to get a handle to a Notepad process
var window = interop::call_func("User32.dll", "FindWindowExA", typeof(ptr), (), (), "Notepad", ());
# and use the handle to set the text of the window
interop::call_func("User32.dll", "SetWindowTextA", typeof(bool), window, "Notepad rocks");
```