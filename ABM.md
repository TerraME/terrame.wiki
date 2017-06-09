**This tutorial is under development. It uses code that will work properly only in the next release of TerraME.**

# Agent-Based Modeling with TerraME
_Pedro R. Andrade_

## Summary

* **<a href="#Intro">Introduction</a>**
* **<a href="#Agent">Agent</a>**
* **<a href="#Society">Society</a>**
* **<a href="#Group">Group</a>**
* **<a href="#Network">SocialNetwork</a>**
* **<a href="#Messaging">Messaging</a>**
* **<a href="#Span">Life Span</a>**
* **<a href="#Database">Database Access</a>**
* **<a href="#Placement">Multiple Placement</a>**
* **<a href="#Indirect">Indirect Relations</a>**
* **<a href="#References">References</a>**

<a name='Intro'></a>
## Introduction

TerraME is a multi-paradigm toolkit for developing dynamic models of geospatial phenomena.
In social simulation, the lowest level of modeling where it is possible to describe the minimum entities that act over space is through agent-based modeling, or simply ABM.
This tutorial describes the main TerraME functionalities related to this topic.
Some good introductions to ABM can be found in Gilbert (2007) and Gilbert and Troitzsch (2005).
The main components and functions of the architecture for ABM that will be presented in this document are shown below.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/AgentBasedModelingWithTerraME/types-functions.png">
</p>

