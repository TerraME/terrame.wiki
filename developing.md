# Developing TerraME

## Downloading

In order to work with Github, we recommend to use a client that helps a lot the development. We recomment two:

- [Source tree](https://www.sourcetreeapp.com): A free client for Mac and Windows. After some time it asks you 
to register but it is still free.
- [Smartgit](http://www.syntevo.com/smartgit/): A non-free client for all operational systems. Although not
free, we used it sucessfully without registering.

To download TerraME, add the following HTTPS address to the client:

```
https://github.com/TerraME/terrame.git
```

## Folder structure

TerraME has the following folder structure:

* `base`: The basic package, implementing all Lua types (Agent, Cell, CellularSpace, and so one). See
how this folder is organized in the documentation of [[Packages]].
* `build`: Folder with scripts to compile TerraME.
* `dependencies`: Source code of some dependencies.
* `installer`: Scripts to build installers.
* `licenses`: A set of license files for TerraME and the libraries it uses.
* `luadoc`: A package used by execution option `-doc`.
* `res`: A package with the application icon.
* `src`: The internal source code of TerraME.
* `test`: Folder with packages and scripts for execution tests.

The root folder also has a file called `.gitignore`. It contains a list of files and folders that will be ignored by git.

## Issues

Every issue must be written in English. As TerraME uses American english, it is recommended to use its grammar. Each issue must belong to one of the four labels below:

1. **Enhancement**: Something that increases the functionalities of TerraME, such as a new type, function, or parameter.
2. **Bug**: An error that must be removed. Usually errors are related to the source code, but they are not limited to. We can have bugs related to data, tests, as well as documentation.
3. **Task**: Something that needs to be done but will not create a new functionality or remove an error. For example, adding a new example or database, adding new tests, improving an algorithm, compiling a new library, building an installer, or updating the documentation.
4. **Question**: An idea that might become a new requisite for the system. Questions cannot belong to the next version to be released: they must belong to a future version.

Each issue must be associated to one or more development labels:

1. **C++**: It involves C++ and/or compilation.
2. **Lua**: It involves files in `base/lua` or `src/lua`.
3. **Test**: It involves files in `base/tests` or `test`.
4. **Data**: It involves files in `base/data` and/or `base/data.lua`.
5. **Documentation**: It involves files in `ludoc`, wiki issues, as well as documentation tags in `base/lua`, including `@usage`.

Finally, every issue might have a priority:

1. **High priority**: This issues must be solved before others that does not have high priority.
2. **BLOCKING**: The developer cannot solve any issue but this one.

Non-task and non-question issues that will not be closed by a commit must have one of the following labels:

1. **Invalid**: A wrong issue that should not have been created.
2. **Duplicate**: There is another issue with the same objective.
3. **Wontfix**: Something that is not an error anymore.

## Testing

The protocol to test TerraME includes three steps:

1. Unit tests,
2. Documentation, and
3. Execution tests.

They are described as follows.

### Unit Tests

Unit tests execute all the functions of TerraME and check if all source code lines were executed at least once (in fact, it does not check all lines because there are some source code lines that are ignored by the interpreted and so they need to be ignored by this check also - See [#470](https://github.com/TerraME/terrame/issues/470)). 
These tests are stored in `base/tests`. It contains four folders:

1. core: Basic tests to all functions that do not use database nor graphical interface.
2. database: Tests that need to access external files or databases. For instance, tests that read CSV files need to be stored in this folder.
3. internal: Contains tests related to folder `src/lua`, that do not belong to base package and cannot have source code lines verified.
4. observer: Stores all tests that use observers.

Each of these folders contains two folders, `basic`, with tests that should successfully run, and `alternative`, with tests that should produce errors.

[[Tests|Packages#Tests]]

To run Unit tests, add a configuration Lua file to your current folder with the information about database connection (user, host, and so on), as well 

Create a file to indicate that the test will check if all source code lines were executed. For example, a given file `t.lua` contains:

```lua
lines = true
```

Then run:

```
terrame -color -test t.lua
```

Before running the tests for the first time, it is necessary to import the databases:

```
terrame -import
```

This will fill the MySQL databases necessary to run all tests. 

If it is the first time running these tests, and if there is no config.lua file, before database tests TerraME will open a window where the user can fill database connection parameters that will be saved into a file called `config.lua` in the current folder.

If everything runs fine there will be no red line in the final report. 


For more information about configuration files

### Documentation

Build the documentation again. It will check if all the functions and parameters are correctly documented, as well as run all the examples.

```
terrame -color -doc
```

If everything runs fine there will be no red line in the final report.

### Execution Tests

Execution tests ensure that individual runs of TerraME work properly. It execute TerraME with different arguments and redirect the output to a log file that needs to be compared with a ...

Execution tests basically verify if the files in `src/lua` are correctly implemented, testing TerraME with options like `-doc`, `-test`, `-build`, traceback in scripts with error, and so one.

These tests are stored in folder `test`. This folder contains the following files and folders:

* `commands.lua`: Script that describe all tests to be executed. See below.
* `config`: A set of config files to be used in tests for `-test`.
* `config.lua`: A file with information to connect to a database.
* `log`: Folder with all log files created by the tests.
* `packages`: Folder with a set of packages to be tested. The objective of each package is described in its `description.lua`.
* `remove.lua`: A Lua file that describes the files that need to be removed before executing the tests.
* `run.lua`: A script to run all execution tests.
* `scripts`: A folder with a set of scripts to be executed.

File `commands.lua` contains a set of tables. Each table has another set of tables that describe individual tests. These internal tables might contain a set of parameters:

* `arg`: Additional arguments to the command line.
* `config`: File in folder `config` that will be used in the tests.
* `package`: Name of the package in folder `packages` that will be used.
* `quantity`: Number of observers that will be created in the execution of a script.
* `script`: Refers to a file in the folder `scripts`.

`commands.lua` can also have a boolean variable called `show`. If it is true, then all command lines are shown when executing the tests.

When executing individual tests, the outputs are matched with log files, according to the name of the table. For example, table

```lua
mode = {
    normal = {script = "basic.lua"},
    debug  = {script = "basic.lua", arg = "-mode=debug"},
    strict = {script = "basic.lua", arg = "-mode=strict"},
    quiet  = {script = "basic.lua", arg = "-mode=quiet"},
}
```

will use four log files: `log/mode-normal.log`, `log/mode-debug.log`, `log/mode-strict.log`, and `log/mode-quiet.log`.

```
terrame -color run.lua
```

Each test that uses packages is executed twice. First with the package installed (terrame/bin/packages/...), and then as package stored in the current directory. Both tests will use the same log file.

When comparing the outputs with log files, some lines can be ignored according to their content. These lines are described in function `approximateLine()` in `run.lua`, where it allows an error of a given amount of characters according to some patterns. For example, lines that contain `seconds` might have five different characters.

If everything runs fine there will be no red line in the final report.

## Writing code and Commiting

Whenever one or more lines of a source code file is changed, the client
shows them as uncommited.

Every commit is local. It means that if you remove the root folder after some commits you will loose all the implementation.
After finishing a set of commits that conclude a given job, it is possible to _push_ the commits to Github. It is mandatory
that **only code that passes in all tests should be pushed to Github**.

Commits must refer to a given issue by including #. For example, if one writes:

```
Function '+' implemented. Close #1234.
```

When this commit is pushed into Github, the issue will be automatically closed, and a link in the issue will be created
so one can see the changes in the source code to finish such task.

##Rules for Writing TerraME Source Code

### Lua code

Whenever one or more lines of a source code file is changed, the client
shows them as uncommited.

Every commit is local. It means that if you remove the root folder after some commits you will loose all the implementation.
After finishing a set of commits that conclude a given job, it is possible to _push_ the commits to Github. It is mandatory
that **only code that passes in all tests should be pushed to Github**.

Commits must refer to a given issue by including #. For example, if one writes:

```
Function '+' implemented. Close #1234.
```

When this commit is pushed into Github, the issue will be automatically closed, and a link in the issue will be created
so one can see the changes in the source code to finish such task.

##Rules for Writing TerraME Source Code

# Lua code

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

### C++ Code




