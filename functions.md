# Useful Lua Functions

The descriptions described in this document were extracted from [[Programming in Lua|http://www.lua.org/pil/]].


* `setfenv`: Useful to work with [[non-global environments|http://www.lua.org/pil/14.3.html]].
* `loadlib`: 
* `setmetatable`:
  * `__index`:
  * `__newindex`:
  * `__tostring`:
  * `__gc`: This metamethod only works for userdata values. When a userdatum is about to be collected and its metatable has a `__gc` field, Lua calls the value of this field (which should be a function), passing as an argument the userdatum itself. This function can then release any resource associated with that userdatum. 
  * `__len`:
  * `__add`, `__sub`, `__mul`, `__div`, `__mod`, `__pow`,  `__unm`:
  * `__concat`:
  * `__eq`, `__lt`, `__le`
* `loadfile`: loads a Lua chunk from a file, compiles it and returns the compiled chunk as a function.
* `loadstring`: similar to `loadfile`, except that it reads its chunk from a string, not from a file.

   ```lua
    f = loadstring("i = i + 1")
    i = 0
    f(); print(i)   --> 1
    f(); print(i)   --> 2
   ```
* `dofile`: Loads a given file, adding all the global objects to `_G`. It works as an auxiliary function for `loadfile`.

   ```lua
    function dofile (filename)
      local f = assert(loadfile(filename))
      return f()
    end
   ```
* `string.match`: add the special characters to the description of this function.