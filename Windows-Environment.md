# Setting up Windows Environment

## 1) Install TerraME

The latest version of TerraME is 2.0-beta-2 (Released on 17 May 2016). It has installers for Windows and Mac and must be compiled in Linux. [Download TerraME](https://github.com/TerraME/terrame/releases)

After installing the TerraME, add `C:\TerraME\bin` to your PATH environment.

## 2) Install PostgreSQL/PostGIS

PostGIS is a spatial database extension for PostgreSQL, a Database Management System (DBMS). TerraME allows working with PostGIS databases easily. This page describes how to install the [PostGIS](https://github.com/TerraME/terrame/wiki/Postgis) that is currently used for the automatic tests.

## 3) Install ANSICON

ANSICON provides ANSI escape sequences for Windows console programs. It provides much the same functionality as ANSI.SYS does for MS-DOS. [Download ANSICON](https://github.com/adoxa/ansicon/releases)

Add x86 (if your OS is 32-bit) or x64 (if 64-bit) to your PATH, or copy the relevant files to a directory already in the PATH.

Alternatively, use option -i (or -I, if permitted) to install it permanently, by adding an entry to CMD.EXE's AutoRun registry value (current user or local machine, respectively).

## 4) Add links to TerraME repository

A junction (soft link) can link directories located on different local volumes on the same computer. Any changes to that directory are instantly visible to applications that access it through the soft links that reference it. The code below is used to create a junction

```sh
MKLINK /J "output directory" "input directory" 
```
Note that the 'output directory' can't exist on disk.

Assuming that installation of TerraME is already done (step 1), delete this following directories and create a link between installed TerraME and GitHub repository:

* C:\TerraME\bin\lua
* C:\TerraME\bin\packages\base
* C:\TerraME\bin\packages\terralib
* C:\TerraME\bin\packages\luadoc

The following examples create a link between installed TerraME and GitHub repository:

```sh
MKLINK /J "C:\TerraME\bin\lua" "C:\Users\Heitor\Documents\terrame\src\lua"
MKLINK /J "C:\TerraME\bin\packages\base" "C:\Users\Heitor\Documents\terrame\packages\base"
MKLINK /J "C:\TerraME\bin\packages\terralib" "C:\Users\Heitor\Documents\terrame\packages\terralib"
MKLINK /J "C:\TerraME\bin\packages\luadoc" "C:\Users\Heitor\Documents\terrame\packages\luadoc"
```

## 3) Tests 

### Config file

It is possible to run only part of the tests, or configure parts of its execution, using a file that might contain optional variables. The code below shows an example of a config file named `test.lua`:

```lua
log = "win"
lines = true
```

### Databases

Database tests require external files or connections to a DBMS. When the tests use a database connection, they might use file config.lua through getConfig() (see Utils) to get information about how to connect to a database. Note that config.lua must be placed in the same directory TerraME will be executed for testing the package. Using this strategy guarantees that the tests could be run in different DBMSs or even in different machines without needing to change the test files. An example of config.lua is shown below:

```lua
user = "postgres"
password = "postgres"
drop = true
```

See [TerraME tests](https://github.com/TerraME/terrame/wiki/Packages#Tests) for more details:

## 4) Executing tests

The command to test a package is:

```sh
terrame -package pkg -test
```

If package pkg is installed then TerraME runs its tests. If not, then TerraME checks if there is a local directory with this name storing the package. If directory tests does not exist when this command is run then TerraME will automatically create the directory and files according to the source code of the package. It fills each file with test functions, indicating where the modeler should define the tests. The code below shows an example of the command to test TerraME `base` package using a config file named `test.lua`, note that if you do not specify the package to be tested, by default will be tested the `base` package.

```sh
terrame -test test.lua
```

It is also possible to add -color in order to have a coloured output, which helps to find errors:

```sh
terrame -color -package pkg -test
```

Under Mac and Linux, such colors are automatic in the terminal. Under Windows, you must install a software such as ansicon. To install it, just download, enter in the directory x64 or x86, according to your computer spec, and then run ansicon -i.

The following examples perform tests with the `base` and `terralib` packages using ansicon colors:

```sh
terrame -color -package base -test test.lua
terrame -color -package terralib -test test.lua
```

## 5) Creating package documentation

The documentation of TerraME is written using a slightly changed version of LuaDoc. Every non-local function of the package must be documented. The code below shows an example of the command to create a package documentation:

```sh
terrame -color -package pkg -doc
```

The documentation of `base` and `terralib` packages can be created, in the following way:

```sh
terrame -color -package base -doc
terrame -color -package terralib -doc
```
