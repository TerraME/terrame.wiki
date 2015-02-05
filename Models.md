# Models and Instances of Models in TerraME
_Pedro R. Andrade, Raian V. Maretto_

<br>

In TerraME, `Model` is a type useful for describing how a given model can be created, built, and executed. This type is useful when the modeler wants to simulate the same model
with different arguments. The main usages are to create scenarios and to calibrate the model,
executing it several times with different argument values. It is also useful to publish the model
in order to build an automatic graphical interface to configure arguments visually, without having to write any source code.

Models can be created using `Model`:

```lua
MyModel = Model{
    argument1 = ...,
    argument2 = ...,
    -- ...
    argumentn = ...,
    check = function() ... end,
    init = function() ... end
}
```

When we execute the command above, we create `MyModel`, that has a set of arguments, and describes how it willl be checked and built. Using `MyModel`, we can create model instances, such as:

```lua
instance1 = MyModel{}

instance2 = MyModel{
    argument1 = value1,
    argument2 = value2,
    -- ...
    argumentn = valuen
}
```

We can then simulate an instance by calling `execute`:

```lua
instance1:execute(20)
```

This tutorial describes how to create models and how they can be used.

<a name='Arguments'/>
##Arguments

Each model has a set of arguments. This section describe how to describe the arguments of a model in order to allow the user to create instances of the model.

###Number and boolean

Number and boolean are the most basic arguments for a model. Whenever a model contains a variable number or boolean it means that the model has such argument with the respective default values. Additionally, any instance of the model that does not use the default values will need to have the same type of the default value. For example,  the model below (`MyModel`) has two arguments, `par1` and `par2`. The fist one is a number and has `3` as default value, while the second is a boolean, with `true` as default value (It is a convention that a `Model` should start with a capital letter to differentiate it from common functions).

```lua
MyModel = Model{
    par1 = 3,
    par2 = true,
    init = function() end
}
```

Some ways to build an instance of `MyModel` are shown below. The first three instances are valid, but the last one has an error that will stop the simulation because `par2` should be `boolean`. (When developing packages, usually models and models instances are in separated files).

```lua
m1 = MyModel{}
m2 = MyModel{par1 = 5}
m3 = MyModel{par1 = 0, par2 = false}
m4 = MyModel{par1 = 2, par2 = 7}
```

###Strings

