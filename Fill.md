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

A cellular layer is composed by a set of squared cells. They are internally represented as
polygons and can be opened in any GIS. Every cells within a cellular layer has the same
resolution, such as of 1m x 1m, 500m x 500m, or 100km x 100km.
The best resolution depends on the data available, on the computing resources, and on the scale
of the process under study.

A cellular layer requires another layer as reference for its coverage area. 
If the selected reference layer has a polygonal representation, cells will be created in such a way to fill all
the space of the polygons, considering only where there is an overlap between some polygon and a cell to be created.
It is possible to create a cellular layer using the same `Layer` constructor.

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

For example, amazonia script of terralib package creates the cells below. Note the input
layer with a single polygon describing the whole amazonia area.

![amaz](https://github.com/TerraME/docs-terrame/raw/master/CreatingAndFillingCellularSpaces/amazonia-cells.png)

There is a second option to create cells. 
It is possible to set `box = true` to create cells based on the bounding box of the layer.
In this case, cells will cover the whole extents of the reference layer, 
with a constant number of cells in each line and column of the layer.
Additionally, if a raster data or other non-polygonal geometry is used as `input`,
cells will automatically be created from its bounding box.

It is important to note that the cellular layer will have the same geographic projection of its 
reference layer.
If the reference layer uses cartesian coordinates, each created cell will have the same area,
which makes a model that uses such data simpler as it is not necessary to take into account differences
between areas. Because of that, it is usually recommended to use a projection that uses cartesian
coordinates instead of geographic coordinates (latitude and longitude). 

## Filling cells

After creating a cellular layer, now it is possible to create new attributes using the data available
for the study area.
Depending on the geometric representation and the semantics of the input data attributes, different operations can be applied.
Some operations use geometry, some use only attributes of objects with some overlap, and
some combine geometry and attributes.
This section describes some examples.

Using raster data, we can compute operations based on pixels whose centroid belongs to the cell.
For example, operation `average` compute the average value of such pixels for each cell.
It is necessary to use argument `attribute` to define the name of the attribute to be created.

```lua
cl:fill{
    operation = "average",
    layer = "altimetria",
    attribute = "altim"
}
```

The main operation based on categorical raster data is `coverage`. It computes the percentage
of the area for each of the available categories, creating one attribute for each category. 
It uses the `attribute` name plus ```_``` followed by the attribute value.
For example, the code below creates two 
attributes, ```defor_0``` and ```defor_254```.

```lua
cl:fill{
    operation = "coverage",
    layer = "deforestation",
    attribute = "defor"
}
```

The most important operation using polygonal data with attributes is `sum` using `area = true`.
This operation distributes the values of the polygons in the cells given their intersection
areas. It is particularly useful for data such as population because it conserves the total
sum in the output attribute. See the code below.

```lua
cl:fill{
    operation = "sum",
    layer = "setores",
    attribute = "pop",
    select = "Populacao",
    area = true
}
```

Using vector data without attributes, it is possible to compute the distance to the
nearest object using operation `distance`. The code below shows an example.

```lua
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


## Concluding remarks

The complete documentation of `Project` and `Layer` is available in the documentation
of [terralib package](http://www.terrame.org/packages/doc/terralib/doc/index.html).
It also has some fill attributes examples. Please run them
and see their source code for more information.


