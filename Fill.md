**This document is under development.**

# Creating and Filling Cellular Spaces in TerraME
_Pedro R. Andrade, Rodrigo Avancini_

<br>

This tutorial describes how to create and fill cellular spaces using geospatial data in TerraME.
The objective to create a cellular space is is to standardize information from raster and vector data 
stored in different sources by aggregating them into a single data source.
Converting data from different representations into a cellular representation simplifies the
model and makes it faster, once there is no necessity to compute geospatial operations along
the simulation. 

In TerraME, it is possible to implement a Lua script to describe how to create and fill cells.
There are two main advantages of using scripts instead of a common GIS procedure using a 
graphical interface:

1. The whole process of creating and filling is stored into a file. It is always possible to
come back to the script to see how it was implemented. This promotes transparency
to the process and enforces reproductibility by other researchers, once both data and
script are available.
2. With a script, it is possible to change the resolution of the cellular space as needed.
There is no additional effort and the user only needs to wait for the computer to 
create the cellular space again.

Two concepts are necessary to create cellular spaces in TerraME: `Project` and
`Layer`.

## Project

`Project` is a concept to describe all the data to be used by a given model.
Data can be stored in different data sources, with different formats and information needed to access the data.
For example, only a file name is needed to open a shapefile, while PostGIS tables require a host, port, user, password, and the name of the table. 
A project encapsulates how to access such data and organises them into a set of layers, storing all the information related to each data source internally.
After that, the user can refer to the data sets only using the respective layer name.

TerraME allows the modeler to create a `Project` from scratch or to load one already created in another software of TerraLib family.
`Project` is a type that belongs to package terralib.
The simplest way to create it is shown below.

```lua
import("terralib")

proj = Project{
    file = "myproject.tview",
}
```

This script creates a project stored in a file called `myproject.tview`, stored in the current directory.

## Layer

A `Layer` represents a geospatial dataset stored in a given data source, such as a database, a file, or a web service.
Each `Layer` belongs to a `Project`. 

```lua
places = Layer{
	project = proj, -- the project created in the previous code
	file = filePath("Localidades_pt.shp", "terralib"),
	name = "places"
}
```

When there is some data stored in files, 
it is possible to define some `Layers` while creating a `Project`.

In the example below, the project is created with five layers, `altimetria`, `localidades`, `deforestation`, `roads`, and `setores`. Two layers are stored with tif files, while the other three come from shapefiles.

```lua
import("terralib")

proj = Project{
    file = "itaituba.tview",
    clean = true,
    deforestation = filePath("Desmatamento_2000.tif", "terralib"),
    altimetria = filePath("altimetria.tif", "terralib"),
    localidades = filePath("Localidades_pt.shp", "terralib"),
    roads = filePath("Rodovias_lin.shp", "terralib"),
    setores = filePath("Setores_Censitarios_2000_pol.shp", "terralib")
}
```

It is a common procedure to add `clean = true`. This allow the script to run again if the file was already created
by a previous execution of the script.

If the data is not a file, it is necessary to create a `Layer` separately. If data is stored in a PostGIS
table we will need to set `user`, `password`, `table`, and `host`. If the database is stored locally
the `host` can be avoided. If data is stored in a Web Feature Service (WFS), we need to select
`service` and `feature`. See the code below.

```lua
Layer{
    project = proj,
    name = "roads",
    user = "root",
    password = "abc123",
    table = "roads"
}

Layer{
    project = proj,
    name = "protected",
    service = "http://terrabrasilis.info/redd-pac/wfs/wfs_biomes",
    feature = "ProtectedAreas2000",
}
```

Another possibility is when you want create a project with all the shapefiles of a given
directory. The best way to do so is by creating `Layers` separately, as it is shown in the
code below. The name of each `Layer` will be the file name without extension.

