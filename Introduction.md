**This document is under development.**

# An Introduction to TerraME
_Pedro R. Andrade, Tiago G. S. Carneiro, Gilberto Camara_

TerraME is a simulation toolbox that supports three modeling paradigms: system dynamics, cellular automata, and agent-based modeling.
This tutorial provides an introduction to the basic features of TerraME. It presents the main types of TerraME's base package
and how they can work together.
It is important to note that not every type presented here is required to create a model. 
For example, if the model does not have a spatial representation, the concepts
of `Cell`, `CellularSpace`, `Neighborhood`, and `Trajectory` are not necessary.

Readers interested in an introduction to the principles of modeling and simulation should refer to Odum (1983). 
Some useful discussions on spatial dynamic modeling applications include Wesseling et al. (1996), 
Gibson et al. (2000), Kok and Veldkamp (2001), Parker (2001), and Verburg et al. (2004).

Some scripts described in the next sections are presented in parts. 
A full version can be found [here](https://github.com/TerraME/docs-terrame/tree/master/AnIntroductionToTerraME).

## TerraME Framework

The TerraME development framework is presented below. It consists of the following parts:
* **Source code**: Models and scripts are stored as Lua files. Lua is a programming language with extensible semantics designed to support general procedural programming with data description facilities (Ierusalimschy, Figueiredo et al. 1996). It also offers good support for object oriented programming, functional programming, and data-driven programming. 
* **Code editor**: You can choose your favorite editor to write source code. We currently recommend [ZeroBrane](http://www.terrame.org/doku.php#editor), as it is possible to run scripts directly from it.
* **Data**: Geospatial data can be stored in different data sources, such as shapefiles, PostGIS databases, or Web Feature Services (WFS).
* **Geographic Information System (GIS)**: You can use your favorite GIS to manage geospatial data. When working with modeling, GIS are particularly useful for exploratory analysis, image processing, and post-simulation issues.
* **TerraME**: The key part of the whole framework because. It is responsible for reading the source code as well as data, execute the simulation, and display or save the output.

![framework](https://github.com/TerraME/docs-terrame/raw/master/AnIntroductionToTerraME/framework.png)

## Basic Types and Functions

TerraME uses Lua's extensibility mechanisms to include new data types and functions. This section presents the TerraME Modeling Language basic types.
As an introduction to Lua language focused on TerraME modelers, see [Lua for TerraME: A Short IntroductionProgramming in Lua](http://www.terrame.org/lib/exe/fetch.php?media=docs:luaforterrame-ashortintroduction2.pdf) or [Programming in Lua](https://www.lua.org/pil/) for a more general view of the language.
A complete description of each basic type of TerraME can be opened from the Documentation button in the graphical interface
and also [here](http://www.terrame.org/packages/doc/base/doc/index.html).

### Random

[`Random`](http://www.terrame.org/packages/doc/base/doc/files/Random.html) is a type to generate random numbers.
The selected arguments define which statistical distribution is going to be used.
For example, if we want boolean values from a Bernoulli distribution, we only need to define a probability `p`.
We can then get random values by calling `sample`.

```lua
bernoulli = Random{p = 0.4}
print(bernoulli:sample()) -- a random boolean value
```

Other common distributions are:

* Continuous uniform distribution:

```lua
range = Random{min = 3, max = 7}
print(range:sample()) -- a value between 3 and 7
```

* Categorical distribution with probabilities associated to values: 

```lua
gender = Random{male = 0.49, female = 0.51}
print(gender:sample()) -- "male" (49%) or "female" (51%)
```

* Discrete distribution:

```lua
cover = Random{"pasture", "forest", "clearcut"}
print(cover:sample()) -- "pasture", "forest", or "clearcut" (33.33% for each)
```

Calling `sample` is useful along the simulation. However, TerraME has some facilities when creating an initial representation
of the model that avoids calling this function explicitly. Such facilities will be presented along this tutorial.

### Cell

A [`Cell`](http://www.terrame.org/packages/doc/base/doc/files/Cell.html) represents a spatial location, its properties, and its nearness relationships. 
It is assumed that a Cell has homogeneous internal representation.
It means that, given two disjoint points within a given Cell, they will have the same properties.
In TerraME, a Cell is represented as a Lua table that might contain persistent and runtime attributes, as well as functions.
Persistent attributes are loaded from and saved to external sources, such as shapefiles or databases. 
Runtime attributes exist only in during the simulation. 
Functions get the Cell itself as argument and do some user-defined behavior. 
For example, in the code below, we create a `Cell` with three runtime attributes (`cover`, `distRoad`, and `distUrban`) and two functions (`averageDist` and `deforest`). 
In these functions, the name of the first argument of such functions is user-defined, but its value will always be the `Cell` itself.
It is a common procedure to call it `self`.

```lua
mycell = Cell{
    cover = "forest",
    distRoad = 52,
    distUrban = 28,
    averageDist = function(self)
        return (self.distRoad + self.distUrban) / 2
    end,
    deforest = function(self)
        self.cover = "deforested"
    end
}
```

After declaring this `Cell`, we can then use and update its attributes as well as call its functions, such as:

```lua
print(mycell:averageDist()) -- 40.0
mycell.distRoad = mycell.distRoad / 2 -- cut the distance to road by half
print(mycell:averageDist()) -- 27.0

print(mycell.cover) -- "forest"
mycell:deforest()
print(mycell.cover) -- "deforested"
```

Cells can have as many attributes as needed, and there is no restriction on the types of such attributes.
It is also possible to add new attributes and functions after declaring the `Cell`. However, it is recommended to 
declare them in the definition of the `Cell` because it increases
readibility of the source code and speeds up the simulation.
Cells also have additional built-in functions that are going to be presented later in this tutorial.

### CellularSpace and Map

A [`CellularSpace`](http://www.terrame.org/packages/doc/base/doc/files/CellularSpace.html) is a set of Cells representing a given spatial region. The most basic way to create a `CellularSpace` is by defining
its x dimension (`xdim`). As default, its y dimension is equals to the x dimension. For example, in the code below we create
a 10x10 `CellularSpace`.

```lua
space = CellularSpace{
    xdim = 10
}

print(#space) -- 100 Cells
print(type(space:sample())) -- "Cell"
```

When one creates the `CellularSpace` as above, each `Cell` has only three attributes: `x`, `y`, and `id` (its unique identifier).
A model usually needs more attributes. The most simple way to add other attributes to each `Cell` is to define an `instance`
to the `CellularSpace`. It is a `Cell` that contains all the attributes needed. For example, 

```lua
cell = Cell{
    state = Random{"alive", "dead"}
}

space = CellularSpace{
    instance = cell,
    xdim = 30
}
```

Now each `Cell` will have a `state`, which is a sample from the `Random` value defined in the `instance`. We can then
visualize this `CellularSpace` by creating a [`Map`](http://www.terrame.org/packages/doc/base/doc/files/Map.html).  

```lua
map = Map{
    target = space,
    select = "state",
    value = {"alive", "dead"},
    color = {"black", "gray"}
}

map:save("cellularspace-2.png")
```

The output is shown below.

![map](https://github.com/TerraME/docs-terrame/raw/master/AnIntroductionToTerraME/cellularspace-2.png)

When want to observe some value that depends on attributes of the `Cell` that might change
along the simulation, we can use a `function`. In this case, we observe the returning value of
such function. In the example below, we now create a `Cell` that has a `function` called `value`.
This function returns the `state` of the `Cell` multiplied by its `x` location.

```lua
cell = Cell{
    state = Random{min = 1, max = 3},
    value = function(self)
        return self.x * self.state
    end
}

space = CellularSpace{
    instance = cell,
    xdim = 30
}

map = Map{
    target = space,
    select = "value",
    min = 0,
    max = 90,
    slices = 5,
    color = "RdPu"
}
```

![map](https://github.com/TerraME/docs-terrame/raw/master/AnIntroductionToTerraME/cellularspace-3.png)

Note that the minimum value is zero, and not one, which would be expected as Lua tables start with the first position.
In TerraME, the first x position is zero in `CellularSpaces` because usually data from external sources use this value.

`CellularSpaces` can also represent geospatial areas, be saved and recovered from data sources such as shapefiles, PogsGIS databases, or even a Web Feature Service (WFS).
Each entity of a geospatial database (point, line, polygon, or pixel) is loaded as a `Cell` in TerraME.
The example below uses a shapefile called `amazonia` available within base package. This file contains several attributes related to deforestation in the Brazilian Amazonia. 
As it is stored in a package, it can be accessed through [`filePath()`](file:///Applications/terrame.app/Contents/MacOS/packages/base/doc/files/Package.html#filePath).
As we need to plot `amazonia`, we need to set its `xy` value.
TerraME uses `col` and `row` as default attributes to store (x, y) locations.

After declaring `amazonia`, every spatial object within the shapefile is read as a `Cell`.
All attributes stored in the shapefile are now attributes of the `Cell`.
If needed, we can rename some attribute names, such as in the example below, where we rename ``"defor_10"`` to `"defor"`.

```lua
amazonia = CellularSpace{
    file = filePath("amazonia.shp", "base"),
    xy = {"Col", "Lin"},
    as = {defor = "defor_10"}
}

print(#amazonia) -- 590 Cells

Map{    
    target = amazonia,
    select = "defor",
    min = 0,
    max = 1,
    slices = 8,
    color = "RdYlGn", 
    invert = true
}               
```

The output of this script is shown below.

![amazonia](https://github.com/TerraME/docs-terrame/raw/master/AnIntroductionToTerraME/amazonia.png)

### Traversing a CellularSpace

A common procedure when modelling is to apply a function over each `Cell` of the `CellularSpace`.
The most basic procedure is by using `instance`. 
In the code below, `cell` has a function `rain()` that increases its water by one.
As `world` uses `cell` as its instance, it will automatically have a function `rain()`, that
calls `rain()` for each of its cells. In the end of the code below, each `Cell` of the
`world` will have one unit of water.

```lua
cell = Cell{
    water = 0,
    rain = function(self)
        self.water = self.water + 1
    end
}

world = CellularSpace{
    xdim = 20,
    instance = cell
}

world:rain()
```

The code above can also be implemented using second-order functions.
A second-order function is a function that takes another function as an argument.
[`forEachCell()`](http://www.terrame.org/packages/doc/base/doc/files/Utils.html#forEachCell) applies a given function to each cell of the `CellularSpace`.
The code below produces the same output of the previous code.

```lua
world = CellularSpace{
    xdim = 20
}

forEachCell(world, function(cell)
    cell.water = 0
end)

forEachCell(world, function(cell)
    cell.water = cell.water + 1
end)
```

### Neighborhood

Each `Cell` can have one or more neighborhoods to represent its proximity relations. 
A `Neighborhood` is a set of pairs (cell, weight), where cell is a neighbor `Cell` and weight is an optional number representing the relationship's strength.
There are two ways of building a neighborhood in TerraME:

* Creating relations from scratch using [`CellularSpace:createNeighborhood`](http://www.terrame.org/packages/doc/base/doc/files/CellularSpace.html#createNeighborhood);
As default, `createNeighborhood()` creates a Moore neighborhood, connecting each `Cell` to its eight surrounding neighbors. There are other strategies such as `"mxn"`, `"vonneumann"`, and `"diagonal"`.
* Loading an existing neighborhood with [`CellularSpace:loadNeighborhood`](http://www.terrame.org/packages/doc/base/doc/files/CellularSpace.html#loadNeighborhood) using a neighborhood file (with extension "gal", "gpm" or "gwt"), which contains a neighborhood previously created. Package  GPM has function to create neighborhoods from geospatial data that could be used with this function.

The code below creates a von Neumann neighborhood connecting the `Cell` to itself (`self = true`).

```lua
amazonia:createNeighborhood{
    strategy = "vonneumann",
    self = true
}
```

The only argument of `loadNeighborhood()` is a file path. Code below shows an example of how to use this function.

```lua
csCabecaDeBoi = CellularSpace{
    file = filePath("cabecadeboi.shp")
}

csCabecaDeBoi:loadNeighborhood(filePath("cabecadeboi-neigh.gpm"))
```

We can traverse the neighbors of a given cell by using function [`forEachNeighbor()`](http://www.terrame.org/packages/doc/base/doc/files/Utils.html#forEachNeighbor). It gets a `Cell` and a function as argument and applies the function to each of its neighbors. 

```lua
cell = amazonia:sample()

neighForest = 0

forEachNeighbor(cell, function(cell, neigh)
    neighForest = neighForest + neigh.forest
end)
```

### Synchronizing a CellularSpace

When a given process occurs in parallel in space, the changes in a `Cell` in a given time must not affect the process that occur in any other `Cell`.
To handle that, TerraME can keep two copies of a `CellularSpace` in memory.
One stores the past values of the cell attributes, and another stores the current (present) values of the cell attributes.
The model must read the values from the past copy and write to the present copy. 
At the appropriated moment, it will be necessary to [`synchronize`](http://www.terrame.org/packages/doc/base/doc/files/CellularSpace.html#synchronize). the two copies, updating the past copy. 
A `Cell` has a special attribute called `past`, which is a copy of its attribute values in the instant of the last synchronization. 

Figure below shows how synchronization works.
In a given Fire in the Forest model, one forest `Cell` decides whether to burn if some neighbor
is burning. To guarantee that a cell that gets burning in the current time step does not affect other cells,
each `Cell` should read the state of its neighbors in the past and write in the present.
The synchronization must occur in the beginning of each simulation step.
This way, the neighbor's attributes are read-only. The flow of information is always from the neighbors to the central `Cell`.

![synchronize](https://github.com/TerraME/docs-terrame/raw/master/AnIntroductionToTerraME/synchronize.png)

### Event and Timer

TerraME provides two types for building models that take into consideration several process that occurs over time.
These types are [`Event`](http://www.terrame.org/packages/doc/base/doc/files/Event.html) and [`Timer`](http://www.terrame.org/packages/doc/base/doc/files/Timer.html). 
`Event` represents a procedure that is sheduled to be executed in a given time.
`Timer` is a scheduler that manages a queue of `Events` and controls the simulation clock. 

An `Event` is defined by a mandatory argument called `action`.
It is a user-defined function that defines a procedure to be executed when the `Event` is activated.
For example, the code below contains a `Timer` with a single `Event`. Each time
the `Event` is activated, it prints `"Rained"`. The last line of the script calls [`run()`](http://www.terrame.org/packages/doc/base/doc/files/Timer.html#run). 
It gets the final simulation time as argument. Therefore,
the output of this script will contain ten lines, each one with the text `Rained`.

```lua
timer = Timer{
    Event{action = function()
        print("Rained")
    end}
}

timer:run(10)
```

As default, `Events` are executed in the same order they have been defined within the `Timer`.
However, some optional arguments can change this order.
`Events` have three optional arguments: `start`, `period`, and `priority`.
* `start` is a number that defines the first time the event will execute. The default start is one.
* `period` is a positive number that defines the periodicity the `Event` will occur. The default period is one.
* `priority` establishes priorities when two `Events` are scheduled at the same time. They can have string values such as `"high"` or `"verylow"` as well as number values (lower values indicate higher priority). The default priority value is zero.

At each simulation step, a `Timer` gets the next `Event`, updates its internal clock to the instant time registered in the `Event`, and then executes the action.
In the end of its `action`, the `Event` will be scheduled to occur again in the current time plus its `period`.
For example, the script below will have the following outupt: `second` (time 1), `first`, `second`, `third` (time 2), `second` (time 3),
`first`, `second` (time 4).

```lua
timer = Timer{
    Event{start = 2, period = 2, priority = "high", action = function()
        print("first")
    end},
	Event{action = function()
		print("second")
	end},
	Event{start = 2, period = 3, priority = "low", action = function()
		print("third")
	end}
}

timer:run(4)
```

Usually a `Timer` stops in the time passed as argument to `run()`.
However, it might stop if it does not contain any `Event` anymore.
If the `action` of an `Event` returns `false`, it will not be added to the `Timer` again.
For example, the code below should run until time ten, but as the only event returns `false` when the simulation time is greater than one, `timer` will stop in time two.

```lua
timer = Timer{
    Event{action = function(event)
        print("Rained")

        if event:getTime() > 1 then
            return false
        end
    end}
}

timer:run(10)
```

Besides a function, an `Event` can also get as argument an object from other TerraME types.
Each type has a predefined behavior.
For example, when a `Map` is used, it redraw the `Map` each time the `Event` is activated.
When a `CellularSpace` is used, it synchronizes the `CellularSpace` and then calls `execute` if its `instance` has this function.
The example below shows a simulation of rain in each cell along 20 simulation steps. As the observation usually occurs after the processing
of a given time step, `Event` sets automatically the priority of `map` to `verylow`.

```lua
cell = Cell{
    water = 0,
    execute = function(self)
        self.water = self.water + 1
    end
}

world = CellularSpace{
    xdim = 20,
    instance = cell
}

map = Map{
    target = world,
    select = "water",
    min = 0,
    max = 20,
    color = "Blues",
    slices = 5
}

timer = Timer{
    Event{action = world},
    Event{action = map}
}

timer:run(20)
```

## Model

[`Model`](http://www.terrame.org/packages/doc/base/doc/files/Model.html) 
is a concept that encapsulate the parameters and how to instantiate a simulation.
A `Model` has a set of parameters and a function called `init()` to describe how the model is instantiated.
This function gets the model instance as first argument.
All the objects of the `Model` must be created inside this function and
must be stored inside of the model instance itself.
A complete description of Model can be found [here](https://github.com/TerraME/terrame/wiki/Models).
This section describe two basic models using different modelling paradigms: 
System Dynamics and Cellular Automata.

### SIR Model

A [Susceptible-Infected-Recovered](https://en.wikipedia.org/wiki/Compartmental_models_in_epidemiology#The_SIR_model) model describes the spread of an infection. It is a 
System Dynamics model where a population is divided into three stocks: `susceptible`,
`infected`, and `recovered`. These values are parameters of the model that change along
the simulation. Other parameters are read-only: `duration`, `contacts`, `probability`, and
`finalTime`. `SIR` then is declared as a `Model` and have the following default values
for each of its parameters.

```lua
SIR = Model{
    susceptible = 9998,
    infected = 2,
    recovered = 0,
    duration = 2,
    contacts = 6,
    probability = 0.25,
    finalTime = 30,
```

Function `init()` then describes how to initialize the `Model`. First, it creates
a [`Chart`](http://www.terrame.org/packages/doc/base/doc/files/Chart.html) to plot the
three variables that change along the simulation.

```lua
    init = function(self)
        self.chart = Chart{
            target = self,
            select = {"susceptible", "infected", "recovered"},
            color = {"green", "red", "blue"}
        }
```

Then the `Model` needs to initialize two variables, `total` and `alpha`, which is the total size of the 
population and a factor based on the number of contacts and on the probability that one contacted individual becomes sick, respectively.
It is important to declare such variables as `local` in order to avoid such variables to have some side effects
in other simulations.

```lua
        local total = self.susceptible + self.infected + self.recovered
        local alpha = self.contacts * self.probability
```

Finally, the model has a `Timer` with two `Events`, one that describes the dynamics of the model, and the other updates the `Chart`.

```lua
        self.timer = Timer{
            Event{action = function()
                local prop = self.susceptible / total

                local newInfected = self.infected * alpha * prop
                local newRecovered = self.infected / self.duration
                self.susceptible = self.susceptible - newInfected
                self.recovered = self.recovered + newRecovered
                self.infected = self.infected + newInfected - newRecovered
            end},
            Event{action = self.chart}
        }
    end
}
```

This `Model` is implemented in package [sysdyn](http://www.terrame.org/packages/doc/sysdyn/doc/index.html).
With `SIR` implemented, it is possible to simulate it with its default parameters

```lua
SIR:run()
```

It will produce the following outcome:

![sir-1](https://github.com/TerraME/docs-terrame/raw/master/AnIntroductionToTerraME/sir-instance.png)

It is possible to configure and run the `Model` with other parameters. For example, the code below
instantiate `SIR` using `duration` four and `contacts` one.

````lua
instance = SIR{
    duration = 4,
    contacts = 1
}

instance:run()

instance.chart:save("sir-instance.png")
```

(TODO: add figure here)

`SIR` can also be configured using a graphical interface by using `configure`

```lua
SIR:configure()
```

The code above will show the following graphical interface to set the parameters and run the simulation.

(TODO: add figure here)

A common use of a `Model` is to simulate different scenarios to see how the output changes according to a given parameter.
The code below instantiate `SIR` with three values for parameter `duration` to see how it affects the simulation outcomes.
It creates an [`Environment`](http://www.terrame.org/packages/doc/base/doc/files/Environment.html) to put the three instances of `SIR`. This allows the instances of `SIR` to be simulated
at the same time. A `Chart` then is created to visualize how the variable `infected` of the three parameters change
along the simulations. It is necessary to add an `Event` to the `Environment` in order to update the `Chart` after each simulation step. Finally, instead of running each `SIR` instace, we run the `Environment`.

```lua
env = Environment{
    SIR{},
    SIR{duration = 4},
    SIR{duration = 8}
}

clean() -- remove the three Charts previously created by SIR calls

chart = Chart{
    target = env,
    select = "infected"
}

env:add(Event{action = chart})
env:run()
```

The output of these three simulations is shown in the figure below.

![sir-2](https://github.com/TerraME/docs-terrame/raw/master/AnIntroductionToTerraME/sir-scenario.png)

### Conway’s Game of Life using TerraME

Following we present the TerraME code for the [Conway’s Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) model.
The game uses a field of cells, each having eight neighbors.
A cell can be occupied or empty.
The rules for deriving a generation from the previous one are these:
* If an occupied cell has 0, 1, 4, 5, 6, 7, or 8 occupied neighbors, the organism dies (0, 1: of loneliness; 4 to 8: of overcrowding).
* If an occupied cell has 2 or 3 neighbors, the organism survives to the next generation.
* If an unoccupied cell has three occupied neighbors, it becomes occupied.

The code for this `Model` starts by creating a Moore neighborhood. Then it iterates until a final time. At each iteration, it traverses the cell space. For each cell, it applies Conway’s rules. Note that it uses the cell’s past value as input. Then it updates the present value of the cell. Finally, the cell space is synchronised.

```lua
Life = Model{ 
    finalTime = 100,
    dim = 30,
    probability = 0.5,
}



```lua
    init = function(self)
        self.cell = Cell{
            state = Random{alive = self.probability, dead = 1 - self.probability},
            execute = function(cell)
                local alive = 0

                forEachNeighbor(cell, function(_, neigh)
                    if neigh.past.state == "alive" then
                        alive = alive + 1 
                    end 
                end)

                if alive < 2 then -- loneliness
                    cell.state = "dead"
                elseif alive > 3 then -- overpopulation
                    cell.state = "dead"
                elseif alive == 3 then -- reproduction
                    cell.state = "alive"
                end 
            end 
        }
```

Then we create the `CellularSpace` with a Moore neighborhood wrapping the border in order to guarantee
that all the Cells have the same number of neighhors.

```lua
        self.cs = CellularSpace{
            xdim = self.dim,
            instance = self.cell
        }

        self.cs:createNeighborhood{wrap = true}

        self.map = Map{
            target = self.cs,
            select = "state",
            value = {"dead", "alive"},
            color = {"black", "white"}
        }
```

Finally, we need to schedule the `CellularSpace` and the `Map`.

```lua
        self.timer = Timer{
            Event{action = self.cs},
            Event{action = self.map}
        }
    end
}
```

Note the `end` here finalizes function `init()`.

```lua
Life:run()
```

<TODO: add figure here>


The same facilities available for `SIR` model above can also be used for `Life`.

## References

Aguiar, A. P. D., G. Câmara, et al. (2003). Modeling Spatial Relations by Generalized Proximity Matrices. V Brazilian Symposium in Geoinformatics - GeoInfo 2003, Campos do Jordão, SP, Brazil.

Batty, M. (1999). "Modeling urban dynamics through GIS-based cellular automata." Computers, Environment and Urban Systems 23: 205-233.

Briassoulis, H. (2000). Analysis of Land Use Change: Theoretical and Modeling Approaches. Morgantown, PA (EUA), West Virginia University. Phd thesis.

Câmara, G., R. Souza, et al. (2000). TerraLib: Technology in Support of GIS Innovation. II Brazilian Symposium on Geoinformatics, GeoInfo2000, São Paulo.

Carneiro, T. G. S. (2006). Nested-CA: a foundation for multiscale modeling of land use and land change. Image Processing Division. São José dos Campos, INPE. Doctorate Thesis in Computer Science.

Couclelis, H. (1985). " Cellular Worlds - a Framework for Modeling Micro-Macro Dynamics." Environment and Planning A 17(5): 585-596.

Gibson, C. C., E. Ostrom, et al. (2000). "The concept of scale and the human dimension of global change: a survey." Ecological Economic 32: 217-239.

Henzingerz, T. A. I., 11., 1996, Washington. Proceedings... : , 1996 (1996). The Theory of Hybrid Automata. 11th Annual IEEE Symposium on Logic in Computer Science (LICS'96), Washington, IEEE Computer Society.

Hestenes, D. (1987). "Toward a Modeling Theory of Physics Instruction." American Journal of Physics 55(5): 440-454.

Hopcroft, J. E., Ullman, J. D. (1979). Introduction to automanta theory, language and computation, Addison-Wesley.

Ierusalimschy, R. (2003). Programming in Lua, Lua.Org.

Ierusalimschy, R., L. H. Figueiredo, et al. (1996). "Lua-an extensible extension language." Software:

Practice & Experience 26(6): 635-652.

Kok, K. and A. Veldkamp (2001). "Evaluating impact of spatial scales on land use pattern analysis in

Central America." Agriculture Ecosystems & Environment 85(1-3): 205-221. Minsky, L. M. (1967). Computation: finite and infinite machines, Prentice-Hall. Odum, H. T. (1983). Systems Ecology: An Introduction, John Wiley and Sons.

Paker, D. C., T. Berger, and S.M. Manson (2001). Agent-Based Models of Land-Use and Land- Cover Change. Report and Review of an International Workshop, L.R. No.6. Irvine, California, USA.

Parker, D. C., T. Berger, et al. (2002). "Meeting the Challenge of Complexity: Proceedings of the Special Workshop on Agent-Based Models of Land-Use/Land-Cover Change." CIPEC Collaborative Report No. CCR-3. URL: http://www.csiss.org/events/other/agent- based/additional/proceedings.pdf 110.

Parker, D. C., T. Berger, and S. M. Manson (2001). Agent-Based Models of Land-Use and Land- Cover Change. Report and Review of an International Workshop. Irvine, California, USA.

Rosenschein, S. J. and L. P. Kaelbling (1995). "A situated view of representation and control." Artificial Intelligence 73: 149-173.

Russel, S. J., Norvig P. (1995). Artificial Intelligence: A Modern Approach. Nova Jersey, Prentice Hall.

Verburg, P., P. Schot, et al. (2004). "Land use change modeling: current practices and research priorities." GeoJournal 61(4): 309-324.

von Neumann, J. (1966). Theory of self-reproducing automata. Illinois, A.W. Burks.

Wesseling, C. G., D. Karssenberg, et al. (1996). "Integrating dynamic environmental models in GIS:

the development of a Dynamic Modelling language." Transactions in GIS 1: 40-48.

Wolfram, S. (1984). "Cellular automata as models of complexity." Nature 311: 419-424.

Wooldridge, M. J., and Jennings, N. R. (1995). "Intelligent agents: Theory and practice." Knowledge Engineering Review 10(2).

