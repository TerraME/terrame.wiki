#Rules for Writing TerraME Source Code

This small report describes some rules to write source code in TerraME. Its main usage is for TerraME developers, but it can also be used by modelers in general or package developers.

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


