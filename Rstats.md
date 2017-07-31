# Integration with R

_Pedro R. Andrade_

**This tutorial works with TerraME version >= 2.0.0-RC5 and R version >= 3.4.0.**

**This tutorial is under development. It uses code that will work properly only in the next release of TerraME.**

## Summary

* **<a href="#Intro">Introduction</a>**
* **<a href="#Installing">Installing R and RServe</a>**
* **<a href="#Running">Running RServe</a>**
* **<a href="#Statistics">Basic statistics</a>**

<a name='Intro'></a>
## Introduction

This tutorial describes how to use R within TerraME.

<a name='Installing'></a>
## Installing R and RServe

The steps described in this session need to be execute only to create the environment. If you have already
executed it (or when you will connect to a server in another machine), it is not necessary
to execute its steps.

First step: [download R](https://cloud.r-project.org/)

Second step: run R and install "RServe"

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
## Running RServe

To Run `RServe`, first open `R`. Then execute in the following commands:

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

Read amazonia shape and do some statistical analysis printing the output. Show the error in TerraME when Serve is not running.
