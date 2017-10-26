# Multiple Simulations
_Pedro R. Andrade, Antonio O. Gomes Jr, Claus Aranha_

**This tutorial is under development. It uses code that will work properly only in the next release of TerraME.**

**This tutorial works with TerraME version 2.0.0-RC5 or greater.**

## Summary

* **<a href="#Intro">Introduction</a>**
* **<a href="#Parameter">Exploring a given parameter</a>**
* **<a href="#Output">Output directory</a>**
* **<a href="#Repetition">Repeating simulations</a>**
* **<a href="#Samde">Automatic calibration</a>**

<a name='Intro'></a>
## Introduction

After implementing a Model and verifying that it works properly, it is usually necessary to execute several
simulations. It allows the modeler to investigate verify if the model always converge to a stable state, the effects of specific parameters of the model, and the calibration process. Package `calibration` provides functionalities to facilitate such experiments.

<a name='Parameter'></a>
## Exploring a given parameter

The type `MultipleRuns` can simulate a given `Model` several times. It has strategies to help de user
to execute multiple simulations according to common modeling necessities. For example, the basic
simulation procedure to analyse one parameter is to explore different values for the given parameter fixing all other parameters. The code below uses the Model [Daisyworld](http://www.terrame.org/packages/doc/sysdyn/doc/files/models.html#Daisyworld) to investigate how `sunLuminosity` affects
the final outcomes of the model. It simulates the model 121 times, using `sunLuminosity` from `0.4` to `1.6`, with `0.01` of step (`0.4`,  `0.41`, `0.42`, ... `1.6`). Note that lower `step` values implies in more simulations and therefore more simulation time. The argument `output` describes the values that need to be collected from the end of each simulation. In the end, an object `mr` is created with all the outputs.

```lua
import("sysdyn")
import("calibration")

mr = MultipleRuns{
    model = Daisyworld,
    parameters = {
        sunLuminosity = Choice{min = 0.4, max = 1.6, step = 0.01},
    },
    output = {"blackArea", "whiteArea", "emptyArea"}
}
```

After that, it is possible to save the output, as shown below. An object of type `MultipleRuns` has an object `output` with all the results. The saved file will have 122 lines because it adds a header.

```lua
mr.output:save("result.csv")
```

It is also possible to plot the output of the simulations in a `Chart` using `sunLuminosity` as `xAxis`. The same `output` object can be used as `target` Note that each point in this `Chart` is the final output of one simulation.

```lua
chart = Chart{
    target = mr.output,
    select = {"blackArea", "whiteArea", "emptyArea"},
    xAxis = "sunLuminosity"
}
```

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/MultipleSimulations/daisy.png">
</p>

<a name='Output'></a>
## Output directory

<a name='Repetition'></a>
## Repeating simulations

<a name='Samde'></a>
## Automatic calibration

Sometimes it is interesting to use an automatic approach to try to get insights related to the parameters of the model.