# Multiple Simulations
_Pedro R. Andrade, Antonio O. Gomes Jr, Claus Aranha_

**This tutorial works with TerraME version 2.0.0-RC5 or greater.**

## Summary

* **<a href="#Intro">Introduction</a>**
* **<a href="#Parameter">Exploring a given parameter</a>**
* **<a href="#Repetition">Repeating simulations</a>**

<a name='Intro'></a>
## Introduction

After implementing a Model and verifying that it works properly, it is usually necessary to execute several
simulations. It allows the modeler to investigate verify if the model always converge to a stable state, the effects of specific parameters of the model, and the calibration process. Package `calibration` provides functionalities to facilitate such experiments.

<a name='Parameter'></a>
## Exploring a given parameter


```lua
import("sysdyn")
import("calibration")

local m = MultipleRuns{
    model = Daisyworld,
    parameters = {
        sunLuminosity = Choice{min = 0.4, max = 1.6, step = 0.01},
    },
    output = {"blackArea", "whiteArea", "emptyArea"}
}
```

After that, it is possible to plot the output of the simulations in a `Chart`. Note that each point in this `Chart` is the final output of one simulation.

```lua
chart = Chart{
    target = m.output,
    select = {"blackArea", "whiteArea", "emptyArea"},
    xAxis = "sunLuminosity"
}
```

<a name='Repetition'></a>
## Repeating simulations
