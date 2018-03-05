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

After implementing a `Model` and verifying that it works properly, it is usually necessary to execute experiments through several
simulations. This process allows the modeler to investigate if the model always converge to a stable state, the possible effects of specific parameters of the model, as well as calibrating the model to better fit real data. Package `calibration` provides functionalities to facilitate achieving such objectives.

<a name='Parameter'></a>
## Exploring a given parameter

Type `MultipleRuns` can simulate a given `Model` several times. It has strategies to help de user
to execute multiple simulations according to ordinary modeling necessities. For example, one of the basic
simulation procedures is to explore different values for the given parameter leaving all other unchanged.
The code below uses the Model [Daisyworld](http://www.terrame.org/packages/doc/sysdyn/doc/files/models.html#Daisyworld) to investigate how `sunLuminosity` affects
the final outcomes of the model. It simulates the model 121 times, using `sunLuminosity` from `0.4` to `1.6`, with `0.01` of step (`0.4`,  `0.41`, `0.42`, ..., `1.6`). Note that lower `step` values implies in more simulations and therefore more execution time. In the end, an object `mr` is created with all the outputs of all simulations.

```lua
import("sysdyn")
import("calibration")

mr = MultipleRuns{
    model = Daisyworld,
    parameters = {
        sunLuminosity = Choice{min = 0.4, max = 1.6, step = 0.01},
    }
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

When working with models that use random numbers, it is necessary to repeat the simulations in order to investigate whether
they always converge to a stable state. `MultipleRuns` has an argument `repetition` to indicate the amout of times
a given simulation must be repeated. As default, it only executes once. The source code below executes model
[`Fire`](http://www.terrame.org/packages/doc/ca/doc/files/models.html#Fire)
from package `ca`, simulating different values for `empty` argument, and repeating each of them five times. The function
`summary` executes in the end of the repetitions of a given simulation. In this case, it computes the average
value of `forest` in the end of the simulation.

```lua
import("ca")
import("calibration")

mr = MultipleRuns{
    model = Fire,
    repetition = 5,
    parameters = {
        empty = Choice{min = 0.2, max = 1, step = 0.05},
        dim = 30
    },
    forest = function(model)
        return model.cs:state().forest or 0
    end,
    summary = function(result)
        local sum = 0

        -- each value of result.forest is obtained from the function above
        forEachElement(result.forest, function(_, value) 
            sum = sum + value
        end)

        return {average = sum / #result.forest}
    end
}
```

Finally, it is possible to plot the result of the averages, as shown below:

```lua
chart = Chart{
    target = mr.summary,
    select = "average",
    label = "average in the end",
    xAxis = "empty",
    color = "red"
}
```

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/MultipleSimulations/fire.png">
</p>

<a name='Samde'></a>
## Automatic calibration

Sometimes it is interesting to use an automatic approach to try to get insights related to the parameters of the model.

