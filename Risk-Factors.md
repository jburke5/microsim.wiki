### Static/Dynamic Risk Factors

Risk factors are placed in two categories: static and dynamic.
Static risk factors are the ones that will not change for a Person object.
Dynamic risk factors are the ones that in principle can change for a Person object from year to year.

The main difference between the two categories of risk factors is that models are needed only for the dynamic
risk factors.
So, in order to advance a Person object, models for the dynamic risk factors need to be provided.

### Risk Factors and Person Objects

Dynamic risk factors are represented in the Person object as a list, 
with the 0 indexed element of the list the initial risk factor value.
The 1 index element of the list represents the risk factor value 1 year later.
For example, the age dynamic risk factor of a Person object may be
represented by the list [29, 30, 31, 32] with the integer 29 representing the age of the Person object at initialization,
the integer 30 represents the age of the Person object one year later and so on.

Static risk factors are represented typically as a categorical variable.
For example, the education static risk factor is represented by an Education Object, eg Education.HIGHSCHOOLGRADUATE.

### Risk Factors and Population Objects

A Population Model Repository requires objects for the static risk factors and the dynamic risk factors.
These two objects, say StaticRiskFactorModelRepository and DynamicRiskFactorModelRepository, must have
a _repository dictionary with its keys being the StaticRiskFactorsType object and the DynamicRiskFactorsType object respectively.
For example, one key of the StaticRiskFactorModelRepository._repository dictionary is StaticRiskFactorsType.GENDER.value.
The values of the StaticRiskFactorModelRepository._repository dictionary are None objects since no model is needed for static risk factors.
The values of the DynamicRiskFactorModelRepository._repository are the models needed to predict the one year values of each 
dynamic risk factor.
For example, the value of the DynamicRiskFactorModelRepository._repository[DynamicRiskFactorsType.AGE.value] is the AgeModel object
that dictates how the age dynamic risk factor changes one year to the future.

### Add New Risk Factor

- Add the new risk factor to either the StaticRiskFactorsType object or the DynamicRiskFactorsType object
- Add the new risk factor to either the CategoricalRiskFactorsType object or the ContinuousRiskFactorsType object
- Add the new risk factor to all pop_attributes and variable_types that it applies to (in PopulationFactory)
- If the new risk factor is a static one:
    - Add it to the StaticRiskFactorModelRepository._repository dictionary with a value of None (like the rest of the key:value pairs)
- If the new risk factor is a dynamic one:
    - Add lower and upper bounds for the new risk factor to the RiskModelRepository object
    - Create a model object for it and add it to the DynamicRiskFactorModelRepository._repository dictionary. The new risk factor model will need to have a estimate_next_risk function that returns the value of the risk factor as predicted one year
to the future.
- The process of obtaining the NHANES Gaussian distributions depends on knowing the set of risk factors so updates might be needed also 
in the PopulationFactory functions eg in the get_partitioned_nhanes_people function. Once you add the risk factor check if the
PopulationFactory can return populations based on distributions.




