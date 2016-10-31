**This document is being updated oftenly.**

# An Introduction to TerraME
_Pedro R. Andrade, Tiago G. S. Carneiro, Gilberto Camara_

TerraME is a toolbox for spatial dynamical modeling. A spatial dynamic model is a model whose time and locations are independent variables. The outcomes of these models are maps that depict the spatial distribution of a pattern or of a continuous variable. TerraME enables simulation in two-dimensional cellular spaces and using a spatial database for data storage and retrieval. Among the typical applications of TerraME are land change models and hydrological models.

This tutorial provides an introduction to the basic features of TerraME. It presents the basic types of TerraME and how they can work together.

Some scripts are presented in parts. A full version of these scripts can be found [here](https://github.com/TerraME/docs-terrame/tree/master/AnIntroductionToTerraME).

Readers interested in an introduction to the principles of modeling and simulation should refer to (Odum 1983). Some useful discussions on spatial dynamic modeling applications include (Wesseling, Karssenberg et al. 1996; Gibson, Ostrom et al. 2000; Kok and Veldkamp 2001; Parker 2001; Verburg, Schot et al. 2004).

Not every type is required to create a model. For example, if the model does not have a spatial representation, the concepts
of `Cell`, `CellularSpace`, `Neighborhood`, and `Trajectory` are not necessary.

## The TerraME Environment

The TerraME development environment is presented in Figure XX. It consists of the following parts:
* The TerraME interpreter, which is the key part of the whole environment because it is responsible for executing the model source code, written in Lua language.
* TerraView, a Geographic Information System (GIS) application developed over TerraLib for spatial database management (Câmara, Souza et al. 2000). It is used for vector and raster data acquisition, visualization, and analysis. 
* A geospatial database.
* A text editor. You can choose your favorite one, but we currently recommend ZeroBrane, as it is possible to run scripts directly from the editor.

## Basic Types

Lua is a programming language with extensible semantics designed to support general procedural programming with data description facilities (Ierusalimschy, Figueiredo et al. 1996). It also offers good support for object oriented programming, functional programming, and data-driven programming. 
TerraME uses Lua's extensibility mechanisms to include new data types and functions. This section presents the TerraME Modeling Language basic types.
As an introduction to Lua language focused on TerraME modelers, see [Lua for TerraME: A Short IntroductionProgramming in Lua](http://www.terrame.org/lib/exe/fetch.php?media=docs:luaforterrame-ashortintroduction2.pdf) or [Programming in Lua](https://www.lua.org/pil/) for a more general view of the language.
A complete description of each basic type of TerraME can be opened from the Documentation button in the graphical interface
and also [here](http://www.terrame.org/packages/doc/base/doc/index.html).

### Random

`Random` is a type to generate random numbers.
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

### Cell

A Cell represents a spatial location, its properties, and its nearness relationships. 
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

### CellularSpace

A `CellularSpace` is a set of Cells representing a given spatial region. The most basic way to create a `CellularSpace` is by defining
its x dimension (`xdim`). As default, its y dimension is equals to the x dimension. For example, in the code below we create
a 100x100 `CellularSpace`.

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

Note that we use [Random](http://www.terrame.org/packages/doc/base/doc/files/Random.html) values to represent some of the
attributes.

```lua
cell = Cell{
	state = Random{"alive", "dead"}
}

space = CellularSpace{
	instance = cell,
	xdim = 10
}

```

Now each `Cell` will have a `state`, which is a sample from the `Random` value defined in the `instance`. We can then
visualize this `CellularSpace` by creating a `Map`. 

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

```lua
cell = Cell{
    state = Random{min = 1, max = 3},
    init = function(cell)
        cell.value = cell.x * cell.state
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
We decided to have zero as first x position in `CellularSpaces` because usually data from external sources use
this value.

`CellularSpaces` can also represent geospatial areas, be saved and recovered from data sources such as shapefiles, PogsGIS databases, or even a Web Feature Service. Each entity of a geospatial database (point, line, polygon, or pixel) is loaded as a `Cell` in TerraME.

```lua
cabecaDeBoi = CellularSpace{
	file = filePath("cabecadeboi.shp", "base"),
	xy = {"Col", "Lin"},
	as = {height = "height_"}
}

print(#cabecaDeBoi) -- 10201 Cells

```

The example in Figure XX uses a shapefile called `cabecadeboi` available within base package. This file contains the terrain digital model (TDM) of a village in Minas Gerais state, Brazil. It is used in several examples in this tutorial.

### Map

```lua
Map{
    target = cs,
    select = "height",
    min = 0,
    max = 260,
    slices = 8,
    color = "Grays"
}

map:save("height.png")
```

It is possible to define additional attributes of the `CellularSpace` using an argument called `instance`. This argument is a `Cell` that describe the attributes and functions a `Cell` will have.


```lua
cell = Cell{
}

cs = CellularSpace{
    xdim = 10,
	instance = cell
}

```

### Traversing a CellularSpace

TerraME provides mechanisms for traversing a cellular space. A second-order function (a function that has a function as an argument): forEachCell(cs, function()) applies a given function to each cell of the cellular space. This function enables the use of different rules in a cellular space.
Figure 4.7 shows an example of the use of the forEachCell function in the cellular space csCabecaDeBoi, where there is constant rain (2 mm/hour) during 10 hours. At the end of each iteration, the cell space must be synchronized (this is explained in section 4.5).

It is possible to avoid calling `forEachCell` explicitly by defining an `instance` to the `CellularSpace`...


A Cell has a special attribute called `past`, which is a copy of all cell attribute values in the instant of the last synchronization. 

For example, Figure 4.1 shows the command “if the cell cover attribute is abandoned land during 10 years then the cover value transit to secondary forest”. 

```lua
if cell.cover == "abandoned" and cell.latency >= 10 then
    cell.cover = "secFor"
end

-- Rule for simulating rain
cell.water = cell.past.water + 2
```

Figure 4.1 also shows a rule for simulating rain in a cell, which adds 2mm of water to the past amount of water. In general, dynamic models read values in the past and write values in the present.


### Neighborhood

The current TerraME version has tools to create a CellularSpace directly within a geographical database. 

```lua
csCabecaDeBoi:createNeighborhood{
    strategy = "moore"
}
```

Each cell has one or more neighborhoods to represent its proximity relations. A Neighborhood is a set of pairs (weight, cell), where cell is a neighbor Cell and weight is a real number representing the strength of this relationship. There are two ways of creating a neighborhood in TerraME:
* By using the createNeighborhood function;
* By loading an existing neighborhood, which can be done using `loadNeighborhood()` with a neighborhood file (“.gal”, “.gpm” or ".gwt" extensions), which contains a neighborhood previously created and saved by the TerraView application;

```lua
for time = 1, 10 do forEachCell(csCabecaDeBoi, function(cell)
cell.soilWater = cell.past.soilWater + 2 end)
     csCabecaDeBoi:synchronize()
end
```

As default, `createNeighborhood()` creates a Moore neighborhood (`strategy = "moore"`) that comprises the eight cells surrounding a central cell. TerraME also provides other strategies such as:
* `"3x3"` - A 3x3 (Couclelis) Neighborhood.
* `"coord"` - A bidirected relation between two CellularSpaces connecting Cells with the same (x,y)
coordinates.
* "function" - A bidirected relation between two CellularSpaces connecting Cells with the same (x,y) coordinates.
* `"mxn"` - A MxN (columns x rows) Neighborhood within the CellularSpace or between two CellularSpaces if target is used.
* `"vonneumann"` - A von Neumann (rook) Neighbourhood

Neighborhoods can also be created using a TerraME package called GPM. The parameter of loadNeighborhood function is a file path (for example, "c:\\gpm_file.gal"). Figure 4.8 show an example of the use this function.

```lua
csCabecaDeBoi = CellularSpace{
-- ...
}

-- Loads a neighborhood GPM of the file
csCabecaDeBoi:loadNeighborhood("c:\\neighborhood.gal")
```

Figure 4.8 – An example of neighborhood loading.
We can operate on the neighbors of each cell using the function forEachNeighbor(cell, function(), index), as shown in Figure 4.9. forEachNeighbor receives a function as parameter and traverses the i-th neighborhood of a Cell applying this function to all cells in it. The index parameter is the same to index parameter of the function that create a neighborhood. Therefore, this parameter is defined as “1” by default of the TerraME.
In Figure 4.9, the index parameter has been defined as “v1”. The variable weight received as parameter registers the intensity of the neighborhood relationship between the cell and its current neighbor. In this simple example, the weight of all neighbors of each cell is printed.

### Synchronizing a CellularSpace

TerraME keeps two copies of a cellular space in memory: one stores the past values of the cell attributes, and another stores the current (present) values of the cell attributes. The model equations must read (the right side of the equation rules) the attribute values from the past copy, and must write (the left side of the equation rules) the attributes values to the present copy of the cellular space. At the appropriated moment, it will be necessary to synchronize the two copies of the cellular space, copying the current attribute values to the past copy of the cellular space. Figure 4.10 shows how synchronization works.

Figure 4.10 – Synchronizing a cellular space.

The synchronization should occur after each simulation step which effects should influence the present and future behavior of the model. For example, in the “Game of Life” source code, Figure 4.11, after the
traversal of all cells, we have a “present” cellular space which is different from the “past” cellular space. Before the next iteration, it is necessary to synchronize the cell spaces. As a good modeling practice, in a neighborhood based rule, the modeler should only update the attributes of the central cell. The neighbor’s attributes are read-only. The flow of information is always from the neighbors to the central cell.

### Trajectory

Trajectories are useful to reproduce spatial patterns or represent process preferential directions (anisotropy). This function is also useful to define change suitability surfaces, which associate each Cell to a real number that indicates how prone the Cell is to specifics types of change (forest to pasture, pasture to abandonment, pasture to urban, etc).
A trajectory function is defined by three parameters:
* A CellularSpace over which the trajectory will take place;
* A function that includes cells in the trajectory;
* A function that orders the cells included in the trajectory.
The first function receives a Cell as parameter and returns a Boolean value (true or false). It is used to filter the Cells. If this function returns true, the cell is included in the trajectory. The second function receives two Cell values as parameters and returns true if the first one is greater than the second. If the second function is not defined, the Cells are traversed from North to the South and from West to the East. If both functions are not defined, all Cells are included in the trajectory.
Figure 4.12 shows an example of trajectory function useful to simulate the deforestation process. A trajectory over the CellularSpace (csQ) is defined by two functions. The first function select only cells whose land cover is “forest”. The second sorts the Cells according to their distance to the nearest road, making Cells closer to roads more suitable to change. Figure 4.13 illustrates two different trajectories, the former is defined as in Figure 4.12, and the latter has a different ordering function: “function( c1, c2) return c1.distUrbanCenter < c2.distUrbanCenter; end”.Lightgraycellsaretraversedbeforedark gray cells.

### Event and Timer

TerraME provides two types for building models that take into consideration several process that occurs over time.
These types are `Event` and `Timer`.
A Timer is a scheduler which maintains a queue Events to control the simulation clock. 

An Event represents a time instant when the simulation engine must execute some computation for the modeler.
Events are inserted in Timer in the same order they have been defined.
However, inside the Timer they might be reordered according to their periods and priorities.

An Event is defined by a mandatory argument called `action` and three optional arguments: `start`, `period`, and `priority`. The time property defines the next instant of time (in the simulation clock) when the event must occur. The period property defines the periodicity in which the event must occur. The priority property is used to decide which event must occur first when two events have the same value for the time property. The default priority value is 0 (zero). Smaller values have higher priority. A action is a user defined function whose parameter is the temporal vent that has caused its execution. Figure 9.1 presents an Event that must occur at the second 85, repeat every second, has priority equal to –1, and which action prints the simulation time in the screen, executes the automaton "rain", and prints the word "Rained" in the screen.

```lua
Event{time= 85, period = 1, priority = -1, action = function(event)
	print(event:getTime())
	rain:execute(event)
	print("Rained")
	return false
end}
```

When a Timer is executed, it keeps running until there are no Events inside it. At each simulation step, a Timer pops the pair on the top of its internal queue, updates its internal clock to the instant time registered in pair Event and, then, executes the action. The “action(Event)Boolean” function always returns a Boolean value. If the returned value is true, the Event.time property will be calculated as Event.time = Event.time + Event.period and the Event will be re-inserted in Timer queue. This way, the Event will happen again in the future. If the returned value false, the Event will be discarded. The default return value is true. Figure 9.2 shows an example of Timer which runs from the time 0 to the time 10 and prints the sequence 0, 0.5, 1, 1.5, 2, ..., 8.5, 9, 9.5, 10 on the screen. If one changes the action function to return false, the Timer will run just once and print only the number 0 on the screen.

```lua
clock = Timer{
Event{ time = 0, period = 0.5, action = function(event)
print(event:getTime()) end}
}
clock:execute(10)
```

When executed, the code shown in Figure 9.3 prints the numeric sequence 0, 1, 2, 3, 3, 3.5, 4, 4, 4.5, 5, 5, 5.5, 6, 6, 6.5, 7, 7, 7.5, 8, 8, 8.5, 9, 9, 9.5, 10 on the screen. In the instants 0, 1 and 2 just the action from the first pair runs. From the instant 3 to 9 the first action runs once and the second action runs twice. In the instant 10, just the first action runs and the simulation finishes.

### Environment



### Model

## Examples of models in TerraME

Three basic models using different modelling paradigms: System Dynamics, Cellular Automata, and Agent-based Modeling.

### SIR Model

```lua
SIR = Model{
    susceptible = 9998,
    infected = 2,
    recovered = 0,
    duration = 2,
    contacts = 6,
    finalTime = 30,
    probability = 0.25,
    init = function(model)
        model.chart = Chart{
            target = model,
            select = {"susceptible", "infected", "recovered"},
            color = {"green", "red", "blue"}
        }

        model.timer = Timer{
            Event{action = function()
                local total = model.susceptible + model.infected + model.recovered
                local prop = model.susceptible / total

                local newInfected = model.infected * model.contacts * model.probability * prop
                local newRecovered = model.infected / model.duration
                model.susceptible = model.susceptible - newInfected
                model.recovered = model.recovered + newRecovered
                model.infected = model.infected + newInfected - newRecovered
            end},
            Event{action = model.chart}
        }
    end
}
```

It is important to declare such variables as `local` in order to avoid such variables to have some side effects
in other simulations.

```lua
SIR:run()

instance = SIR{}

instance:run()

instance.chart:save("sir-instance.png")
```

We can then save the output of the model.

![sir-1](https://github.com/TerraME/docs-terrame/raw/master/AnIntroductionToTerraME/sir-instance.png)

We might then want to simulate different scenarios to see how the output changes according to a given parameter.

```lua
env = Environment{
    SIR{},
    SIR{duration = 4},
    SIR{duration = 8}
}

clean()

chart = Chart{
    target = env,
    select = "infected",
}

timer = Timer{
    Event{action = chart}
}

env:add(timer)

env:run()

chart:save("sir-scenario.png")
```

The output of these three simulations is shown in the figure below.

![sir-2](https://github.com/TerraME/docs-terrame/raw/master/AnIntroductionToTerraME/sir-scenario.png)


### Conway’s Game of Life using TerraME

Following we present the TerraME code for the Conway’s Game of Life. The game uses a field of cells, each having eight neighbors. A cell can be occupied or empty. The rules for deriving a generation from the previous one are these:
* If an occupied cell has 0, 1, 4, 5, 6, 7, or 8 occupied neighbors, the organism dies (0, 1: of loneliness; 4 to 8: of overcrowding).
* If an occupied cell has 2 or 3 neighbors, the organism survives to the next generation.
* If an unoccupied cell has three occupied neighbors, it becomes occupied.
The code shown in Figure 4.11 starts by creating a Moore neighborhood. Then it iterates until a final time. At each iteration, it traverses the cell space. For each cell, it applies Conway’s rules. Note that it uses the cell’s past value as input. Then it updates the present value of the cell. Finally, the cell space is synchronised.

```lua
init = function(model)
    model.cell = Cell{
        state = Random{alive = model.probability, dead = 1 - model.probability},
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
    model.cs = CellularSpace{
        xdim = model.dim,
        instance = model.cell
    }

    model.cs:createNeighborhood{wrap = true}

    model.map = Map{
        target = model.cs,
        select = "state",
        value = {"dead", "alive"},
        color = {"black", "white"}
    }
```

Finally, we need to schedule the `CellularSpace` and the `Map`:

```lua
    model.timer = Timer{
        Event{action = model.cs},
        Event{action = model.map}
    }
end
```

Note the `end` here to finalize function `init()`.

```lua
Life = Model{ 
    finalTime = 100,
    dim = 30,
    probability = 0.5,
    init = init
}

Life:run()
```

### Spatial Predator-prey Model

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

