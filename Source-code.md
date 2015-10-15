# TerraME Style Guide

## Why should use Style and Conventions
According with our references:

* One way in which we keep the code base manageable is by enforcing consistency. It is very important that any programmer be able to look at another's code and quickly understand it.
* 80% of the lifetime cost of a piece of software goes to maintenance.
* Hardly any software is maintained for its whole life by the original author.
* Code conventions improve the readability of the software, allowing engineers to understand new code more quickly and thoroughly.
* As every C++ programmer knows, the language has many powerful features, but this power brings with it complexity, which in turn can make code more bug-prone and harder to read and maintain.

##Lua
This section describes some rules to write Lua source code in TerraME. Its main usage is for TerraME developers, but it can also be used by modelers in general or package developers.

**I:** Source code should use tabs instead of spaces.

**II:** Source code should be written in english, even comments.

**III:** Source code should not contain any special character such as á or õ.

**IV:** After every comma there should exist an empty space or an end of line. Before the comma, there should not exist any space. This rule has priority over any other rule.

**V:** There should not exist empty space before opening a parenthesis. In the same way, there should not exist any empty space before closing parenthesis. The same rule is applied for brackets and braces.

**VI:** Second order functions should use only one indentation, as it adds only one scope. All arguments should be declared in the first line, with the function being the last argument. The last line of the second order function should have `end)`, in the following way:
```lua
forEachNeighbor(cell, "id", function(cell, neighbor)
    neighbor.value = neighbor.value + 1
end)
```

**VII:** Strings should always be described with double quotes (```"```). Inside of strings, single quotes (```'```) should be used when necessary. For example:
```
customError("Package '"..package.."' is not installed.")
```

**VII:** Assign operator (`=`), logic operators (`==`, `>`, `<`, etc.), and arithmetic operators (`+`, `-`, `*`, etc.) should follow and be follwed by an empty space. Additionally, it is possible to have such operators as the first valid character of a line, but not as the last one. For example:
```
expected =  - 0.450 * math.log(cell.distRoads)
            + 0.260 * 1 / cell.distPorts
            - 0.140 * cell.protectedArea
            + 5.313
```

**IX:** Parenthesis inside of `if` should be avoided when possible. Note that `if` does not require parenthesis in Lua. 

**X:** Small ifs with only one command can be written in only one line.

**XI:** Never use `else if` when there is a single `if` in the else. Use `elseif` instead.

**XII:** Every `then` should be written in the same line of the `if`.

**XIII:** Every `for` that has an increment of one should ommit the third argument after `=`, as it is the default value.

**XIV:** Operators `#`, `.`, `..` and `:` should not be preceded by empty space. 

**XV:** Tables with only one attribute should be written in a single line. Tables with two attributes can have its attributes described in different lines. Tables with three or more attributes should have each attribute described in a separate line. One exception is when there are different tables with the same attributes, where all them can be described in a single line to simplify reading.

**XVI:** Point and comma should not be used in the source code, unless when separating commands in a single line.

**XVII:** There should not exist an empty line separating two elements of a table, even when the table defines a new type.

**XVIII:** There should not exist two blank lines in sequence.

**XIX:** Although possible, comma after the last element of a table should be removed.

**XX:** Every line should have up to 100 characters. Exceptions are allowed when there is a large arithmetical operation or string.

**XXI:** Elements of a table with a constant value should not be written using brackets. Use `.` instead. This way, the following code:
```lua
switch(data, "strategy"): caseof {
    ["probability"] = function()  
        checkUnnecessaryArguments(data, {"strategy"})
    end,
    ["quantity"] = function()
        checkUnnecessaryArguments(data, {"strategy"})
    end
}
```
should be written as:
```lua
switch(data, "strategy"): caseof {
    probability = function()  
        checkUnnecessaryArguments(data, {"strategy"})
    end,
    quantity = function()
        checkUnnecessaryArguments(data, {"strategy"})
    end
}
```

**XXII:** Every file should end with an empty line.

**XXIII:** Every comment should have an empty space following `--`.

**XXIV:** After a line that stops the simulation with one error there should not exist any command but an `end`.

**XXV:** Every line that contains an `end` should be follwed by an empty line, or by a line with `else` or another `end`. Every line that contains an `}` should be follwed by an empty line, or by a line with another `}` (unless the table was started in the same line).

**XXVI:** An empty line should be used in the _end_ of a group of commands, not in the _beginning_. For example, there should not exist an empty line just after the declaration of a function, or between a comment and the source code it refers.

**XXVII:** Global functions should be declared without using `=`. This way, code below:
```lua
round = function(...) end
```
should be:
```lua
function round(...) end
```

**XXVIII:** Functions of a file should be declared in alphabetical order whenever possible.

## C++
TerraME C++ code uses [Google C++ Style Guide](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html) with some clearance. Not all rules are mandatory and some are cutomized. The TerraME is build in OO paradigm, so another style that help is [Code Conventions for the Java Programming Language](http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-139411.html), although other programming language the rules are almost the same.  

### Let's go to The Rules
Only customized and not mandatory rules will be described here. The rest is mandatory. Remember all code must be written in English, don't forget this.

### Java Code Coventions
Why we start with Java?

Although Google Style is our main reference, the Naming rules aren't cool, we prefer Java, just remember that Java has its peculiarities, so you will not to need them. 

Java has others cool things that you can use in C++, read up all stuff and free your mind!

### Google C++ Style Guide

| Section     | Rule    |
| --------|---------|
| **Header Files**| **The #define Guard** (_The format of the symbol name should be CLASSNAME_H, composite name CLASS_NAME_H._)|
|**Classes** | **Explicit Constructors** (_Not mandatory_) **Interfaces** (_Use Interf suffix instead Interface. Note that the suffix not is mandatory_)|
|**Google-Specific Magic**| **Ownership and Smart Pointers** (_Not mandatory_)
|**Other C++ Features**| **Exceptions** (_Not mandatory_) **Preincrement and Predecremen** (_Not mandatory_) **Use of constexpr** (_Not mandatory_)|
|**Naming** |_Use [Java Code Conventions](http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-139411.html) instead_|
|**Comments** | _Use the comments rules but together the syntax rules of the tool of documentation generator [to be defined]_|
|**Formatting** |_Feel free to use Google or Java, both are cool._ **Line Length** (_Use 80 columns but with tolerance 90 at worst 100_) **Spaces vs. Tabs** (_Use tabs for indentation. Beware with fonts non-monospaced in IDE_) **Function Calls** (_Adjust with tabs and space not use only space_) **Conditionals** (_You must use also brace "{" in line below if_). **Loops and Switch Statements** (_Same as before also to for, while, switch, etc._) **Class Format** (_Do not use space before the keywords. You can use the same rule of brace "{" here too_) **Constructor Initializer Lists** (_Use tab and space not only spaces._) **Namespace Formatting** (_You can use the same rule of brace "{" here too_)|