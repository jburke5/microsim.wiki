Treatment strategies are treatment interventions, deviations from the standard of care.

### Treatment Strategies and Person Objects

When a Person object is initialized, a treatment strategies dictionary is passed as an argument.
The dictionary is stored as an attribute on the Person object _treatmentStrategies.
Because the Person object does not store any models, in the Person advance function, the models for 
obtaining the future treatment strategy values need to be provided.

There is a significant difference currently on how the simulation uses treatment strategies and default treatments.
Default treatments affect risk factors indirectly, through the risk factor predictive models.
Treatment strategies on the other hand affect directly, instantaneously, risk factors of the Person object.
This is why the Person object advance function includes the call to the function advance_treatment_strategies_and_update_risk_factors.
Once a treatment strategy for the next time step is obtained, the simulation needs to update, that is modify, the risk factors
that were obtained from the risk factor models.

Every Person object stores its status of the application of each treatment strategy.
The status is an attribute of the TreatmentStrategyStatus class.
Each Person object needs to know if it is the beginning, the middle, or the end of a treatment strategy application because at each step,
depending on the status, risk factors are affected differently.
For example, if at the beginning of a treatment strategy the blood pressure of a Person object is lowered, then in the middle of
this strategy the blood pressure will no longer be affected by the strategy but if the strategy is ended at some point in time,
then the blood pressure of the Person object will increase.

### Treatment Strategies and Population Objects

Similarly with Person objects, Population objects do not store any treatment strategies.
Thus, when a Population needs to predict its future, using the advance function, the treatment strategy will need to 
be provided as an argument.
If no treatment strategy is provided in the Population advance function, then the assumption is that we will advance
the Population under standard treatment only.

### Treatment Strategies and Trial Objects

When a Trial object is created, the treatment strategies need to be specified. 
Each Trial object stores all treatment strategies for all of its Population objects, one for each.
When a Trial advances one of its Populations to the future, it will pass to the Population advance function
the treatment strategy assigned for that Population object.

### Add New Treatment Strategy

A new treatment strategy must be defined in a new class, say NewTreatmentStrategy.
Upon initialization, NewTreatmentStrategy will need to set the status attribute to TreatmentStrategyStatus.BEGIN. 
NewTreatmentStrategy must have two functions: get_updated_treatments and get_updated_risk_factors.
These two functions are used by Person objects when they are predicting their future, with their advance function.
Both functions return a dictionary.
In get_updated_risk_factors, the dictionary keys are risk factors, either DynamicRiskFactorsType or StaticRiskFactorsType.
In get_updated_treatments, the keys are DefaultTreatmentsType.
The values of these two dictionaries are the values of these quantities the Person object will have with the application of this
treatment strategy.
These two functions may utilize the status of the treatment strategy in their logic, perhaps in a way similar to the 
blood pressure treatment strategies that currently exist.

The new treatment strategy should also be added in the class TreatmentStrategiesType and either in the ContinuousTreatmentStrategiesType or
the CategoricalTreatmentStrategiesType in treatment.py




