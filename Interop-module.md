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

#### interop::load_lib(string libPath)
Loads the library and returns a handle to it.

Example:
```eilang
# win 32 example
var kernel32_handle = interop::load_lib("Kernel32.dll");
```

#### interop::load_lib(ptr handle)
Frees the library.

Example:
```eilang
# win 32 example
var kernel32_handle = interop::load_lib("Kernel32.dll");
interop::free_lib(kernel32_handle);
```

#### interop::get_export(ptr libraryHandle, string name)
Returns a handle to an exported function in a library.

Example:
```eilang
# win 32 example
var kernel32_handle = interop::load_lib("Kernel32.dll");
var getTickCount = interop::get_export(kernel32_handle, "GetTickCount64");
```

#### interop::invoke_func(ptr functionHandle, type returnType, ... arguments)
Calls the function with the specified arguments.

Example:
```eilang
# win 32 example
var kernel32_handle = interop::load_lib("Kernel32.dll");
var getTickCount = interop::get_export(kernel32_handle, "GetTickCount64");
var tickResult = interop::invoke_func(getTickCount, typeof(long));
```