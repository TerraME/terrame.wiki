#Rules for Writing TerraME Source Code

This small report describes some rules to write source code in TerraME. Its main usage is for TerraME developers, but it can also be used by modelers in general or package developers.

*  **I:** Source code should use tabs instead of spaces.
*  **II:** Source code should be written in english, even comments.
*  **III:** Source code should not contain any special character such á, ô, or (R).
*  **IV:** After every comma there should exist an empty space or an end of line. Before the comma, there should not exist any space. This rule has priority over any other rule (such as rule 14).
*  **V:** There should not exist empty space before opening a parenthesis. In the same way, there should not exist any empty space before closing parenthesis. The same rule is applied for brackets and braces.
*  **VI:** Second order functions should use only one indentation, as it adds only one scope. All arguments should be declared in the first line, with the function being the last argument. The last line of the second order function should have ```end)```, in the following way:
```lua
forEachNeighbor(cell, "id", function(cell, neighbor)
    neighbor.value = neighbor.value + 1
end)
```
*  **VII:** Strings should always be described with double quotes (```"```). Inside of strings, single quotes (```'```) should be used when necessary. For example:
```
customError("Package '"..package.."' is not installed.")
```
*  **VII:**8. Todos os operadores de atribuição, lógicos (==, >, <, etc.) ou aritméticos (+, -, *, etc.) devem ter um espaço antes e outro depois. Adicionalmente, é possível ter operadores como o primeiro caracter válido de uma linha, mas nunca como último. Exemplo:
```
expected =  - 0.450 * math.log(cell.distRoads)
            + 0.260 * 1 / cell.distPorts
            - 0.140 * cell.protectedArea
            + 5.313
```
*  **IX:**9. Parenthesis inside of ifs should be avoided, using only when necessary. Note that ifs do not require parenthesis in Lua. Small ifs with only one command can be written in only one line. Never use ```else if```, use ```elseif``` instead. Every ```then``` should be written in the same line of the ```if```.
*  **VII:**10. Every ```for``` that has an increment of one should ommit the third parameter after ```=```, as it is the default value.
*  **XI:**11. Operators ```#```, ```.```, ```..``` and ```:``` should not be preceded by empty space. 
*  **XII:**12. Tables with only one attribute should be written in a single line. Tables with two attributes can have its attributes described in different lines. Tables with three or more attributes should have each attribute described in a separate line. One exception is when there are different tables with the same attributes, where all them can be described in a single line to simplify reading.
*  **XIII:**13. Point and comma should be used in the source code, unless when separating commands in a single line.
*  **XIV:**14. There should not exist an empty line separating two elements of a table, even when the table defines a new type.
*  **XV:**15. There should not exist two blank lines in sequence.
*  **XVI:**16. Although possible, comma after the last element of a table should be removed.
*  **XVII:**17. Every line whould have up to 100 characters. Exceptions are allowed when there is a large string or arithmetical operation.
*  **XVIII:**18. Elements of a table with a constant value should not be written using brackets. Use ```.``` instead. This way, the following code:
```lua
switch(data, "strategy"): caseof {
    ["probability"] = function()  
        checkUnnecessaryParameters(data, {"strategy"})
    end,
    ["quantity"] = function()
        checkUnnecessaryParameters(data, {"strategy"})
    end
}
```
should be written as:
```lua
switch(data, "strategy"): caseof {
    probability = function()  
        checkUnnecessaryParameters(data, {"strategy"})
    end,
    quantity = function()
        checkUnnecessaryParameters(data, {"strategy"})
    end
}
```
*  **XIX:**19. Every file should end with an empty line.
*  **XX:**20. Every comment should have a space after ```--```.
*  **XXI:**21. After a line that stops the simulation with one error there should not exist any command but an ```end```.
*  **XXII:**22. Every line that contains an ```end``` should be follwed by an empty line, or by a line with another ```end```. 
*  **XXIII:**23. An empty line should be used in the _end_ of something, not in the _beginning_. For example, there should not exist an empty line just after the declaration of a function, or between a comment and the source code it refers.
