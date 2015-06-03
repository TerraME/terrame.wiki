http://www.lua.org/pil/13.4.2.html


# Useful Lua Functions

The descriptions described in this document were extracted from [[Programming in Lua|http://www.lua.org/pil/]].

* `dofile`: Loads a given file, adding all the global objects to `_G`. It works as an auxiliary function for `loadfile`.
   ```lua
    function dofile (filename)
      local f = assert(loadfile(filename))
      return f()
    end
   ```
* `loadlib`: 
* `loadfile`: loads a Lua chunk from a file, compiles it and returns the compiled chunk as a function.
* `loadstring`: similar to `loadfile`, except that it reads its chunk from a string, not from a file.
   ```lua
    f = loadstring("i = i + 1")
    i = 0
    f(); print(i)   --> 1
    f(); print(i)   --> 2
   ```
* `rawget(t, k, v)`: gets the value `v` in key `k` of table `t` without invoking any metamethod. 
* `rawset(t, k, v)`: sets the value `v` in key `k` of table `t` without invoking any metamethod. 
* `setfenv`: Useful to work with [[non-global environments|http://www.lua.org/pil/14.3.html]].
* `setmetatable`:
  * `__index`:
  * `__newindex`:
  * `__tostring`:  When formatting an object, `tostring()` first checks whether the object has a metatable with a `__tostring` field. If this is the case, `tostring()` calls the corresponding value (which must be a function) to do its job, passing the object as argument. Whatever this metamethod returns is the result of `tostring()`. Note that `print()` always calls `tostring()` to format its output.
  * `__gc`: This metamethod only works for userdata values. When a userdatum is about to be collected and its metatable has a `__gc` field, Lua calls the value of this field (which should be a function), passing as an argument the userdatum itself. This function can then release any resource associated with that userdatum. 
  * `__len`: a function to define length operator `#`. It gets the object itself as argument.
  * `__add`, `__sub`, `__mul`, `__div`, `__mod`, `__pow`,  `__unm`:
  * `__concat`:
  * `__eq`, `__lt`, `__le`

##Patterns

http://www.lua.org/manual/5.2/manual.html#6.4.1

* `string.match`: add the special characters to the description of this function.
* `string.gmatch`: add the special characters to the description of this function.

Character Class:

A character class is used to represent a set of characters. The following combinations are allowed in describing a character class:

*    `x`: (where x is not one of the magic characters `^$()%.[]*+-?`) represents the character x itself.
*   `.`: (a dot) represents all characters.
*   `%a`: represents all letters.
*    `%c`: represents all control characters.
*    `%d`: represents all digits.
*    `%g`: represents all printable characters except space.
*    `%l`: represents all lowercase letters.
*    `%p`: represents all punctuation characters.
*    `%s`: represents all space characters.
*    `%u`: represents all uppercase letters.
*    `%w`: represents all alphanumeric characters.
*    `%x`: represents all hexadecimal digits.
*    `%x`: (where x is any non-alphanumeric character) represents the character x. This is the standard way to escape the magic characters. Any punctuation character (even the non magic) can be preceded by a '%' when used to represent itself in a pattern.
*    `[set]`: represents the class which is the union of all characters in set. A range of characters can be specified by separating the end characters of the range, in ascending order, with a '-', All classes %x described above can also be used as components in set. All other characters in set represent themselves. For example, [%w_] (or [_%w]) represents all alphanumeric characters plus the underscore, [0-7] represents the octal digits, and [0-7%l%-] represents the octal digits plus the lowercase letters plus the '-' character.

    The interaction between ranges and classes is not defined. Therefore, patterns like [%a-z] or [a-%%] have no meaning.
    [^set]: represents the complement of set, where set is interpreted as above.

For all classes represented by single letters (%a, %c, etc.), the corresponding uppercase letter represents the complement of the class. For instance, %S represents all non-space characters.

The definitions of letter, space, and other character groups depend on the current locale. In particular, the class [a-z] may not be equivalent to %l.
Pattern Item:

A pattern item can be

    a single character class, which matches any single character in the class;
    a single character class followed by '*', which matches 0 or more repetitions of characters in the class. These repetition items will always match the longest possible sequence;
    a single character class followed by '+', which matches 1 or more repetitions of characters in the class. These repetition items will always match the longest possible sequence;
    a single character class followed by '-', which also matches 0 or more repetitions of characters in the class. Unlike '*', these repetition items will always match the shortest possible sequence;
    a single character class followed by '?', which matches 0 or 1 occurrence of a character in the class;
    %n, for n between 1 and 9; such item matches a substring equal to the n-th captured string (see below);
    %bxy, where x and y are two distinct characters; such item matches strings that start with x, end with y, and where the x and y are balanced. This means that, if one reads the string from left to right, counting +1 for an x and -1 for a y, the ending y is the first y where the count reaches 0. For instance, the item %b() matches expressions with balanced parentheses.
    %f[set], a frontier pattern; such item matches an empty string at any position such that the next character belongs to set and the previous character does not belong to set. The set set is interpreted as previously described. The beginning and the end of the subject are handled as if they were the character '\0'.

Pattern:

A pattern is a sequence of pattern items. A caret '^' at the beginning of a pattern anchors the match at the beginning of the subject string. A '$' at the end of a pattern anchors the match at the end of the subject string. At other positions, '^' and '$' have no special meaning and represent themselves.
Captures:

A pattern can contain sub-patterns enclosed in parentheses; they describe captures. When a match succeeds, the substrings of the subject string that match captures are stored (captured) for future use. Captures are numbered according to their left parentheses. For instance, in the pattern "(a*(.)%w(%s*))", the part of the string matching "a*(.)%w(%s*)" is stored as the first capture (and therefore has number 1); the character matching "." is captured with number 2, and the part matching "%s*" has number 3.

As a special case, the empty capture () captures the current string position (a number). For instance, if we apply the pattern "()aa()" on the string "flaaap", there will be two captures: 3 and 5. 