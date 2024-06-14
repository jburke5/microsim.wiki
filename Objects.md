Currently, there are 3 main objects in Microsim: Person objects, Population objects and Trial objects.
The entire simulation is centered around these 3 objects.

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

#### Person Object State
Person objects store information regarding a person's past and present.
There are 3 types of information that Person objects store: risk factors, treatments and outcomes.
The state of a Person object consists of all of its risk factors, treatments and outcomes, past and present.
Thus, a Person object stores information about its past and current risk factors, past and current treatments, past and current outcomes.

#### Population Object State
Population objects store information about one or more Person objects.
The state of a Population object consists of the states of all Person objects in the Population, thus it includes the past and present risk factors,
the past and present treatments, the past and present outcomes of all Person objects in the Population.

#### Trial Object State
Trial objects store information about one or more Population objects.
The state of a Trial object consists of the states of all Population objects in the Trial.
Thus it includes the past and present risk factors, the past and present treatments, the past and present outcomes of all Person objects in all Populations
in the Trial object.

### Object Functions
The hierarchy of the Person, Population and Trial objects is also reflected on the functions of these objects.
Functions of a Population object may utilize functions of its Person objects and similarly functions of a Trial object may
utilize functions of its Population objects.
Typically an object's functions allow it to either modify its state or report useful information about its state.
When a function is applied on an object, it uses information from the object's state, it may utilize the object's models, 
and may require additional models.

#### Person Object Functions
The most important function of a Person object allow it to modify its state by predicting its future state and advancing
in that future state.
So, a Person object can predict future risk factors, future treatments and future outcomes.
This information is used to alter the object's state by making the predicted future state to be the current state of the 
Person object by advancing time by one year.
In Microsim, the function used for this is called ''advance'', since the object is advancing to the future.
Other functions of a Person object can report information about its state, for example, 
if that object ever had a stroke outcome.

#### Population Object Functions
The most important function of a Population object allow it to modify its present state by predicting its future state
and advancing to that future state.
So, a Population object, with the use of the advance function, can predict the future risk factors,
the future treatments, and the future outcomes for all of its Person objects.
Other functions of a Population object can report information about the state of that Population object, for example,
what percentage of its Person objects had a stroke.
This is accomplished by applying the Person object function about the presence of a stroke outcome to all Person objects
of the Population.

#### Trial Object Functions
The most important function of a Trial object allow it to modify its state by predicting the future state and advancing
to that future state.
So, a Trial object, with the use of the run function (we use the term run and not advance because in clinical trials
run is the way we typically describe the advancement of a trial to the future) can predict the future risk factors,
the future treatments, and the future outcomes for all of its Populations, and hence for all of their Person objects.
Other functions of a Trial object can report information about the state of that Trial object, for example,
the stroke relative risk.
This information is obtained by applying the Population object function that returns the percentage of Person
objects with stroke to two Population objects, the treated and the control.
As described above, the Population objects then subsequently apply a Person function to all of their Person objects.
Thus, the object hierarchy is used to keep the code organized in that way.

### Object Models
The hierarchy of the Person, Population and Trial objects is also reflected on the models of these objects.
Models of a Population object are used in all of its Person objects, and similarly, models of a Trial object are
used in its Population objects.

#### Person Object Models
Person objects do not include any models currently.
Because a Person object's state includes its risk factors, treatments and outcomes, 
the advance (to the future) function of a Person object requires models for risk factors, treatments and outcomes.

#### Population Object Models
Population objects include models for risk factors and outcomes (not for treatments).
These models represent a self-consistent way to represent risk factors and outcomes in the USA as is, 
without any intervention.
Thus, a Population object can, without any additional models, predict the future of its Person objects (risk factors and outcomes) in
a way that represents standard care in the USA.
In order to predict the future state of a Population object in a way that represents an intervention that is not
part of the USA care standard, then models for that treatment intervention will need to be provided to the 
Population object advance function as treatment models.

#### Trial Object Models
Trial objects include one or more models for treatments.
Because a Trial object includes one or more Populations, through its Populations, a Trial object also includes
models for risk factors and outcomes.
Thus, a Trial object can predict the future state of a Population that represents the standard of care in the USA,
and the future state of a Population object that represents an intervention with the use of a treatment model.

### Summary

![person](https://github.com/jburke5/microsim/blob/master/docs/img/person.png)

![person-and-population](https://github.com/jburke5/microsim/blob/master/docs/img/person-and-population.png)

![trial-and-population](https://github.com/jburke5/microsim/blob/master/docs/img/trial-and-population.png)