Some basic definitions related to the syntax adopted in this document are noteworthy.
To allow a smooth reading, we use names of classes and objects in plain English, avoiding capital letters and words without space between them whenever possible (e.g. cellular space instead of CellularSpace).
Functions are always described with `()` in the end, with the ones that belong to types being described as `Type:function().`
The code presented in this tutorial does not use the concept of `Model`. For versions using `Model`, please see the package [abm](http://www.terrame.org/packages/doc/abm/doc/files/index.html).

<a name='Agent'></a>
## Agent

The basic entity of any agent-based model is the agent.
In TerraME, one agent can be built simply by using a table with attributes and functions, instantiated using the constructor `Agent`.
It enables the agent to perform basic actions that will be described along this chapter.
The only restriction is that it must own at least a user-defined function named `execute()`, which gets the agent itself as argument and describes its behavior.
Take as example the code below.
In this simple script, a `singleFooAgent` has no attributes and performs a random walk each time step.
The constructor `Agent` provides basic functions such as `Agent:walk()`, used in this example.
More available functions can be found [here](http://www.terrame.org/packages/doc/base/doc/files/Agent.html).

```lua
singleFooAgent = Agent{
    execute = function(self)
        self:walk()
    end
}
```

Before performing any action, `singleFooAgent` needs to belong to a `Cell`, as it will use `walk()` to change its spatial location.
Let us put it in a random `Cell` of a 10x10 `CellularSpace` with Moore neighborhood.

```lua
cs = CellularSpace{
    xdim = 10 -- ydim equals to xdim as default
}

cs:createNeighborhood{} -- Moore neighborhood as default
```

To connect `singleFooAgent` and `cs`, it is necessary to create an `Environment`.
Then, `Environment:createPlacement()` puts every `Agent` within the `Environment` in random cells, as shown in the code below.

```lua
e = Environment{
    cs,
    singleFooAgent
}

e:createPlacement{} -- randomly as default
```

To visualize where `singleFooAgent` is located, we can create a `Map` using `cs` as `target`. The location of `singleFooAgent` (the `Cell` where
there is one agent) is painted as blue and the other cells are painted as gray.

```lua
map = Map{
    target = cs,
    grouping = "placement",
    value = {0, 1}, -- zero agents or one agent
    color = {"gray", "blue"}
}
```

In the end, we create a `Timer` with two `Events`, one to activate `singleFooAgent` and the other to update the `map`.
The simulation then executes for a hundred times.

```lua
t = Timer{
    Event{action = singleFooAgent},
    Event{action = map}
}

t:run(100)
```

This simulation will produce the output shown below. The complete source code of this example is available
 [here](https://github.com/TerraME/docs-terrame/raw/master/AgentBasedModelingWithTerraME/singleFoo.lua).

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/AgentBasedModelingWithTerraME/singleFoo.png">
</p>

The output above could also represent the beginning of the simulation, as it only shows where `singleFooAgent` is located.
Let us now trace the cells where `singleFooAgent` was along the simulation. Its behaveior
now sets attribute `washere` of its current cell (`getCell()`) to `"yes"` before walking, to indicate
that `singleFooAgent` has visited the cell along the simulation.

```lua
singleFooAgent = Agent{
    execute = function(self)
        self:getCell().washere = "yes"
        self:walk()
    end
}
```

In the beginning of the simulation, it is necessary to indicate that no cell was visited. The code below declares
a `Cell` named `cell`, that initializes attribute `washere` with `"no"`. It also has a function named `state`, that
gets itself as argument and returns the value of `washere` if it `isEmpty`. Otherwise, when `singleFooAgent` is
within the cell, it returns `"foo"`.

```lua
cell = Cell{
    washere = "no",
    state = function(self)
        if self:isEmpty() then
            return self.washere
        else
            return "foo" -- singleFooAgent is here
        end
    end
}
```

To allow every `Cell` of the `CellularSpace` to have these properties, it is necessary to set argument
`instance` when the `CellularSpace` is created, as shown below. By doing so, every `Cell` will have
the same properties defined in the `instance`.
This idea of `instance` is also used for agents, as presented in the next examples.

```lua
cs = CellularSpace{
    xdim = 10,
    instance = cell
}
```

The `map` now has three possible values: `"no"` (cells not visited by the agent), 
`"yes"` (cells visited by the agent), and `"foo"` (where the agent is).
Note also that we `select` the function `"state"`. As it is a function, `Map` draws
the returning value of this function in each `Cell`. 

```lua
map = Map{
    target = cs,
    select = "state",
    value = {"no", "yes", "foo"},
    color = {"lightGray", "gray", "blue"}
}
```

It is also necessary to create an `Environment`, call `createPlacement`, and instantiate a `Timer` with two
`Events` as in the previous example. The complete source code of this example is available
 [here](https://github.com/TerraME/docs-terrame/raw/master/AgentBasedModelingWithTerraME/singleFoo2.lua).
The final output is shown below.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/AgentBasedModelingWithTerraME/singleFoo2.png">
</p>

<a name='Society'></a>
## Society

Creating agents as presented above is simple, but it may be contraproductive when one needs to have even a small set of agents acting and interacting with each other.
The type that represents a collection of agents with the same set of properties and temporal resolution is called `Society`.
The constructor of a `Society` always requires a `quantity` and an `instance` that contains the basic properties and function `execute()`.
Code below describes a non-foo society with 50 agents that look for an `Agent` named `"foo"` in their neighborhood. In this example, every agent will start with name `"nonfoo"`. In the `execute()`, the agent selects a random neighbor and moves to it if empty (`walkIfEmpty()`). Then it looks in the neighborhood of its current cell (`getCell`) using `forEachNeighbor`. Each time an `Agent` finds an agent named `"foo"` in the neighborhood of the `Cell` it belongs , it prints `"Found a foo agent in the neighborhood"` in the screen.

```lua
myAgent = Agent{
    name = "nonfoo",
    execute = function(self)
        self:walkIfEmpty()

        forEachNeighbor(self:getCell(), function(neigh)
            if neigh:isEmpty() then return end

            if neigh:getAgent().name == "foo" then
                print("Found a foo agent in the neighborhood")
            end
        end)
    end
}

mySociety = Society{
    instance = myAgent,
    quantity = 50
}

mySociety:sample().name = "foo"
```

Each `Cell` of the `CellularSpace` will now have an `owner`, which is `"none"` if it `isEmpty()`, otherwise
the owner will be the name of the `Agent` within the `Cell`. The `CellularSpace` will have 400 cells and
von Neumann neighborhoods. The `wrap` argument connects the opposite borders,
guaranteeing that all `Cells` will have exactly four neighbors.

```lua
cell = Cell{
    owner = function(self)
        if self:isEmpty() then
            return "none"
        else
            return self:getAgent().name
        end
    end
}

cs = CellularSpace{
    xdim = 20,
    instance = cell
}

cs:createNeighborhood{
    strategy = "vonneumann",
    wrap = true
}
```

The same procedure of the last example can be used to distribute the society over `Space`, as shown below.
A call to `Environment:createPlacement()` puts every agent within the `Environment` in the `CellularSpace`. 
The default allocation puts at most one `Agent` in each `Cell`. 
Note that this restriction is only applied to the placement at the beginning of the simulation.
Controlling the maximum number of `Agents` in each `Cell` along the simulation is always up to the modeler in TerraME.

```lua
env = Environment{mySociety, cs}

env:createPlacement{}
```

The final part of the code creates a `Map` with the `owner` of each `Cell`. It displays a `grid` arount each `Cell` and
uses three colors, `"gray"` where there is no agent, `"blue"` for `"foo"` and `"yellow"` for the other agents. The
simulation has two `Events` and simulates for `100` time steps.

```lua
map = Map{
    target = cs,
    select = "owner",
    value = {"none", "foo", "nonfoo"},
    color = {"gray", "blue", "yellow"},
    grid = true
}

t = Timer{
    Event{action = mySociety},
    Event{action = map}
}

t:run(100)
```

The simulation prints `"Found a foo agent in the neighborhood"` in the screen a couple of times.
The final state is shown below. Note that there is only one blue cell, where the `"foo"` agent is located.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/AgentBasedModelingWithTerraME/singleSociety.png">
</p>

Argument `instance` can also be used to easily create initial attributes for agents from statistical distributions.
For example, a population whose individuals have two attributes, `age` and number of `children`. The `age` is based
on a normal distribution with mean 30 and standard deviation 4, while the number of `children` is
based on a Poisson distribution with lambda 2. The two attributes can be described as their distributions, as shown
in the code below, using `Random`. When the `population` is created, each of its `Agents` has as initial value
a `Random:sample()` over these distributions.

In each time step, an `Agent` increases its `age` by one. If it has less than 50 years old it can have a
new child with 10% of probability (`p = 0.1`), according to `reproduce`.

```lua
reproduce = Random{p = 0.1}

person = Agent{
    age = Random{mean = 30, sd = 4},
    children = Random{lambda = 2},
    execute = function(self)
        self.age = self.age + 1

        if self.age < 50 and reproduce:sample() then
            self.children = self.children + 1
        end
    end
}

population = Society{
    instance = person,
    quantity = 100
}
```

To see how the number of `children` evolves over time, we can create a `Chart` using `population` as
`target` and simulate the model for 30 time steps.

```lua
chart = Chart{
    target = population,
    select = "children"
}

t = Timer{
    Event{action = chart},
    Event{action = population}
}

t:run(30)
```

The output of a simulation is shown in the figure below.

In TerraME, agents can also have an optional user-defined function `Agent:init()`,
called when the `Agent` is created. It is useful when one wants to create more complex properties,
such as values that depend on other attributes of the `Agent` itself.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/AgentBasedModelingWithTerraME/population.png">
</p>

<a name='Group'></a>
## Group

Another basic type for agent-based models is `Group`, which is an ordered subset of a society.
Groups are created in the same way of trajectories, except by the fact that they use societies as target instead of cellular spaces.
A filter function returns whether an agent will belong to the group, while a sort defines the group’s traversing order.
Groups are created independently from each other, which means that an agent may enter, leave, or belong to different groups.
Code below shows an example of creating a group that selects agents that have size greater than ten.

```lua
biggers = Group{
    target = society,
    filter = function(agent)
        return agent.size > 10
    end
}

biggers:execute()
```

Groups are similar to trajectories and have properties that can facilitate using agents in the same way that trajectories does for cells.
For example, every time a society is activated, its agents are executed in the same order they were created.
Because of that, calling `Society:execute()` directly is only recommended when the execution order makes no difference in the simulation results.
Whenever it may affect the results, it is better to use groups instead of societies.
Groups can be used to establish a traversing order, such as shown in Code below, where agents that have larger size will be executed first.
In the code, before executing the agents a second time, the group is rebuilt, which is necessary when the attributes used in the sort functions change along the simulation and these changes need to be taken into account by the model.

```lua
biggersFirst = Group{
    target = society,
    sort = function(a1, a2)
        return a1.size > a2.size
    end

biggersFirst:execute()
biggersFirst:rebuild()
biggersFirst:execute()
```

Argument select is optional, making possible to create a group covering the whole society to establish a new traversing order according to some rule.
Sort is also optional, which is useful when one wants to create subsets of a society where the execution order makes difference, or when the group needs to be executed randomly by calling `Group:randomize()`, as shown in code below.
`Group` inherits all functions of `Society`. Functions such as `Society:execute()` can be called directly from the `Group`, applying such functions only for the agents within the group.

```lua
males = Group{
    target = society,
    filter = function(agent)
        return agent.sex == "male"
    end
}

males:randomize()
males:execute()
```

<a name='Network'></a>
## SocialNetwork

In addition to the connection to cells, agents can also be connected directly to other agents to represent relations such as a friendship, a marriage, or just a contact. 
TerraME provides a class called social network to work with such connections. 
A `SocialNetwork` is a set of agents that preferably belong to the same society.
It can be used to represent the connections of a given agent.
Code below creates a `SocialNetwork` with two agents, john and mary.
When the social network is added to myself through `Agent:addSocialNetwork()`, it connects myself to john and mary.
Note that this code does not establish any connection between john and mary.
The second-order function `forEachConnection()` allows one to traverse the `SocialNetwork`.

```lua
soc = Society{...}

john   = soc:sample() -- get a random agent from the society
mary   = soc:sample()
myself = soc:sample()

friends = SocialNetwork()
friends:add(john)
friends:add(mary)

myself:addSocialNetwork(friends) -- adding two connections to myself

print(myself:getSocialNetwork():size())

forEachConnection(myself, function(friend)
    print(friend.name)
end)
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
    -- ...
end)

forEachConnection(myself, "friends", function(friend)
    -- ...
end)
```

The concept of social network has two interpretations in TerraME.
The first one was presented in the last examples and is related individuals: the social network of an agent represents its connections.
The second interpretation is related to societies.
A social network for a society represents the overall individual social networks of its agents.
With this in mind, TerraME provides function `Society:createSocialNetwork()` to create networks for each agent within a given society.
Code below presents a code to create a social network where each agent has connections to five other random agents.
Note that, after creating the `SocialNetwork`, the connections will not change unless explicitly defined by the modeller.

```lua
soc:createSocialNetwork{quantity = 5, name = "veryfriendones"}

ag = soc:sample()

forEachConnection(ag, "veryfriendones", function(friend)
    friend.veryfriendones = friend.veryfriendones + 1
end)
```

When it is required to build a social network between agents of different societies, it possible to use the argument target.
Code below creates relations between two societies, connecting five students to each professor.
Using symmetric true indicates that if a student is connected to a given professor than the professor will also be connected to the student, and vice-versa.

```lua
professors:createSocialNetwork{
    target = students,
    quantity = 5,
    symmetric = true
}
```

<a name='Messaging'></a>
## Messaging

TerraME has a very simple environment for exchanging messages between agents.
It uses Lua facilities to describe the content of a message, storing them as tables.
Function `Agent:message()` is the way an agent can exchange information with other agents.
The only compulsory argument of the table is the receiver; the other ones depend on the model and can be used freely by the modeler.
Code below describes a simple message, where an agent sends a message for its fellow with 100 units of money.

```lua
agent:message{receiver = myFellow, content = "money", value = 100}
```

This function can be called everywhere inside the description of the Agent’s behavior. For example, in 

```lua
myagent = Agent{
    execute = function(self)
        forEachConnection(self, "friends", function(friend)
            self:message{receiver = friend, content = "beertonight"}
        end
    end
}
```

When a message is sent, the receiver gets it through an internal function called `Agent:on_message()`, which must be implemented by the modeler in order to correctly follow up the communication.
Usually, `Agent:on_message()` is implemented in the constructor of the agent, allowing all the agents within a society to have the same general behavior.
If `Agent:on_message()` is not implemented for an agent that needs to receive a message then a warning will be generated by the simulation.
Code below shows an example of receiving a message.
The message is a table with several attributes.
Every attribute created by the sender is available in this table, plus some attributes added by TerraME.
For example, the receiver can identify who sent the message through the attribute sender.
It may answer a message in two ways.
It can send a new message normally using `Agent:message()`, forcing the original sender to get the answer in its own `Agent:on_message()`, interpret it, and then continue its execution at the point where the first message was sent.

```lua
function agent.on_message(self, message)
    if message.content == "money" then
        self.money = self.money + message.value
        self:message{receiver = message.sender, content = "thanks"}
    end
end
```

Another option is to send a message through the returning value of `Agent:on_message()`, as shown in code below.
In this case, the sender will receive the answer as a result of its `Agent:message()` call, avoiding large stacks of messages when the communication involves exchanging lots of messages.

```lua
function agent.on_message(self, message)
    if message.content == "money" then
        self.money = self.money + message.value
        return{content = "thanks"}
    end
end
```

Messages can also have a parameter subject.
It is a string that indicates which function of the receiver will be called whenever the message arrives.
It facilitates implementing a model where there are different behaviors for different subjects of messages.
In TerraME, a message with subject `"x"` will be received by a function called `on_x()`.
As the default way of receiving messages is through `"on_message"`, the default subject of a message is `"message"`.
Code below presents one example of two subjects, `"hello"` and `"goodbye"`, each one with a different behavior associated.

```lua
citizen = Agent{
    -- ...
    on_hello = function(self, message)
        self:addConnection(message.sender)
    end,
    on_goodbye = function(self, message)
        self:removeConnection(message.sender)
    end
}

-- jonh, mary, and joane are citizens
john:message{subject = "hello", receiver = mary}
john:message{subject = "goodbye", receiver = joann}
```

The messages presented so far require an immediate response of the receiver for the agent to continue its behavior.
This type of message is called synchronous.
Another option to exchange messages in TerraME is by using asynchronous messages.
Messages sent asynchronously go to a pool within the society the agent belongs and stay there until some `Society:synchronize()` call.
These messages have a temporal delay that indicates how long the message needs to wait until finally delivered.
Code below shows an example of sending asynchronous messages between agents.
Note that `Society:synchronize()` is very different from `CellularSpace:synchronize()`.
Each one has its own objective and does not affect the other.

```lua
paul:message{receiver = john, delay = 1, content = "greetings"}
paul:message{receiver = john, delay = 3, content = "farewell"}

society:synchronize() -- greetings
society:synchronize()
society:synchronize() -- farewell
```

`Society:synchronize()` has one optional argument to depict the temporal interval between the last synchronization and the current one.
The default value is the last synchronization plus one.
See for example Code below, where different synchronize points are used.

```lua
paul:message{receiver = anne, delay = 1, content = "greetings"}
paul:message{receiver = anne, delay = 2, content = "takethis", x = 3}
paul:message{receiver = anne, delay = 2.5, content = "farewell"}
paul:message{receiver = anne, delay = 5, content = "whereareyou"}

society:synchronize()    -- greetings (until time 1)
society:synchronize(1.6) -- takethis, farewell (until time 2.6)
society:synchronize()    -- nothing happens (until time 3.6)
society:synchronize(4)   -- whereareyou (until time 7.6)
```

Messages sent asynchronously are not directly connected to the simulation time by default.
To link them, it is possible to put a society as the action of an event, as described in code below.
Every time this event is activated, the society synchronizes its messages after executing its agents, connecting the synchronization interval to the period of the event.

```lua
t = Timer{
    Event{action = soc} -- soc:execute() then soc:synchronize()
}
```

<a name='Span'></a>
## Life span

Mainly in models that do not use real world data, agents may have a life span.
TerraME provides functions `Agent:die()` and `Agent:reproduce()` to deal with this.
`Agent:die()` removes the agent from the society it belongs as well as its placement relations.
It is recommended that the agent should die at the end of its execution because this call does not stop the agent immediately.
The other function, `Agent:reproduce()`, creates a new agent similar to the parent, with the same placement relations, and puts it into the same society.

Code below shows part of the source code of the well-known predator-prey model.
In this model, there are two types of agents, predators and preys, which belong to two different societies.
Preys feed grass, while predators feed preys.
Each predator kills at most one prey each time it is executed.
Because of that, when it finds a prey in the cell it belongs, the function taken as argument of `forEachAgent()` returns false to stop looking for other agents within the same cell.
Whenever one of these agents reaches 50 of energy, it reproduces.
On the other side, if someone’s energy ends up, it dies.
In this code, both have a common set of actions that are implemented within a single function.

There is no problem on calling `Agent:die()` to agents in other societies, as in the predator-prey example.
However, it is not recommended to kill another agent that is scheduled to execute in the same `Event` of the current execution of an agent (e.g. when they share the same society).
In this case it is better to have a third entity to work as a mediator.
Code below shows one example where a mediator called master manages the agents that need to be removed from the simulation.
It gets messages with the target agents and stores them in a group.
After the society executes, the master removes the agents in the list, ensuring that each predator that is alive will have the opportunity to be executed in each time step.

<a name='Database'></a>
## Database Access

Societies can be retrieved from external sources, instead of being built from scratch along the simulation.
Any data set can be materialized as a Society, in such a way that each entity of the given set will produce an agent.
For example, suppose that a database contains a layer of polygons representing the farms of a given region, as shown below.

Using this database, we can build a society describing where the data is stored (dbms, database, user and layer) and an instance to describe the overall behavior of its agents.
Code below shows an example of loading a society from a database.
For each polygon of the layer santarem, an `Agent` will be created with the attributes of the polygon plus the attributes and functions defined by the instance farmer.

```lua
farmer = Agent{
    -- ...
}

soc = Society{
    file = "santarem.shp"
}

soc:execute()
```

In the case where the external source is a geospatial database, the relations within and between societies as well as placement relations can also be retrieved.
To accomplish that, the modeler needs to execute the necessary algorithms to create the graph with the specific operations and save the results.
Examples of operations related to each of the four possible types of relations are depicted in Table 1.
They are:
 * **agent→cell**: A layer of polygons representing farms can be connected to a layer of squared cells to represent the minimum spatial partitions where the agent, a farmer, can take its land change decisions. Each farm can be connected to the cells whose overlay is more than half the cell.
 * **cell→agent**: A set of cells can be connected to a set of points, representing the locations of human beings, according to the result of the within predicate.
 * **cell→cell**: A cellular space can have its cells connected to those within a given traveling time radius, considering different velocities of each road.
 * **agent→agent**: Factories represented as points can be connected to those within a given distance radius that depends on some property of the agents.

![amaz](https://github.com/TerraME/docs-terrame/raw/master/AgentBasedModelingWithTerraME/relations.png)

TerraME loads only attributes from a database.
It considers that, instead of agents having to query a geographic database whenever they need an answer about a specific spatial structure, the representation of space within the model is already ﬁlled with all the necessary data by means of attributes or relations.
We assume the modeler previously knows the queries the agents may perform along the simulation.
For example, a neighborhood could represent a suitability map, where the neighbors of a cell represent a criteria such as visibility or possible movements.
It can be considered a limitation of this approach, but it is a way to consider the problem of using geospatial data, with the advantage of separating GIS functions from the simulation.
The idea is that both applications can work harmonically but separately.

Filling the whole space with the results of the queries commonly requires more time than performing a couple simulations.
However, once the data is already in the database, the simulation runs faster because there is no need to maintain a connection to a geographic database to perform the same queries repeatedly.
Depending on the application, it can even be considered an advantage, once repeating simulations is a common procedure for studying the overall behavior of a model.
Reading relations that involve a single society can be performed directly trough `Society:loadSocialNetwork()`.
When reading from a society loaded from a database, it is possible to load the relations simply by passing the id of the GPM in the database, as shown in code below.
Loading relations from a database is safer because verifying whether the correct collection of objects is being used is in charge of TerraME.
Otherwise, it will be up to the modeler.

```lua
soc:loadSocialNetwork{file = "myfile.gal"}
```

To create relations involving a `Society` and another set, be it a `Society` or a `CellularSpace`, it is necessary to instantiate an `Environment` previously.
Two functions can then be used to retrieve the relations: `Environment:loadPlacement()` and `Environment:loadSocialNetwork()`.
The first one establishes relations between a society and a cellular space, while the latter loads relations between two societies.
The same rules are applied to manipulate relations created from these two functions or from scratch.
Take as example the `Society` presented in Code 21, a layer of cells of Figure 3 stored in the same database, and a file with a GPM storing the relations between the society and the cells, indicating which farm each cell belongs.
Code below describes an example of how to load the connections between the agents and the cells.
In this example, each agent chooses a random cell it owns and changes its cover to pasture.

```lua
cs = Society{
    database = "amazonia",
    dbms = "mysql",
    user = "andrade",
    layer = "cells"
}

env = Environment{
    nonFooSociety,
    cs
}

env:loadPlacement{file = "mygpm.gpm"}

forEachAgent(nonFooSociety, function(agent)
        agent:getPlacement():sample().cover = "pasture"
    end)
end)
```

<a name='Placement'></a>
## Multiple Placement

Placement is usually related to the physical location of an agent.
However, it is possible that an agent needs to be connected to cells by multiple reasons.
One can own one or more cells and have others as target for something.
Therefore it might be necessary for an agent to be connected to multiple cells at the same time, but differentiate some of its connections.
For example, one agent can be physically in a cell, live in a house located in a second cell, and work in a building within a third cell.
The basic way of using placement functions in TerraME allows the modeler to work with one type of placement, but each function that deals with placement has an optional argument that names the relation to be used.
For example, function createPlacement has another argument with its name.
Code below creates two placements: a renting relation is instantiated without any agent (void) and a workplace filled with one random cell for each element.

```lua
env = Environment{cellspace, society}

env:createPlacement{strategy = "random", name = "workplace"}
env:createPlacement{strategy = "void", name = "renting"}
```

Code below describes how to change relations in these placements. In this sense, calling `Agent:enter()`, `Agent:move()`, or `Agent:leave()` changes the relation of a given placement, keeping the other placements unchanged.

```lua
agent:enter(onecell, "renting")      -- choose a house to live
agent:move(anothercell, "workplace") -- change the workplace
```

The relations created previously are bidirected, which means that TerraME stores the cells connected to an agent within the agent and the agents connected to a cell within the cell.
Functions `Agent:enter()`, `Agent:move()`, and `Agent:leave()` control both connections to change the relations properly.
It is also possible to create one-sided relations in the case where the relation in the opposite direction is not necessary.
For example, it might be necessary to have a set of cells that one agent wants to buy, being useless to know, for any given cell, which agents want to buy them.
This kind of situation can always be implemented with bidirected relations, but one can save memory by creating the placement directly from the Society or from the CellularSpace, instead of from the Environment.
Internally, TerraME uses groups and trajectories to store these relations.
Each placement has an index, which must be a name different from any other attribute of the agents and cells it is going to be related.
As default, placement relations are stored in a variable called `"placement"`, with object `agent.cells` (`cell.agents`) being a pointer to `agent.placement.cells` (`cell.placement.agents`) to allow using forEach functions directly.
Other placement relations do not have this facility, requiring to be traversed manually, as presented in code below.

```lua
myPlacementFunction = function(cell)
   -- ...
end)

forEachCell(agent, myPlacementFunction)
forEachCell(agent.placement, myPlacementFunction) -- same as previous
forEachCell(agent.renting, myPlacementFunction)
```

As placement relations are stored as groups and trajectories, the modeler can manipulate them directly as well as use the three basic placement functions (enter, leave, and move).
Code 27 shows examples of both strategies, which have a small but important difference.
Strategy (a) adds a new cell to the agent, while (b) does the same and, furthermore, adds the agent to the new cell.
Because of that, (a) is recommended for one-sided relations, while (b) can only be used to handle symmetric relations.
In this sense, Code 25 cannot be used to create the relations manipulated by Code 24 because renting is a one-sided relation.

```lua
forEachAgent(society, function(agent)
    for i = 1, 10 do
        agent.workplace:add(cellspace:sample())       -- (a)
        agent:enter(cellspace:sample(), "workplace")  -- (b)
    end
end
```

<a name='Indirect'></a>
## Indirect Relations

The common way to store relations in TerraME is by using a direct connection between objects.
This strategy was used in all the previous examples.
Although simple, this way of working with relations has two limitations related to computational efficiency: There may exist relations that depend upon other relations, also called indirect (Torrens and Benenson, 2005).
Indirect relations stored as direct connections must be recomputed every time step, even if they are not used by any entity of the model.
Storing all relations explicitly is usually the part of the simulation that consumes most of the allocated memory.
Sometimes it is preferable to spend more processing time to save memory, being acceptable to need more time to return the relations of a given entity as long as the adopted strategy saves memory.
To overcome this hurdle, TerraME allows the modeler to create relations which are computed dynamically and do not require memory to be stored explicitly along the simulation.
Take for instance a social network where a given agent is connected to each other agent that belong to the neighbor cells of the agent’s current cell.
It is never efficient to store this relation explicitly as long as the agents relocate frequently.
Code below describes how to create an indirect relation to compute such relation.
Function `Agent:addSocialNetwork()` can get social networks or functions that return social networks as argument.
Although they are quite different from static relations, once the criteria that creates them is established, they can be used transparently by the modeler, as if they were static relations, for instance to execute `forEachConnection()`.

```lua
runfunction = function(agent)
    local rs = SocialNetwork()
    forEachNeighbor(agent:getCell(), function(neigh)
         forEachAgent(neigh, function(agentwithin)
             rs:add(agentwithin)
         end)
     end)
     return rs
end

agent:addSocialNetwork(runfunction, "neighborhood")

forEachConnection(agent, "neighborhood", function(other)
    -- ...
end)
```

Some strategies to create indirect relations are available in TerraME by means of `Society:createSocialNetwork()`.
For example, the code below describes how to apply the indirect relation of Code 28 to a whole society using a Moore neighborhood.
Note that this neighborhood needs to be generated by the modeler in the cellular space where the agents have placement relations to ensure that the indirect relations will work properly.

```lua
soc:createSocialNetwork{
    neighbor = "moore"
    name = "byneighbor"
}

agent = soc:sample()

forEachConnection(agent, "byneighbor", function(other)
    -- ...
end)
```

<a name='References'></a>
## References

N. Gilbert (2007). Agent-Based Models (Quantitative Applications in the Social Sciences). 153. SAGE Publications.

N. Gilbert and K. G. Troitzsch (2005). Simulation for the Social Scientist. Open University Press.

P. Torrens and I. Benenson (2005). Geographical automata systems. International Journal of Geographical Information Science (IJGIS), v. 19, n. 4, p. 385–412.
