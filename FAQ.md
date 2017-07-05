**This document is under development.**

# Frequently Asked Questions

_Pedro R. Andrade_

## Summary

* **<a href="#General">General</a>**
  * **<a href="#GENsecond">Why can I choose different names for the arguments of second-order functions?</a>**
  * **<a href="#GENunderscore">What does underscore (_) mean in the argument of second-order functions?</a>**
  * **<a href="#GENorder">Why doesn't forEachElement execute in the same order when using named tables?</a>**
* **<a href="#CS">Cell, CellularSpace, and Map</a>**
  * **<a href="#CSxy">How to set (x, y) locations of cells read from external sources?</a>**
  * **<a href="#CSremove">Why it is not possible to remove an attribute of a Cell when I use an instance?</a>**
  * **<a href="#CSupside">My Map is upside down. How to fix it?</a>**
  * **<a href="#CStransparency">How does transparency work?</a>**
  * **<a href="#CSneigh1">Can I create other types of Neighborhoods?</a>**
  * **<a href="#CSneigh2">Is it possible to have more than one Neighborhood per CellularSpace?</a>**
* **<a href="#Random">Random</a>**
  * **<a href="#RANDinstance">Why Random works differently without an instance?</a>**
* **<a href="#SocialNetwork">Agent, Society and SocialNetwork</a>**
  * **<a href="#SNscratch">How to create a SocialNetwork from scratch?</a>**
  * **<a href="#SNadding">How to add and remove connections along the simulation?</a>**
  * **<a href="#SNmultiple">Can an Agent have multiple SocialNetworks?</a>**
  * **<a href="#SNrecomputing">How to recompute connections?</a>**
* **<a href="#Timer">Timer and Event</a>**
  * **<a href="#TMRadditional">Which additional arguments might an Event take?</a>**
  * **<a href="#TMRwork">How does a Timer work?</a>**
  * **<a href="#TMRstop">How to stop a simulation?</a>**
  * **<a href="#TMRremove">How to remove an Event from a Timer?</a>**
  * **<a href="#TMRdelay">How to create an Event to represent a delayed behavior?</a>**

<a name='General'></a>
## General

<a name='GENsecond'></a>
### Why can I choose different names for the arguments of second-order functions?

