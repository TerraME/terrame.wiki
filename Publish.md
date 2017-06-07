**This tutorial is under development. It uses code that will work properly only in the next release of TerraME.**

# Publishing Geospatial Data
_Pedro R. Andrade, Heitor Guerra_

## Summary
* **<a href="#Intro">Introduction</a>**
* **<a href="#Application">Application and View</a>**
* **<a href="#Report">Report</a>**

<a name='Intro'></a>
## Introduction

Communicating geospatial data produced by scientific projects is a difficult task. Solutions usually involve publishing the data using standard formats such as shapefiles or geotiff. Any more elaborate solution requires some programming knowledge in languages such as Javascript. This tutorial presents a simple way to publish geospatial data as a Google Maps application.

Every application is built using a [Project](https://github.com/TerraME/terrame/wiki/Fill#Project), stored as a `tview` file. It defines a set of layers that indicate the location where each data is stored. The idea is that, once the project is created, the user only manages the layer name when creating an `Application`. The code below shows a project stored in file `brazil.tview`. It has two layers, `biomes` and `states`, that use data stored in publish package.

```lua
import("terralib")

project = Project{
	file = "brazil.tview",
	clean = true,
	biomes = filePath("br_biomes.shp", "publish"),
	states = filePath("br_states.shp", "publish")
}
```

<a name='Application'></a>
## Application and View

The main concept of publish package is `Application`. An `Application` represents a Google Maps instance with a set of additional information defined by the script. The code below shows a very simple `Application` using the `project` above. It has a `title` to be displayed in the top of the application, a `description`, to be shown when the application is initialized, an `output` where the final application will be stored, and two `Views` describing how the data will be displayed. The name of each `View` must match a `Layer` in the `Project`. `View` `biomes` will be painted according to the value of attribute `name`, using colors described by `Set2`. All `states` will be all drawn with `yellow`.

```lua
import("publish")

Application{
    project = "brazil.tview",
    title = "Brazil Application",
    description = "Small application with some data related to Brazil.",
    clean = true,
    output = "BrazilWebMap",
    biomes = View{
        select = "name",
        color = "Set2",
        description = "Brazilian Biomes, from IBGE."
    },
    states = View{
        color = "yellow",
        description = "Brazilian states."
    }
}
```

When this script is executed in TerraME, it creates directory `BrazilWebMap` in the same directory where the script is stored. This directory has the following content:
* `index.html`: The file that executes the Application. You can double click it to execute the Application in your web browser. The next files are important if the user wants to change the layout afterwards. 
* `data`: A directory with all the `geojson` files that represent each `View`. These files will be downloaded to the computer of the final user when the application is initialized. 
* `assets`: A directory with the 
* `config.js`: A Javascript with a set of configuration variables for the application.

Publish automatically reprojects data to projection **EPSG:4326** (i.e. GCS_WGS_1984). If the final visualization does not work properly, please reproject the input data to this projection before creating the application. This is usually the main problem in the data. 

<a name='Report'></a>
## Report

Each geospatial entity, be it a point, line, or polygon, can have a `Report` associated to it. A `Report` converts a set of information associated to the geometry to a more readable format that can be used to communicate the data to the end user.

```lua
        report = function(cell)
            local mreport = Report{
                title = cell.Nome,
                author = "Escada et. al (2013)"
            }

            mreport:addImage(packageInfo("publish").data.."arapiuns/"..cell.Nome..".jpg")

            local health, water
            if cell.PSAU > 0 then health = "has" else health = "hasn't" end
            if cell.AGUA > 0 then water  = "has" else water  = "hasn't" end

            mreport:addText(string.format("The community %s health center and %s access to water.", health, water))

            local school = {}
            if cell.ENSINF > 0   then table.insert(school, "Early Childhood Education")     end
            if cell.ENSFUND2 > 0 then table.insert(school, "Elementary School")             end
            if cell.EJA > 0      then table.insert(school, "Education of Young and Adults") end

            if #school > 0 then
                mreport:addText(string.format("The schools offers %s.", table.concat(school, ", ")))
            end

            return mreport
        end
```
