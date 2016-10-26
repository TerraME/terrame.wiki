# An Introduction to TerraME

TerraME is toolbox for spatial dynamical modeling. A spatial dynamic model is a model whose time and locations are independent variables. The outcomes of these models are maps that depict the spatial distribution of a pattern or of a continuous variable. TerraME enables simulation in two-dimensional cellular spaces and using a spatial database for data storage and retrieval. Among the typical applications of TerraME are land change models and hydrological models.

This tutorial provides an introduction to the basic features of TerraME. Readers interested in an introduction to the principles of modeling and simulation should refer to (Odum 1983). Some useful discussions on spatial dynamic modeling applications include (Wesseling, Karssenberg et al. 1996; Gibson, Ostrom et al. 2000; Kok and Veldkamp 2001; Parker 2001; Verburg, Schot et al. 2004).

## The TerraME Environment
The TerraME development environment is presented in Figure 3.1. It consists of the following parts:
* The TerraME interpreter, which is the key part of the whole environment because it is responsible for executing the model source code, written in the TerraME modeling language (a Lua language extension), and also for calling functions in the TerraME framework.
* The TerraME framework, a set of modules written in C++ that provides functions and classes for spatial dynamical modeling. It also links to TerraLib spatial databases.
* TerraView, a Geographic Information System (GIS) application developed over TerraLib C++ library for spatial database management (Câmara, Souza et al. 2000). It is used for vector and raster spatio- temporal data acquisition, visualization, and analysis.
* A text editor, as the Crimson2, Notepad++3, or an Integrated Development Environment (IDE) like Eclipse4, which provide highlight syntax for Lua programming language (Ierusalimschy, Figueiredo et al. 1996) and thus for the TerraME model source code.


## Basic Types
This section presents the TerraME Modeling Language basic commands and mechanisms for multiple scale spatial dynamic model representation and simulation.

Lua is a programming language with extensible semantics designed to support general procedural programming with data description facilities (Ierusalimschy, Figueiredo et al. 1996). It also offers good support for object- oriented programming, functional programming, and data-driven programming. Being an extension language, Lua has no notion of a “main” program: it only works embedded in a host client. This host program can invoke functions to execute a piece of Lua code, can write and read Lua variables, and can register C functions to be called by Lua code. By using C functions, Lua can be augmented to cope with a wide range of different domains, thus creating customized programming languages sharing a syntactical framework (Ierusalimschy 2003). TerraME uses Lua's extensibility mechanisms to include new data types and functions. As an introduction to Lua language focused on TerraME modelers, see “Lua for TerraME: A Short Introduction” (available at TerraME web page) or “Programming in Lua” for a more general view of the language.

##  The Cell type
A Cell represents a spatial location, its properties, and its nearness relationships. A Cell is a table that includes persistent and runtime attributes. The persistent attributes are loaded from and saved to the database. The runtime attributes exist only in memory during the model execution. A Cell value has a special attribute called past, which is a copy of all cell attribute values in the instant of the last change. For example, Figure 4.1 shows the command “if the cell cover attribute is abandoned land during 10 year then the cover value transit to secondary forest”. The Figure 4.1 also shows a rule for simulating rain in a cell, which adds 2mm of water to the past amount of water. In general, dynamic models read values in the past and write values in the present.

```lua
cell = Cell{
    cover = "forest",
    latency = 10
}

if cell.cover == "abandoned" and cell.latency >= 10 then
    cell.cover = "secFor"
end

-- Rule for simulating rain
cell.water = cell.past.water + 2
```

## CellularSpace
A CellularSpace is a multivalued set of Cells. Nowadays, most spatially-explicit modeling platforms supports the concept of regular cellular space (RCS) for space representation, i. e., a regular two-dimensional grid of multi-valued cells grouped into neighborhoods, where the dynamic model rules operate and possibly change cells attribute values. Nevertheless, to minimize border effects and cell attributes aggregation problems which are dependent on the model chosen grid resolution (von Neumann 1966; Couclelis 1985), as shown in Figure 4.2, TerraME implements the concept of irregular cellular space (ICS) purposed in (Batty 1999).

```lua
csCabecaDeBoi = CellularSpace {
     file = filePath("cabecadeboi.shp", "base")
}
```

