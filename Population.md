#### Population Object State
Population objects store information about one or more Person objects.
The state of a Population object consists of the states of all Person objects in the Population, thus it includes the past and present risk factors,
the past and present treatments, the past and present outcomes of all Person objects in the Population.

#### Population Object Functions
The most important function of a Population object allow it to modify its present state by predicting its future state
and advancing to that future state.
So, a Population object, with the use of the advance function, can predict the future risk factors,
the future treatments, and the future outcomes for all of its Person objects.
Other functions of a Population object can report information about the state of that Population object, for example,
what percentage of its Person objects had a stroke.
This is accomplished by applying the Person object function about the presence of a stroke outcome to all Person objects
of the Population.

#### Population Object Models
Population objects include models for risk factors and outcomes (not for treatments).
These models represent a self-consistent way to represent risk factors and outcomes in the USA as is, 
without any intervention.
Thus, a Population object can, without any additional models, predict the future of its Person objects (risk factors and outcomes) in
a way that represents standard care in the USA.
In order to predict the future state of a Population object in a way that represents an intervention that is not
part of the USA care standard, then models for that treatment intervention will need to be provided to the 
Population object advance function as treatment models.

You will find an example of a population's state, functions and models [here](https://github.com/deligkaris/microsimNotebooks/blob/main/introductionToPopulation.ipynb).

![person-and-population](https://github.com/jburke5/microsim/blob/master/docs/img/person-and-population.png)