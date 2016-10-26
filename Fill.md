# Creating and Filling Cellular Spaces in TerraME
_Pedro R. Andrade, Rodrigo Avancini_

<br>

This tutorial describes how to create cellular spaces using TerraME.

Uses only shape files as output, but data could be created within a database using the same concepts.

http://www.dpi.inpe.br/terraview_eng/docs/tutorial/Lesson15.pdf

The objective is to standardize information from various sources, in different formats (vector and raster data, in addition to other cell layers), by aggregating them in the same spatial-temporal base. Fill Cells tool allows attributes from both dynamic and static tables to be calculated. Depending on the geometric representation and the semantics of the input data attributes, different operators can be applied.
Cells are rectangular in the current version of the TerraLib library used as the development basis of TerraView and of the plugin. For instance, they may have resolutions of 1 m x 1 m, 500 m x 500 m, 100 km x 200 km, depending on the application requirements. One cell layer may be associated with various static tables (for attributes that do not change with time) and dynamic tables (for attributes that change with time). The total number of tables and their contents must be defined accordingly to the user final application and to the way the user decides to organize his/her data.

A cells layer is created by TerraView using another layer as the reference. TerraView has two strategies to create cells depending on the spatial data type of the reference layer. If a raster data or other non polygonal geometry is used, cells will be created from the bounding box of the layer. Therefore, cells will cover the whole extents of the reference layer, in a similar way to a raster layer, with a constant number of cells in each line and in each column of the layer. If the selected reference layer has polygon representations, cells will be created in such a way to fill all the space of the polygons, considering only where there is spatial intersection between a polygon and a cell to be created.

## Project


Example of Project

## Layer

Creating a layer directly from the project. Types of data source allowed.

Creating a Layer afterwards. Types of data source that can be used currently

## Cellular layer

How to choose resolution.

## Filling cells

## Visualising output

## Documentation

How to use packages to automatically document cellular layers.