The example of Figure 4.4 is uses a database called “CabecaDeBoi” available from the TerraME site. This database contains the terrain digital model (TDM) of a village in Minas Gerais state, Brazil. It is used in several models examples in this tutorial. The host and the database values indicate where the input data is stored. The dbType value identifies the database management system (MySQL, ADO, etc). The layer and theme values are the names of the TerraLib database layer and theme used as input data. A layer is a container of data in TerraLib. A theme is a set of spatial objects from that layer, selected by a restriction. Selection uses a database query over attribute values, spatial relations, and temporal relations. The select property contains the names of the cell attributes loaded into the model from the input data set. The property where filters the data, as in SQL statements. The select and where properties are optional.
It is important to emphasize that the current TerraME version does not have tools to create a CellularSpace directly within a geographical database. Thus, is necessary to open a database in TerraView application in order to create and fill a new layer of cells before loading it in TerraME. In TerraView application, there is already an installed plugin named "fillCells" that can be used for this task.
In Figure 4.4, the code loads the CellularSpace “csCabecaDeBoi” (using csCabecaDeBoi:load() function) from the “cells90x90” theme, part of the “cells90x90” layer of the “CabecaDeBoi” database. For each cell, it loads two attributes: elevation (height) and infiltration capacity (infCap). It loads in the CellularSpace only cells whose “mask” attribute value is different from “noData”.

```lua
csCabecaDeBoi:createNeighborhood {
    strategy = "moore"
}
```

### Traversing a cell space
TerraME provides mechanisms for traversing a cellular space. A second-order function (a function that has a function as an argument): forEachCell(cs, function()) applies the chosen function to each cell of the cellular space. This function enables the use of different rules in a cellular space.
Figure 4.7 shows an example of the use of the forEachCell function in the cellular space csCabecaDeBoi, where there is constant rain (2 mm/hour) during 10 hours. At the end of each iteration, the cell space must be synchronized (this is explained in section 4.5).

Each cell has one or more neighborhoods to represent its proximity relations. A Neighborhood is a set of pairs (weight, cell), where cell is a neighbor Cell and weight is a real number representing the strength of this relationship. There are two ways of creating a neighborhood in TerraME:
* By using the createNeighborhood function;
* By loading an existing neighborhood, what can be done using the loadNeighborhood() function with a neighborhood file (“.gal”, “.gpm” or "*.gwt" extension file), which contains a neighborhood previously created and saved by the TerraView application;

```lua
for time = 1, 10 do forEachCell(csCabecaDeBoi, function(cell)
cell.soilWater = cell.past.soilWater + 2 end)
     csCabecaDeBoi:synchronize()
end
```

By default, the createNeighborhood() function creates a Moore neighborhood (strategy = "moore") that comprises the eight cells surrounding a central cell. TerraME also provides other strategies for neighborhood creation:
* "3x3" - A 3x3(Couclelis) Neighborhood.
* "coord" - A bidirected relation between two CellularSpaces connecting Cells with the same (x,y)
coordinates.
* "function" - A bidirected relation between two CellularSpaces connecting Cells with the same (x,y) coordinates.
* "mxn" - A MxN (columns x rows) Neighborhood within the CellularSpace or between two CellularSpaces if target is used.
* "vonneumann" - A von Neumann (rook) Neighbourhood

Neighborhoods can also be created from a GPM (Aguiar, Câmara et al. 2003) generated by the TerraView application. TerraView has facilities for creating these types of flexible neighborhoods. Please refer to the TerraLib documentation for more details on GPMs. The parameter of loadNeighborhood function is a file path (for example, "c:\\gpm_file.gal"). Figure 4.8 show an example of the use this function.

```lua
-- Defines a TerraLib cellular space
csCabecaDeBoi = CellularSpace {
-- ...
}
-- Loads a TerraLib cellular space
csCabecaDeBoi:load()
-- Loads a neighborhood GPM of the file
csCabecaDeBoi:loadNeighborhood("c:\\neighborhood.gal")
```

Figure 4.8 – An example of neighborhood loading.
We can operate on the neighbors of each cell using the function forEachNeighbor(cell, function(), index), as shown in Figure 4.9. forEachNeighbor receives a function as parameter and traverses the i-th neighborhood of a Cell applying this function to all cells in it. The index parameter is the same to index parameter of the function that create a neighborhood. Therefore, this parameter is defined as “1” by default of the TerraME.
In Figure 4.9, the index parameter has been defined as “v1”. The variable weight received as parameter registers the intensity of the neighborhood relationship between the cell and its current neighbor. In this simple example, the weight of all neighbors of each cell is printed.


###Synchronizing a cell space