Strings works just like numbers and boolean. They define the type and the default value. Additionally, if the string is in the format "*.a;*.b;...", it describes a set of file extensions ([#167](https://github.com/pedro-andrade-inpe/terrame/issues/167)). The modeler then has to use a filename as argument with one of the extensions defined by this string. In this case, the argument becomes compulsory. For example, using the model below:

```lua
MyModel = Model{
    par1 = "data",
    par2 = "*.csv",
    par3 = "*.txt;*.dat",
    init = function() end
}
```

We can create instances like:

```lua
m1 = MyModel{par2 = "data.csv", par3 = "file.txt"} 
m2 = MyModel{par1 = "mydata", par2 = "data.csv", par3 = "file.txt"}
```

However, the instances below are not valid. The first one does not use compulsory arguments `par2` and `par3`, while the second one uses a wrong file extension for `par3`.

```lua
m1 = MyModel{}
m2 = MyModel{par2 = "data.csv", par3 = "file.csv"}
```

### choice

The type `choice` allows the modeler to define a set of possible values for a given argument. It can be described as a vector of elements with the same type (number or string), or as a named table defining `min`, `max` (optional), and `step` (optional, but requires `max`). There is also an optional parameter `default` that defines the default value. The default default value is `min` or the first element of the vector. The value of this argument in the model instance should belong to the same type of these elements. For instance, in the code below: 
-  `par1` has five numbers as options, with `1` as default.
- `par2` has three strings as options, with `"medium"` as default.
- `par3` requires a number greater than or equal to `0`, with `0` as default.
- `par4` requires a number between `5` and `10`, with `7` as default.
- `par5` has five numbers as options (`1`, `3`, `5`, `7`, `9`).

```lua
MyModel = Model{
    par1 = choice{1, 2, 3, 4, 5},
    par2 = choice{"low", "medium", "high", default = "medium"},
    par3 = choice{min = 0},
    par4 = choice{min = 5, max = 10, default = 7},
    par5 = choice{min = 1, max = 9, step = 2}
}
```

See some examples below. The first three instances are valid. However, `m4` and `m5` have errors. The first one has an invalid value for `par1` (`6`), while the second one has a wrong type for `par2` (`number`).

```lua
m1 = MyModel{}
m2 = MyModel{par1 = 2}
m3 = MyModel{par1 = 3, par2 = "medium"}
m4 = MyModel{par1 = 6, par2 = "high"}
m5 = MyModel{par1 = 2, par2 = 7}
```
###compulsory

Type `compulsory` defines a parameter that belongs to a given type but does not have a default value, and should be described by the modeler in the model instance. For example:

```lua
MyModel = Model{
    par1 = compulsory("number"),
    par2 = compulsory("function"),
    par3 = compulsory("CellularSpace")
}
```

### Named tables

Named tables group a set of arguments that have a  similar context in the model. They are useful when the model has many arguments, grouping them. As an example, one can put arguments relative to properties of a given `Society` inside of a named table, and properties relative to a given `CellularSpace` in another. The elements inside of a named table can follow any of the rules defined above. For instance:

```lua
MyModel = Model{
    par1 = {
        para = 3,
        parb = {"low", "medium", "high"},
        parc = true
    }
    -- ...
}
```
In this case, if the modeler creates an instance of `MyModel` without any elements, `para` will be `3`, `parb` will be `"low", and `parc` will be `true`. One can then define instances such as:

```lua
m1 = MyModel{
    par1 = {
        para = 5,
        parb = "medium"
    }
}
```

One exception with named tables is when a given table has exactly two three attributes: `minimum`, `maximum`, and `step` (optional), all them being numbers ([#166](https://github.com/pedro-andrade-inpe/terrame/issues/166)). In this case, the value for the argument should be a number and the default value is the `minimum`. For example:

```lua
MyModel = Model{
    par1 = {
        minimum = 3,
        maximum = 8,
        step = 0.5
    }
}
```

```lua
m1 = MyModel{}
m2 = MyModel{par1 = 5}
```

The following instance is invalid:

```lua
m3 = MyModel{par1 = 3.7}

```

###finalTime

When the Model has a numeric argument ```finalTime```, it means that it has a default final time for the simulation. The final time can then be set in the Model instance. When this functionality is used,  function ```execute``` **must** be called without any argument. When using automatic graphical interfaces, the Model should have ```finalTime``` as argument or set it in its ```init()```.

###seed

When the Model has a numeric argument ```seed```, it means that it has a default seed, which means that two runs of the model should produce the same final outcomes. The seed can then be set in the Model instance. Otherwise, Model will automatically create a random initial seed to be used by Random. In any case, the model instance will always have a variable ```seed```.

<a name='Check'/>
## Check and Init

Models have two functions: `check` and `init`. Both functions take as single argument the model instance itself, with all arguments passed by the modeler. Function `check` verifies whether the model instance has the correct arguments. It is an optional function. It can check if the values follow some rules that cannot be determined by the rules of the arguments as stated above. For example, it can check whether a given argument is greater than zero. This function is executed when the model instance is being build, therefore if there is some inconsistency in the arguments then the model instance will not be built.

```lua
Tube = Model{
    initialWater = 200,
    flow = 20,
    observingStep = 1,
    checkZero = false,
    init = function(model)
        model.cell = TubeCell(model)
        model.timer = TubeTimer(model)
        TubeObserver(model)
    end,
    check = function(model)
        verify(model.flow > 0, "Flow should be greater than zero.")
        verify(model.initialWater > 0, "Initial water should be greater than zero.")
        verify(model.observingStep > 0, "Observing step should be greater than zero.")
    end
}
```

The declaration of a `Model` returns a constructor for that model.

```lua
scenario0 = Tube{}
```

```lua
scenario2 = Tube{
    initialWater = 250,
    flow = 25
}
```

###Init

An instance of a Model should contain only one `Timer` xor an `Environment` with at least one `Timer`. This is necessary because otherwise TerraME does not know how the model instance can be executed.

###Executing

An instance of a model can be executed using `execute`.

```lua
scenario0 = Tube{}
scenario0:execute(20)
```

<a name='Simulations'/>
##Multiple simulations

It is possible to run multiple simulations of a given `Model` using type `MultipleRuns` from package calibration.

```lua
package = "tube"
model = "Tube"
time = 200
arguments = {
    initialWater = {50, 100, 150, 200},
    flow = {5, 10, 15, 20}
}
output = function(model)
    print(model.water)
end
```

TerraME will simulate every combination of the arguments. In the case of the figure above, it will simulate 16 times, combining four `initialWater` with four `flow` values. Output is a function that describes what to do with the model once the simulation has finished. Note that the argument `model` contains all the arguments set in the beginning of the simulation. TerraME will create a folder `mtube_outputs`, with internal folders named `initialWater_50_flow_5`, `initialWater_50_flow_10`, and so one, for each simulation. Any file opened inside `output()` will be saved in the respective folder.

```
terrame -mrun mtube.lua
```

**(Think about repeating the same simulation n times. How to run two or more simulations at the same time and see the results simutaneously? How to put results from different simulations in the same Chart?)**

<a name='Interface'/>
##Graphical Interface

If a given model is published in a package, it is possible to create a graphical interface where the modeler can fill the arguments of the model visually.
Each argument of the model will have an associated graphical component, according to its definition. See the table below:

Argument | Graphical component
------------ | -------------
boolean  | Check box
number   | Edit box
string   | Edit box
file string | Read only edit box and a button to select the file
choice with vector | List box
choice with step | Slider
other choices | Edit box
compulsory | Graphical component of its element
named table | Box with its elements as above

The argument names will be used in the interface. Capital letters will be replaced by a space in the label referencing to the given argument in the graphical interface. Therefore, it is very important to define good argument names for the model. The graphical elements will be displayed in the command line using the option `-model`:

```
terrame -package tube -model Tube
```

A simpler option works when the package has only one Model. In this case, it is possible to write simply:

```
terrame -package
```

###Interface

It is possible to describe the order of each argument of the model using function `interface()`, within the description of a `Model`. If this function is not implemented in the Model, the components will be distributed automatically. This function should return a table with tables composed by strings. Each position of the table describes a column for the interface. The columns contain the name of the arguments of the model. When using a named table, all its elements will be placed together within a box. For example, in the code below, the graphical interface will have two columns. The first will have attributes `mapFile`, `distFile`, and a box will the attributes of `block`. The second one will have a box with the attributes of `agents`. Attributes with `math.huge` or `-math.huge` will be shown as `inf` and `-inf` in the respective box.

```lua
Sugarscape = Model{
    mapFile        = {"sugar-map.csv"},
    distFile       = "sugarscape_dist",
    agents = {
        quantity   = 10,
        wealth     = choice{min = 5, max = 25},
        metabolism = choice{min = 1, max = 4},
    },
    block = {
        xmin       = 0,
        xmax       = math.huge,
        ymin       = 0,
        ymax       = math.huge
    },
    interface = function()
        return {
            {"mapFile", "distFile", "block"},
            {"agents"}
        }
    end,
    -- ...
}
```

Note that the elements that do not belong to the table will not be shown in the graphical interface.

