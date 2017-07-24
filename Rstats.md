# Integration with R

_Pedro R. Andrade_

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

it might ask for a CRAN mirror. Choose one close to your country.

<a name='Running'></a>
## Running RServe

To Run `RServe`, first open `R`. Then execute in the following commands:

```R
require(Rserve)
Rserve()
```

Now R is working as a server. Let it open and switch to TerraME.

<a name='Statistics'></a>
## Basic statistics
