**This document is under development.**

# Advanced Functionalities

This tutorial describes advanced features for the basic TerraME types.

## Timer

As default, `Events` are executed in the same order they have been defined within the `Timer`.
Some optional arguments can change this order:
* `start`: a number that defines the first time the `Event` will execute. The default start is one.
* `period`: a positive number that defines the periodicity the `Event` will occur. The default period is one.
* `priority`: a number that establishes priorities when two `Events` are scheduled at the same time. Lower values indicate higher priority. It can be string values such as `"high"` or `"verylow"`. The default priority value is zero.

At each simulation step, a `Timer` gets the next `Event`, updates its internal clock to the instant time registered in the `Event`, and then executes its `action`.
After that, the `Event` will be scheduled to occur again in the current time plus its `period`.
For example, the script below will have the following outupt: `second` (time 1), `first`, `second`, `third` (time 2), `second` (time 3), `first`, `second` (time 4).

```lua
timer = Timer{
    Event{start = 2, period = 2, priority = "high", action = function()
        print("first")
    end},
    Event{action = function()
        print("second")
    end},
    Event{start = 2, period = 3, priority = "low", action = function()
        print("third")
    end}
}

timer:run(4)
```

Usually a `Timer` stops in the time passed as argument to `run()`.
However, it might stop if it does not contain any `Event`.
If the `action` of an `Event` returns `false`, it will not be added to the `Timer` again.
For example, the code below should run until time ten, but as the only event returns `false` when the simulation time is greater than one, `timer` will stop in time two.
Note that the `action` needs to get the `Event` itself as argument to access the current simulation time through `getTime()`.

```lua
timer = Timer{
    Event{action = function(self)
        print("Rained")

        if self:getTime() > 1 then
            return false
        end
    end}
}

timer:run(10)
```


