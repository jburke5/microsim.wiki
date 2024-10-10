### Motivation

Object factories help accomplish two goals:
- Help organize the information needed to create Person and Population objects
- Help easily create one or more Person or Population objects

For example, in order to create a Person object, the initial state of that object needs to be provided to the Person class in an organized way
and the person factory helps in organizing that information.
The same applies for creating a Population object.
In addition, there is a need for a Population object to create several Person objects, most often hundreds of thousands Person objects,
and for a Trial object to create one or more Population objects.
Object factories, one for Person objects and one for Population objects, were created.

Currently, there is no need to simultaneously create a large number of Trial objects, so a Trial object factory does not exist.

Each object factory returns an object of always the same class, for example, the Person Factory always returns a Person object
and the Population Factory always returns a Population object.

### Person Factory

In order to create a Person object, a string and five dictionaries are required.
The string will be the name of the Person object and the dictionaries correspond to information about
the Person object's static risk factors, dynamic risk factors, treatments, treatment strategies, and outcomes.
It is possible that the data source where the initial Person object information originates from, eg NHANES, does not include all the information that we need to initialize the object.
For example, the NHANES data do not include information about PVD and AFIB yet a NHANES Person Object needs this kind of information. 
In those cases, the person factory can use models to obtain initial estimates of the missing quantities.

You will find an example of how the Person Factory can be used [here](https://github.com/deligkaris/microsimNotebooks/blob/main/introductionToPerson.ipynb).

### Population Factory

In order to create a Population object, a Pandas Series object and a Population Model Repository are required.
The Pandas Series object holds all Person objects of the Population.
The Population Model Repository holds all models the Population will use in order to advance to the future.
A Population object requires models for risk factors, default treatments, and outcomes.

A Population Factory will use a data source and the Person Factory to create its people, the Pandas Series object.
A Population Factory will also use model repositories to create the Population Model Repository object.
With these two objects, a Population Factory can instantiate a Population object and return it.

It is important to keep in mind that the models used in the Population Model Repository need to create a self-consistent set
of models.
For example, the outcome model repository used in a Population must be one that was developed from the same data source
as the risk factor model repository.

You will find an example of how the population factory can be used [here](https://github.com/deligkaris/microsimNotebooks/blob/main/introductionToPopulation.ipynb).


