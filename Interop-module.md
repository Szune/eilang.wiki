# modu interop
**Table of contents**
1. [interop::call_func(string libPath, string func_name, type returnType, ... arguments)](#1-interopcall_funcstring-libpath-string-func_name-type-returntype--arguments)
1. [interop::load_lib(string libPath)](#2-interopload_libstring-libpath)
1. [interop::get_export(ptr libraryHandle, string name)](#3-interopget_exportptr-libraryhandle-string-name)
1. [interop::invoke_func(ptr functionHandle, type returnType, ... arguments)](#4-interopinvoke_funcptr-functionhandle-type-returntype--arguments)
1. [interop::free_lib(ptr handle)](#5-interopfree_libptr-handle)
1. [Defining a struct for interop](#defining-a-struct-for-interop)
## Functions
#### 1. interop::call_func(string libPath, string func_name, type returnType, ... arguments)
Loads the library, gets the exported function and calls it with the specified arguments.

Example:
```eilang
# use win32 API to get a handle to a Notepad process
var window = interop::call_func("User32.dll", "FindWindowExA", typeof(ptr), (), (), "Notepad", ());
# and use the handle to set the text of the window
interop::call_func("User32.dll", "SetWindowTextA", typeof(bool), window, "Notepad rocks");
```

#### 2. interop::load_lib(string libPath)
Loads the library and returns a handle to it.

Example:
```eilang
# win 32 example
var kernel32_handle = interop::load_lib("Kernel32.dll");
```

#### 3. interop::get_export(ptr libraryHandle, string name)
Returns a handle to an exported function in a library.

Example:
```eilang
# win 32 example
var kernel32_handle = interop::load_lib("Kernel32.dll");
var getTickCount = interop::get_export(kernel32_handle, "GetTickCount64");
```

#### 4. interop::invoke_func(ptr functionHandle, type returnType, ... arguments)
Calls the function with the specified arguments.

Example:
```eilang
# win 32 example
var kernel32_handle = interop::load_lib("Kernel32.dll");
var getTickCount = interop::get_export(kernel32_handle, "GetTickCount64");
var tickResult = interop::invoke_func(getTickCount, typeof(long));
```

#### 5. interop::free_lib(ptr handle)
Frees the library.

Example:
```eilang
# win 32 example
var kernel32_handle = interop::load_lib("Kernel32.dll");
interop::free_lib(kernel32_handle);
```

## Defining a struct for interop
Example:
```eilang
struct SYSTEMTIME {
	wYear: int(2), # can be set individually or if they're all of the same size and type, only on the last element
	wMonth,
	wDayOfWeek,
	wDay,
	wHour,
	wMinute,
	wSecond,
	wMilliseconds
	: int(2)
# the number above specifies how many bytes to allocate per field,
# the type is what the bytes will be converted to
}

# allocate the struct
var date = *SYSTEMTIME{};
# call a native function that populates the struct
interop::call_func("Kernel32.dll", "GetSystemTime", typeof(int), date);
# print the date
println($'The date is {date.wYear}-{date.wMonth}-{date.wDay} {date.wHour}:{date.wMinute}:{date.wSecond}');
```