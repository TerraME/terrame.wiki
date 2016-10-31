**This document is under development.**

# Creating and Filling Cellular Spaces in TerraME
_Pedro R. Andrade, Rodrigo Avancini_

<br>

This tutorial describes how to create cellular spaces using TerraME.

Uses only shape files as output, but data could be created within a database using the same concepts.

[here](http://www.dpi.inpe.br/terraview_eng/docs/tutorial/Lesson15.pdf)

The objective is to unify standardize information from various sources, in different formats (vector and raster data), by aggregating them in the same spatial base. Depending on the geometric representation and the semantics of the input data attributes, different operations can be applied.
Cells are rectangular in the current version of the TerraLib library used as the development basis of TerraView and of the plugin. For instance, they may have resolutions of 1 m x 1 m, 500 m x 500 m, 100 km x 200 km, depending on the application requirements. One cell layer may be associated with various static tables (for attributes that do not change with time) and dynamic tables (for attributes that change with time). The total number of tables and their contents must be defined accordingly to the user final application and to the way the user decides to organize his/her data.

A cells layer is created by TerraView using another layer as the reference. TerraView has two strategies to create cells depending on the spatial data type of the reference layer. If a raster data or other non polygonal geometry is used, cells will be created from the bounding box of the layer. Therefore, cells will cover the whole extents of the reference layer, in a similar way to a raster layer, with a constant number of cells in each line and in each column of the layer. If the selected reference layer has polygon representations, cells will be created in such a way to fill all the space of the polygons, considering only where there is spatial intersection between a polygon and a cell to be created.

## Project

Example of Project

It is possible to define some `Layers` while creating a `Project`.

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


## Layer

Creating a layer directly from the project. Types of data source allowed.

Creating a Layer afterwards. Types of data source that can be used currently

## Cellular layer

How to choose resolution.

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

```lua
cs = CellularSpace{
    project = proj,
    layer = "cells"
}

m = Map{
    target = cs,
    select = "altim",
    slices = 10,
    color = "Blues"
}

m = Map{
    target = cs,
    select = "distl",
    slices = 10,
    color = "Reds"
}

m = Map{
    target = cs,
    select = "defor_0",
    slices = 10,
    color = "Greens"
}
```


## Documentation

How to use packages to automatically document cellular layers.
