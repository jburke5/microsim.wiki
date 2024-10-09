
#### Person Object State
Person objects store information regarding a person's past and present.
There are 3 types of information that Person objects store: risk factors, treatments and outcomes.
The state of a Person object consists of all of its risk factors, treatments and outcomes, past and present.
Thus, a Person object stores information about its past and current risk factors, past and current treatments, past and current outcomes.

#### Person Object Functions
The most important function of a Person object allow it to modify its state by predicting its future state and advancing
in that future state.
So, a Person object can predict future risk factors, future treatments and future outcomes.
This information is used to alter the object's state by making the predicted future state to be the current state of the 
Person object by advancing time by one year.
In Microsim, the function used for this is called ''advance'', since the object is advancing to the future.
Other functions of a Person object can report information about its state, for example, 
if that object ever had a stroke outcome.

#### Person Object Models
Person objects do not include any models currently.
Because a Person object's state includes its risk factors, treatments and outcomes, 
the advance (to the future) function of a Person object requires models for risk factors, treatments and outcomes.

You will find an example of a person's state, functions and models [here](https://github.com/deligkaris/microsimNotebooks/blob/main/introductionToPerson.ipynb).

![person](https://github.com/jburke5/microsim/blob/master/docs/img/person.png)