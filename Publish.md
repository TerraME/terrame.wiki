**This tutorial is under development. It uses code that will work properly only in the next release of TerraME.**

# Publishing Geospatial Data
_Pedro R. Andrade, Heitor Carneiro_

## Summary
* **<a href="#Intro">Introduction</a>**
* **<a href="#Application">Application and View</a>**
* **<a href="#Report">Report</a>**
* **<a href="#Git">Making Application Available</a>**
* **<a href="#Editing">Editing the Final Application</a>**

<a name='Intro'></a>
## Introduction

Communicating geospatial data produced by scientific projects is a difficult task. Solutions usually involve publishing the data using standard formats such as shapefiles or geotiff. Any more elaborate solution requires some programming knowledge in languages such as Javascript and HTML. This tutorial presents a simple way to publish geospatial data as a Google Maps applications.

Every application is built using a [Project](https://github.com/TerraME/terrame/wiki/Fill#Project), stored as a `tview` file. It defines a set of [Layers](https://github.com/TerraME/terrame/wiki/Fill#Layer) that indicate the location where each data is stored. The idea is that, once the project is created, the user only manages the layer name when creating an `Application`. The code below shows a project stored in file `brazil.tview`. Layer `biomes` is stored in the
same directory where the script is saved (and where `brazil.tview` will be created after running the script),
while `states` is stored in directory `c:/mydata`. It is usually recommended to
store the data in the same directory of the script to facilitate describing the layers.

```lua
import("terralib")

project = Project{
	file = "brazil.tview",
	clean = true,
	biomes = "br_biomes.shp",
	states = "c:/mydata/br_states.shp"
}
```

In this tutorial, we are going to use two layers, `biomes` and `states`, that use data stored in publish package. 
It is possible to use `filePath()` to refer to this data instead of describing its location in the computer. See
the code below.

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

The main concept of publish package is `Application`. An `Application` represents a Google Maps instance with a set of additional information defined by the script. The code below shows a very simple `Application` using file `brazil.tview` as defined above. Ituses the following arguments:
* A `title` to be displayed in the top of the application.
* A `description` to be shown when the application is initialized (the user has to press `Ok` after the description to start using the application).
* An `output` where the final application will be stored;
* Two `Views` describing how the data will be displayed. The name of each `View` must match the name of a `Layer` in the `Project`. `View` `biomes` will be painted according to the values of attribute `name`, using colors described by `Set2`. All `states` will be all drawn with `yellow`. Each of them also has a `description` to be shown in the left panel.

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

When this script is executed in TerraME, it creates directory `BrazilWebMap` in the same directory where the script is stored.
By opening `index.html` within this directory, the browser will display an application as below after pressing `Ok` (you can run the application by clicking [here](https://rawgit.com/TerraME/publish/master/examples/BrazilWebMap/index.html)):
This application has all features of a Google Maps, such as pane, zoom, and select a base map. Additionally, it is possible to 
configure which data of the application will be visualized using the left panel.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/Publish/brazil-initial.png">
</p>

Publish automatically reprojects data to projection **EPSG:4326** (i.e. GCS_WGS_1984). If the final visualization does not work properly, please reproject the input data to this projection before creating the application. This is usually the main problem in the data. 

<a name='Report'></a>
## Report

Each geospatial entity, be it a point, line, or polygon, can have a `Report` associated to it. A `Report` converts a set of information associated to the geometry to a more readable format that can be used to communicate the data to the end user. Every `View` can have a user-defined function called `report` that gets a `Cell` and returns a `Report`. A `Report` has a `title` and an `author`. There are two basic functions to add information to the `Report`: `addImage` and `addText`. See the example below. When TerraME runs a script that contains a `Report`, it creates a report for each geospatial object of the `Layer`.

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

The report above produces the application available [here](http://www.goo.gl/97IOIC). Note that now it is possible
to click in the communities to see reports like the one shown below.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/Publish/report.png">
</p>

<a name='Git'></a>
## Making Application Available

After creating an application, it is possible to make it available in the Internet by copying it to a web server. This section shows how to make it freely available using GitHub. The following steps make the application available. Some of them might be unnecessary if you already have used the necessary tools.

1. Create a GitHub account [here](https://github.com) if you do not have one.
2. Once you have logged in, click in the green button to create a `New repository`.
3. Choose a name for your repository, click in `Initialize this repository with a README` and then click in `Create repository`.
Your repository will look like as follows:

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/Publish/new-git-project.png">
</p>

4. Click in `Upload files`. Drag and drop all the files within the directory of the created application to GitHub and then click in the green button `Commit changes`.
6. You can visualize your application in the following address: `https://rawgit.com/YOUR-USER-NAME/YOUR-REPOSITORY-NAME/master/index.html`
7. It is also possible to create a short url using [Google URL Shortener](https://goo.gl/), such as the one with the following link: [goo.gl/juzfwx](http://www.goo.gl/juzfwx).

<a name='Editing'></a>
## Editing the Final Application

The applications created by `publish` can be edited afterwards. This session contains information about the internal content of the created files.

The created directory of a Google Maps application has the following content:
* `index.html`: The file that executes the Application. You can double click it to execute the Application in your web browser. The next files are important if the user wants to change the layout afterwards. 
* `data`: A directory with all the `geojson` files that represent each `View`. These files will be downloaded to the computer of the final user when the application is initialized. 
* `assets`: A directory with configuration variables for the application.
* `config.js`: A Javascript with a set of configuration variables for the application.

