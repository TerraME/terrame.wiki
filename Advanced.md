**This document is under development.**

# Advanced Functionalities
_Pedro R. Andrade_

This tutorial describes advanced features for the basic TerraME types.

## Summary

* **<a href="#SocialNetwork">SocialNetwork</a>**
* **<a href="#Timer">Timer</a>**

<a name='SocialNetwork'></a>
## SocialNetwork
It is possible to create a `SocialNetwork` from scratch in TerraME.
Code below creates a `SocialNetwork` with two agents, john and mary.
When the social network is added to myself through `Agent:addSocialNetwork()`, it connects myself to john and mary.
Note that this code does not establish any connection between john and mary.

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

<a name='Timer'></a>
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