Second order functions, such as [`forEachElement`](http://www.terrame.org/packages/doc/base/doc/files/Utils.html#forEachElement) or [`forEachNeighborhood`](http://www.terrame.org/packages/doc/base/doc/files/Utils.html#forEachNeighborhood), are
the way to apply a piece of code over each object of a given set. For example, 
`forEachNeighborhood` is applied over each neighborhood of a given `Cell`.
It is up to TerraME to call such functions internally and set its arguments. 
Such functions are always called with some arguments in the same order.
As the applied function is user defined, the user is responsible
to define the name of the arguments. For example, [`forEachOrderedElement`](http://www.terrame.org/packages/doc/base/doc/files/Utils.html#forEachOrderedElement) calls
a second-order function passing the arguments (1) name of the attribute,
(2) value of the attribute, and (3) type of the attribute. In the code below,
`a` will get the name of the attribute, `b` will get the value, and `c` will get
the attribute's type.

```lua
mytable = {
    value1 = 2,
    value2 = 5,
    value5 = 7
}

forEachOrderedElement(mytable, function(a, b, c)
    print(a, b, c)
end)
```

It will produce the following output:

```
value1	2	number
value2	5	number
value5	7	number
```

If the code exchange the names of the first and second arguments, `b` will get
the name of the attribute and `a` will get its value.

```lua
forEachOrderedElement(mytable, function(b, a, c)
    print(a, b, c)
end)
```

We will have a slightly different output:

```
2	value1	number
5	value2	number
7	value5	number
```

Of course, it is recommended to use names that better represent the values of the arguments instead of `a`, `b`, and `c`.

<a name='GENunderscore'></a>
### What does underscore (_) mean in the argument of second-order functions?

<a name='GENorder'></a>
### Why doesn't forEachElement execute in the same order when using named tables?

Lua does not guarantee that a named-table will be trasversed in the same way when executed twice. For example,
the code below prints the names and values of a given table:

```
mytable = {
    value1 = 2,
    value2 = 5,
    value5 = 7
}

forEachElement(mytable, function(name, value)
    print(name, value)
end)
```

It might produce an output like:

```
value2	5
value5	7
value1	2
```

or:

```
value5	7
value2	5
value1	2
```

If you need to guarantee that the table will be traversed always in the same order, use
[`forEachOrderedElement`](http://www.terrame.org/packages/doc/base/doc/files/Utils.html#forEachOrderedElement) instead.

<a name='CS'></a>
## Cell, CellularSpace, and Map

<a name='CSxy'></a>
### How to set (x, y) locations of cells read from external sources?

<a name='CSremove'></a>
### Why it is not possible to remove an attribute of a Cell when I use an instance?

When one uses an `instance` to create a `CellularSpace`, every `Cell` will have the
attributes of the `instance` as default. It means that those attributes do not need
to be declared in the `Cells` explicitly. When a given `Cell` does not have a given
attribute value or function, Lua automatically searches for the specific attribute
or function in the `instance`. This way, when one sets a given attribute of a `Cell`
to `nil`, it restarts the value to the one defined in the `instance`. For example, in
the code below, the last line will show `2`.

```lua
cell = Cell{value = 2}

cs = CellularSpace{
    xdim = 2,
    instance = cell
}

sample = cs:sample()
print(sample.value)
sample.value = nil
print(sample.value)
```

<a name='CSupside'></a>
### My Map is upside down. How to fix it?

<a name='CStransparency'></a>
### How does transparency work?

<a name='CSneigh1'></a>
### Can I create other types of Neighborhoods?


<a name='CSneigh2'></a>
### Is it possible to have more than one Neighborhood per CellularSpace?

<a name='Random'></a>
## Random

<a name='RANDinstance'></a>
### Why Random works differently without an instance?

<a name='SocialNetwork'></a>
## Agent, Society and SocialNetwork

<a name='SNscratch'></a>
### Creating a SocialNetowork from scratch

It is possible to create a `SocialNetwork` from scratch in TerraME.
Code below creates a `SocialNetwork` with two agents, `john` and `mary`.
When the `SocialNetwork` is added to `myself` through `Agent:addSocialNetwork()`, it connects `myself` to `john` and `mary`.
Note that this code does not establish any connection between `john` and `mary`.

```lua
soc = Society{...}

john   = soc:sample() -- get a random agent from the society
mary   = soc:sample()
myself = soc:sample()

friends = SocialNetwork()
friends:add(john)
friends:add(mary)

myself:addSocialNetwork(friends) -- adding two connections to myself

print(#myself:getSocialNetwork()) -- amount of agents in the social network
```

<a name='SNadding'></a>
### Adding and removing connections along the simulation

It is possible to `add` and `remove` agents from a `SocialNetwork` after creating it.

```lua
agent:getSocialNetwork():add(friend)
agent:getSocialNetwork():remove(nomorefriend)
```

<a name='SNmultiple'></a>
### Can an Agent have multiple SocialNetworks?

Each `Agent` can have one or more social networks attached to it.
They are indexed as strings, having an implicit value of `"1"` if not specified when calling `Agent:addSocialNetwork()`.
Therefore, whenever the modeler wants to have more than one social network per agent, it is necessary to use explicit indexes.
Every function of TerraME that uses social networks has an optional argument to describe which index will be used, such as the second parameter of `Agent:addSocialNetwork()`, as shown in code below.
Note that `forEachConnection()` has a construction that takes three arguments instead of two, shifting the function to third argument in order to add the index before it.
Using this strategy one can choose from a set of SocialNetworks, representing, for instance, family, friends, and colleagues.

```lua
family = SocialNetwork()
family:add(Jonh)   -- Jonh is an Agent
family:add(Mary)   -- Mary too
family:add(Anekee) -- Anekee too

myself:addSocialNetwork(family, "family") -- myself is also an Agent

friends = SocialNetwork()
friends:add(Mark)
friends:add(Richard)

myself:addSocialNetwork(friends, "friends")

forEachConnection(myself, "family", function(familyMember)
    -- ... do something with my family
end)

forEachConnection(myself, "friends", function(friend)
    -- ... do something with my friends
end)
```

<a name='SNrecomputing'></a>
### How to recompute connections?

<a name='Timer'></a>
## Timer and Event

<a name='TMRadditional'></a>
### Which additional arguments might an Event take?

As default, `Events` are executed in the same order they have been defined within the `Timer`.
Some optional arguments can change this order:
* `start`: a number that defines the first time the `Event` will execute. The default `start` is one.
* `period`: a positive number that defines the periodicity the `Event` will occur. The default `period` is one.
* `priority`: a number that establishes priorities when two `Events` are scheduled at the same time. Lower values indicate higher priority. It can be string values such as `"high"` or `"verylow"`. The default `priority` value is zero.

<a name='TMRwork'></a>
### How does a Timer work?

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

<a name='TMRstop'></a>
### How to stop a simulation?

Just call [`Timer:clear()`](http://www.terrame.org/packages/doc/base/doc/files/Timer.html#clear). As it is usually called from
an `action` of an `Event`, to have access to the `Timer` itself use the second argument of `action` (usually ignored). Note that, if it is called within an `action` of an `Event`, it must `return false`,
otherwise it will be inserted again to the `Timer`. For example:

```lua
mytimer = Timer{
    Event{action = function(_, timer)
        if #society == 0 then
            -- mytimer might not be available here as it was not created yet
            timer:clear()
			return false
        end
    end}
}
```

<a name='TMRremove'></a>
### How to remove an Event from a Timer?

If the the model knows when the `Event` will stop, it can simply `return false` along its
`action`.

<a name='TMRdelay'></a>
### How to create an Event to represent a delayed behavior?



