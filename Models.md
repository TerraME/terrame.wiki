# Model and Model instances in TerraME

In TerraME, `Model` is a type useful for describing how a given model can be created, built, and executed.

```lua
Tube = Model{
    initialWater = 200,
    flow = 20,
    observingStep = 1,
    checkZero = false,
    setup = function(model)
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

```lua
scenario0 = Tube{}
```

```lua
scenario2 = Tube{
    initialWater = 250,
    flow = 25
}
```

###Parameters

There are some rules for describing the parameters of a model. Each rule allows TerraME to automatically verify whether the parameter values were correctly set up by the modeler.

###Setup

An instance of a Model should contain only one `Timer` xor an `Environment` with at least one `Timer`. This is 
necessary because otherwise TerraME does not know how the model instance can be executed.

###Executing

An instance of a model can be executed using `execute`.

```lua
scenario0 = Tube{}
scenario0:execute(20)
```

###Graphical Interface

If an instance of a model is created without any parameter, by using `()`, TerraME will create a graphical interface where the modeler can fill the parameters of the model visually.

The parameter names will be used in the interface. Capital letters will be replaced by a space in the label referencing to the given parameter in the graphical interface. Therefore, it is very important to define good parameter names for the model.

```lua
scenario0 = Tube()
scenario0:execute(20)
```

A simple way to execute this is by using the option `-model` from TerraME:

```
terrame -package tube -model
```

It is possible to describe the order of each parameter of the model using function `interface()`, within the description of a `Model`.