```lua
import("terralib")

proj = Project{
	file = "myproject.tview",
	clean = true
}

forEachFile(".", function(file) -- all files of the current directory
	local _, name = file:split()

	if file:extension() == "shp" then
		print("Processing "..file)
		Layer{
			project = proj,
			name = name,
			file = file
		}
	end
end)
```

## Cellular layer

Squared cells

The best resolution depends on the data and on the computating resources available.

For instance, they may have resolutions of 1 m x 1 m, 500 m x 500 m, 100 km x 200 km, depending on the application requirements. One cell layer may be associated with various static tables (for attributes that do not change with time) and dynamic tables (for attributes that change with time). The total number of tables and their contents must be defined accordingly to the user final application and to the way the user decides to organize his/her data.

A cellular layer uses another layer as reference for its coverage area. 
There are two strategies to create cells depending on the spatial data type of the reference layer. 
If a raster data or other non-polygonal geometry is used, cells will be created from the bounding box of the layer.
Therefore, cells will cover the whole extents of the reference layer, in a similar way to a raster layer, 
with a constant number of cells in each line and in each column of the layer. 
If the selected reference layer has a polygonal representation, cells will be created in such a way to fill all
the space of the polygons, considering only where there is an overlap between some polygon and a cell to be created.


```lua
cl = Layer{
    project = proj,
    name = "cells",
    clean = true,
    file = "itaituba.shp",
    input = "setores",
    resolution = 5000
}
```

## Filling cells

Depending on the geometric representation and the semantics of the input data attributes, different operations can be applied.

```lua
cl:fill{
    operation = "average",
    layer = "altimetria",
    attribute = "altim"
}

cl:fill{
    operation = "coverage",
    layer = "deforestation",
    attribute = "defor"
}

cl:fill{
    operation = "sum",
    layer = "setores",
    attribute = "pop",
    select = "Populacao",
    area = true
}

cl:fill{
    operation = "distance",
    layer = "roads",
    attribute = "distr"
}
```

## Visualising output

To visualize the output, it is necessary to create a `CellularSpace`. As we now have
a `Project`, we can use it and the name of the `Layer` instead of describing where the
data is stored.

```lua
cs = CellularSpace{
    project = proj,
    layer = "cells"
}
```

Now it is only necessary to create some `Map` objects to visualize the attributes created
by `Layer:fill()`. For example, the code below creates three `Maps`. Note the last one,
which was created using operation `"coverage"`. The name of the attribute is ```defor_```
plus the attribute value (in this case, `"10"`).

```Lua
Map{
    target = cs,
    select = "altim",
    slices = 10,
    color = "Blues"
}

Map{
    target = cs,
    select = "distl",
    slices = 10,
    color = "Reds"
}

Map{
    target = cs,
    select = "defor_0",
    slices = 10,
    color = "Greens"
}
```

## Documentation

How to use packages to automatically document cellular layers.
To accomplish that, you need to create a TerraME package to store
your data and your script to create a project. Then you can run

```bash
terrame -package yourpackage -doc
```

Package `yourpackage` does not need to be installed. If it is in the
current directory then it is enough for TerraME. When you execute
this command, TerraME automatically documents the cellular layer
using the data about the selected operations.

```bash
terrame -package yourpackage -showdoc
```

In the webpage, when you click in Data, it is possible to see the documentation automatically created documentation.
The itaituba file created above is documented in the following way. The project:

<kbd>![tview](https://github.com/TerraME/docs-terrame/raw/master/CreatingAndFillingCellularSpaces/itaituba-tview.png)</kbd>

The cellular `Layer` is described below. Note that it has additional attributes: `FID` and `id` (unique identifiers) as
well as `col` and `row`, related to the spatial location of each cell.

<kbd>![shp](https://github.com/TerraME/docs-terrame/raw/master/CreatingAndFillingCellularSpaces/itaituba-shp.png)</kbd>


## Examples

Package terralib has some fill attributes examples. Please run them
and see their source code for more information.

