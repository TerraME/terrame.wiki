# Integration with R

_Pedro R. Andrade, Pedro O. Costa_

**This tutorial was tested with TerraME 2.0.0-RC5 and R 3.4.0.**

**This tutorial is under development. It uses code that will work properly only in the next release of TerraME.**

## Summary

* **<a href="#Intro">Introduction</a>**
* **<a href="#Installing">Installing R and Rserve</a>**
* **<a href="#Running">Running Rserve</a>**
* **<a href="#Statistics">Basic statistics</a>**
* **<a href="#Advanced">Executing R commands</a>**

<a name='Intro'></a>
## Introduction

It is possible to execute [R](http://www.r-project.org) functionalities within TerraME. Basic functionalities can be accessed using TerraME functions, but it is possible to execute R commands directly. This tutorial describes how to use R within TerraME.

<a name='Installing'></a>
## Installing R and Rserve

The steps described in this session need to be execute only to create the environment. If you have already
executed it (or when you will connect to a server in another machine), it is not necessary
to execute its steps. First [download R](https://cran.r-project.org/mirrors.html) and install it. Then, run R and install `Rserve`
by executing the following command:

```R
install.packages("Rserve")
```

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/Rstats/rstats-install-rserve-command.png">
</p>

If you do not have permission to install a package on R installation directory, it will ask if you want to use a personal library:

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/Rstats/rstats-install-rserve-personal.png">
</p>

Answer Yes. It will then suggest a location for it:

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/Rstats/rstats-install-rserve-personal-location.png">
</p>

Answer Yes as well. After that, R might ask for a CRAN mirror, as shown below. Choose your country (or a closer one) or `0-Cloud` and then press OK.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/Rstats/rstats-install-rserve-mirror.png">
</p>

After selecting the mirror, `Rserve` will be installed and the output will be similar to the figure below:

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/Rstats/rstats-install-rserve-installed.png">
</p>

<a name='Running'></a>
## Running Rserve

To Run `Rserve`, first open `R`. Then execute in the following commands:

```R
require(Rserve)
Rserve()
```

The output will be similar to the figure below:

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/Rstats/rstats-install-rserve-running.png">
</p>

Now R is working as a server. Let it open and switch to TerraME.

<a name='Statistics'></a>
## Basic statistics

To execute a statistical analysis, first it is necessary to install package `rstats` from the graphical interface.
Then it is necessary to load the package.

```lua
import("rstats")
```

To start a connection with R, just create an instance of `Rserve`. This object is usually called `R`, but you can choose another name.

```lua
R = Rserve{}
```

Let us now read some data from a shapefile to execute a statistical analysis. The code below declares `amazonia`, a `CellularSpace` from `amazonia.shp` within base package.

Read amazonia shape and do some statistical analysis printing the output. Show the error in TerraME when Serve is not running.

```lua
amazonia = CellularSpace{
    file = filePath("amazonia.shp"),
}
```

Using `amazonia`, let us execute a linear regression using attribute `prodes_10` as response and `distroads`,  `protected`, and `distports` as terms.

```lua
result = R:lm{
    data = amazonia,
    response = "prodes_10",
    terms = {"distroads", "protected", "distports"}
}

print(result)
```

The following result will be shown:

```lua
{
    22.433773199025,      -- intercept
    -8.7823791788271e-05, -- distroads
    -11.950298484846,     -- protected
    -4.7008135934568e-06  -- distports
}
```

If it cannot connect to `Rserve`, an error such as the one below will be shown:

```
Error: attempt to read past end of buffer
Stack traceback:
    File 'lm.lua', line 15, in call to function 'lm'
```

<a name='Advanced'></a>
## Executing R commands

If needed, it is possible to execute `R` commands directly. To execute a statistical
analysis over some data, it is necessary to first send the data to R. The code below
declares a variable `amaz` in R that has the content of `amazonia` variable in TerraME.

```lua
R = Rserve{}

amazonia = CellularSpace{
    file = filePath("amazonia.shp"),
}

R.amaz = amazonia
```

After that, it is possible to call R functions using `Rserve` connection. The function can
be called directly from `R` object. For example, the following code computes the sum of column `protected`.

```lua
print(R:sum("amaz[, 'protected']"))
```

The code above is just a syntax sugar for the following command:

```lua
print(R:evaluate("sum(amaz[, 'protected'])"))
```


