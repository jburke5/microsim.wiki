
#### Trial Object State
Trial objects store information about one or more Population objects.
The state of a Trial object consists of the states of all Population objects in the Trial.
Thus it includes the past and present risk factors, the past and present treatments, the past and present outcomes of all Person objects in all Populations
in the Trial object.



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

#### Trial Object Models
Trial objects include one or more models for treatments.
Because a Trial object includes one or more Populations, through its Populations, a Trial object also includes
models for risk factors and outcomes.
Thus, a Trial object can predict the future state of a Population that represents the standard of care in the USA,
and the future state of a Population object that represents an intervention with the use of a treatment model.

![trial-and-population](https://github.com/jburke5/microsim/blob/master/docs/img/trial-and-population.png)