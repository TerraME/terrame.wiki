# Handling Temporal Data in TerraME
_Pedro R. Andrade, Rodrigo Avancini_

**This tutorial still does not work. Its content is currently being implemented.**

## Summary

* **<a href="#Intro">Introduction</a>**
* **<a href="#Layer">Temporal Layers</a>**
* **<a href="#Fill">Filling cells</a>**
* **<a href="#Visualising">Visualising output</a>**
* **<a href="#Documentation">Documentation</a>**

<a name='Intro'></a>
## Introduction

This tutorial describes how TerraME handles temporal geospatial data. There are two ways
to represent temporal data in TerraME:

1 - The different times are stored as separate layers, whose names follow the
same prefix, followed by underscore and then the time.
It is important to repeat that the time here is related to the name of the layers.
If the data sources are different but the layer names follow the same pattern,
they will be considered as different times for the same data.
2 - Using only one layer. In this case, different times are described as 
attributes with the same prefix, followed by underscore and then the given time.

It is possible to convert these representations using `Layer:split()` and `Layer:merge()`.

This tutorial uses the following files:

* `indigenous_2000.shp`, `indigenous_2005.shp`, `indigenous_2010.shp`: indigenous lands
in Brazilian Amazonia in three different years.
* `roads_2000.shp`, `roads_2010.shp`: roads in Brazilian Amazonia in two years.
* `limit.shp`: a polygon with the legal Amazonia limit.

<a name='Layer'></a>
## Temporal Layers

```lua
import("gis")

proj = Project{
	file = "amazonia.tview",
    clean = true,
	indigenous = "indigenous.shp",
	roads = "roads.shp",
	limit = "limit.shp"
}
```

Note that layers `indigenous` and `roads` will not exist. What really exist are
the layers `indigenous_2005`, `indigenous_2010`, `indigenous_2010`, `roads_2000`, and
`roads_2010`. This way, when one wants to refer to a temporal layer in TerraME,

It is possible to specify the `times` one wants to use from the data. In this case,
the other available times will be ignored.

```lua
Layer{
	project = proj,
	file = "indigenous.shp"
	times = {2000, 2010}
}
```

TerraME automatically recognizes time when working with files. If the layer
comes from a database or a web service, it is necessary to explicitly define
the `times`.

<a name='Fill'></a>
## Filling cells

In order to fill cells from temporal data, first I will create a cellular space.
Note that the geometry of the cellular space will never change: only the 
attributes might change.

```lua
amazonia = Layer{
    project = proj,
    name = "cells",
    clean = true,
    file = "amazonia.shp",
    input = "limit",
    resolution = 50000
}
```

```lua
amazonia:fill{
	operation = "area",
	layer = "indigenous",
	attribute = "il" -- indigenous lands
}
```

Os dados do fill que nao sao temporais vao para o amazonia.shp!!

<a name='Visualising'></a>
## Visualising output

To visualize the attributes created by `Layer:fill()`, it is necessary to create a `CellularSpace`.

```lua
cs = CellularSpace{
    project = proj,
    layer = "amazonia"
}
```

Now it is only necessary to create some `Map` objects to visualize the attributes.
For example, the code below creates two `Maps`. 
The first one draws attribute `"altim"` using ten slices of blue. The second one
draws `"distl"` using reds. The last one draws with greens the attribute ```"defor_0"```, created
from operation `"coverage"` using pixels with value `"10"`.

Be careful to include all the data in the first time in order to use them.

```Lua
map = Map{
    target = cs,
    select = "il",
    slices = 6,
    color = "Blues"
}   

timer = Timer{
	Event{start = 2010, action = cs},
	Event{start = 2010, action = map}
}

timer:run(2010)

```

<a name='Documentation'></a>
## Documentation

TerraME can use fill scripts to automatically document cellular layers.
To accomplish that, it is necessary to create a TerraME package to store
data as well as scripts to create projects and cellular spaces,
in the same way of packages without temporal data.