TerraME keeps two copies of a cellular space in memory: one stores the past values of the cell attributes, and another stores the current (present) values of the cell attributes. The model equations must read (the right side of the equation rules) the attribute values from the past copy, and must write (the left side of the equation rules) the attributes values to the present copy of the cellular space. At the appropriated moment, it will be necessary to synchronize the two copies of the cellular space, copying the current attribute values to the past copy of the cellular space. Figure 4.10 shows how synchronization works.

Figure 4.10 – Synchronizing a cellular space.

The synchronization should occur after each simulation step which effects should influence the present and future behavior of the model. For example, in the “Game of Life” source code, Figure 4.11, after the
traversal of all cells, we have a “present” cellular space which is different from the “past” cellular space. Before the next iteration, it is necessary to synchronize the cell spaces. As a good modeling practice, in a neighborhood based rule, the modeler should only update the attributes of the central cell. The neighbor’s attributes are read-only. The flow of information is always from the neighbors to the central cell.

###Conway’s Game of Life using TerraME

Following we present the TerraME code for the Conway’s Game of Life. The game uses a field of cells, each having eight neighbors. A cell can be occupied or empty. The rules for deriving a generation from the previous one are these:
* If an occupied cell has 0, 1, 4, 5, 6, 7, or 8 occupied neighbors, the organism dies (0, 1: of loneliness; 4 to 8: of overcrowding).
* If an occupied cell has 2 or 3 neighbors, the organism survives to the next generation.
* If an unoccupied cell has three occupied neighbors, it becomes occupied.
The code shown in Figure 4.11 starts by creating a Moore neighborhood. Then it iterates until a final time. At each iteration, it traverses the cell space. For each cell, it applies Conway’s rules. Note that it uses the cell’s past value as input. Then it updates the present value of the cell. Finally, the cell space is synchronised.

###Trajectory

Trajectories are useful to reproduce spatial patterns or represent process preferential directions (anisotropy). This function is also useful to define change suitability surfaces, which associate each Cell to a real number that indicates how prone the Cell is to specifics types of change (forest to pasture, pasture to abandonment, pasture to urban, etc).
A trajectory function is defined by three parameters:
* A CellularSpace over which the trajectory will take place;
* A function that includes cells in the trajectory;
* A function that orders the cells included in the trajectory.
The first function receives a Cell as parameter and returns a Boolean value (true or false). It is used to filter the Cells. If this function returns true, the cell is included in the trajectory. The second function receives two Cell values as parameters and returns true if the first one is greater than the second. If the second function is not defined, the Cells are traversed from North to the South and from West to the East. If both functions are not defined, all Cells are included in the trajectory.
Figure 4.12 shows an example of trajectory function useful to simulate the deforestation process. A trajectory over the CellularSpace (csQ) is defined by two functions. The first function select only cells whose land cover is “forest”. The second sorts the Cells according to their distance to the nearest road, making Cells closer to roads more suitable to change. Figure 4.13 illustrates two different trajectories, the former is defined as in Figure 4.12, and the latter has a different ordering function: “function( c1, c2) return c1.distUrbanCenter < c2.distUrbanCenter; end”.Lightgraycellsaretraversedbeforedark gray cells.

###Timers, Events and Actions

Until now we have been working with discrete simulation. Only one temporal resolution (t = 1) has been considered. The time has not been explicitly represented in the model rules. Therefore for the model outcomes what matters is how many times the simulation loop has been execute. The same model output is produced if the simulation runs from time 0 to time 100 or from time 100 to time 200. However TerraME provides two temporal models for building dynamic models which take in consideration several process that act in different periodicity changing the space properties. These temporal models are Timer and Event.
A Timer is a scheduler which maintains a queue Events to control the simulation clock. An Event represents a time instant when the simulation engine must execute some computation for the modeler. Events are inserted in Timer in the same order they have been defined. However, inside the Timer they will be re- ordered in a chronological sequence


An Event is defined by three mandatory properties (time, period and action) and an optional one (priority). The time property defines the next instant of time (in the simulation clock) when the event must occur. The period property defines the periodicity in which the event must occur. The priority property is used to decide which event must occur first when two events have the same value for the time property. The default priority value is 0 (zero). Smaller values have higher priority. A action is a user defined function whose parameter is the temporal vent that has caused its execution. Figure 9.1 presents an Event that must occur at the second 85, repeat every second, has priority equal to –1, and which action prints the simulation time in the screen, executes the automaton "rain", and prints the word "Rained" in the screen.


```lua
Event{time= 85, period = 1, priority = -1, action = function(event) print(event:getTime())
rain:execute(event)
print("Rained")
return false end}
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

## Model
