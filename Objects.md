Currently, there are 3 main objects in Microsim: Person objects, Population objects and Trial objects.
The entire simulation is centered around these three objects.
This wiki page will provide an overview of these three objects.
For more details on each of these objects, please see the [[Person wiki page|Person]], [[Population wiki page|Population]] and the 
[[Trial wiki page|Trial]].

![microsim-objects](https://github.com/jburke5/microsim/blob/master/docs/img/objects.png)

### Objects
Each object includes mainly 3 things: 
- its state 
- its functions 
- its models

![state-function-models](https://github.com/jburke5/microsim/blob/master/docs/img/object.png)

An object's state is essentially the information it stores about its past and present, what an object ''knows''.
An object's functions are about what the object ''can do''.
An object's models are specific ''instructions'' that some of the object's functions require.
For example, a Person object has a state which is defined by the information it stores about its past and present.
A Person object also has functions which allow the object to ''do things''.
A Person object does not include any models at this point.
Similarly, Population objects store information, have functions and models, and the same is true for Trial objects.

### Object Hierarchy
Person, Population and Trial objects have a level of organization, that is, there is a hierarchy in these simulation objects.
Person objects are at the lowest level in Microsim, they are the lowest level building blocks of the simulation. 
Population objects are the next highest level object because a Population object consists of, among other things, one or more Person objects.
Trial objects are the next highest level object because a Trial object consists of, among other things, one or more Population objects.

When a simulation uses the highest level object, a Trial object, then the hierarchy is used by having all Person objects reporting to the Population object they belong to, and a Population object reports to the Trial object it belongs to. A Trial object will not obtain information directly from a Person object.

![object-hierarchy](https://github.com/jburke5/microsim/blob/master/docs/img/hierarchy.png)

### Object States
The hierarchy of the Person, Population and Trial objects is reflected on the states of these objects.
The state of a Population object is essentially the set of the states of all of its Person objects.
Similarly, the state of a Trial object is the set of the states of all of its Population objects, which is really
 the superset of the states of all Person objects of all of its Populations.

### Object Functions
The hierarchy of the Person, Population and Trial objects is also reflected on the functions of these objects.
Functions of a Population object may utilize functions of its Person objects and similarly functions of a Trial object may
utilize functions of its Population objects.
Typically an object's functions allow it to either modify its state or report useful information about its state.
When a function is applied on an object, it uses information from the object's state, it may utilize the object's models, 
and may require additional models.


### Object Models
The hierarchy of the Person, Population and Trial objects is also reflected on the models of these objects.
Models of a Population object are used in all of its Person objects, and similarly, models of a Trial object are
used in its Population objects.


