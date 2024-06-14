### Default Treatments and Person Objects

During initialization of a Person object a default treatments dictionary is provided.
The keys are of DefaultTreatmentsType and the values are the initial values of those treatments (as the 0 index element of a list).
Every default treatment is then added as an attribute on the Person object.
For example, if the default treatments dictionary has a key "statin", then the Person object will have an attribute _statin.
These default treatments are of list type because they are updated with every time step.
Therefore, for a Person object to advance to the future, it requires models for each default treatment.
As mentioned in the Objects wiki page, Person objects do not store any predictive models, therefore to use the
advance function of a Person object, default treatment predictive models must be provided as arguments.

### Default Treatments and Population Objects

A Population object consists of its set of Person objects and the PopulationModelRepository.
Therefore a Population object includes in the state of its Person objects the initial values of default treatments.
A Population object therefore also includes models for all default treatments in the PopulationModelRepository.
Once you have a Population instance you can advance to the future the default treatments of all Person objects of the Population
without the need of additional models.
This future however of the Person objects will represent their future under the typical standard of care, that is, 
without any deviations from the standard of care.

### Add New Default Treatment

The first step would be to add the new treatment in the DefaultTreatmentsType class.
Currently, the order of these is irrelevant, so any position would work.

Then in your favorite DefaultTreatmentModelRepository._repository you will need a key:value pair.
The key will need to be the new entry in the DefaultTreatmentsType class and the value will be the
Model object that will be used to predict the future value of the treatment for a Person object.

Finally, you will need to create the Model class for the new treatment.
The Model object will need to have a get_next_treatment function that returns the predicted future value of the treatment.

