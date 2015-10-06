# Developing TerraME

## Downloading


## Issues

Every issue must be written in English. As TerraME uses American english, it is recommended to use its grammar. Each issue must belong to one of the four labels below:

1. **Enhancement**: Something that increases the functionalities of TerraME, such as a new type, function, or parameter.
2. **Bug**: An error that must be removed. Usually errors are related to the source code, but they are not limited to. We can have bugs related to data, tests, as well as documentation.
3. **Task**: Something that needs to be done but will not create a new functionality or remove an error. For example, adding a new example or database, adding new tests, improving an algorithm, compiling a new library, building an installer, or updating the documentation.
4. **Question**: An idea that might become a new requisite for the system. Questions cannot belong to the next version to be released: they must belong to a future version.

Each non-question issue must be associated to one or more development labels:

1. **C++**: It involves C++ and/or compilation.
2. **Lua**: It involves files in `base/lua` or `src/lua`.
3. **Test**: It involves files in `base/tests` or `test`.
4. **Data**: It involves files in `base/data` and/or `base/data.lua`.
5. **Documentation**: It involves files in `ludoc`, wiki issues, as well as documentation tags in `base/lua`, including `@usage`.

Finally, every issue might have a priority:

1. **High priority**: This issues must be solved before others that does not have high priority.
2. **BLOCKING**: The developer cannot solve any issue but this one.

Non-task and non-question issues that will not be closed by a commit must have one of the following labels:

1. **Invalid**: A wrong issue that should not be created.
2. **Duplicate**: There is another issue with the same objective.
3. **Wontfix**: Something that is not an error anymore.

## Committing

Commits must refer to a given issue by including #.

## Testing

The protocol to test TerraME includes three steps:

1. Unit tests,
2. Documentation, and
3. Execution tests.

They are described as follows.

### Unit Tests

Unit tests execute all the functions of TerraME and check if all source code lines were executed at least once (in fact, it does not check all lines because there are some source code lines that are ignored by the interpreted and so they need to be ignored by this check also - See [#470](https://github.com/TerraME/terrame/issues/470)). To run Unit tests, add a configuration Lua file to your current folder with the information about database connection (user, host, and so on), as well 

These tests are stored in `base/tests`. This folder contains four folders:
1. core: Basic tests to all functions that do not use database nor graphical interface.
2. database: Tests that need to access external files or databases. For instance, tests that read CSV files need to be stored in this folder.
3. internal: Contains tests related to folder `src/lua`, that do not belong to base package and cannot have source code lines verified.
4. observer: Stores all tests that use observers.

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

If everything runs fine there will be no red line in the final report. For more information about configuration files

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