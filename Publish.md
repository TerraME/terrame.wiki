**This tutorial is under development. It uses code that will work properly only in the next release of TerraME.**

# Publishing Geospatial Data
_Pedro R. Andrade, Heitor Guerra_

## Summary
* **<a href="#Intro">Introduction</a>**
* **<a href="#Application">Application and View</a>**
* **<a href="#Report">Report</a>**

<a name='Intro'></a>
## Introduction

The `tview` file stores the location where the data is stored. The user only manages the layer name when creating an `Application`.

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

The main concept of publish package is `Application`.

```lua
import("publish")

Application{
    project = filePath("brazil.tview", "publish"),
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

In this case, `biomes` will be painted according to the value of `name`, using colors described by `Set2`. The `states` will be all drawn with `yellow`. Each `View`

<a name='Report'></a>
## Report


