Welcome to the microsim wiki!

The wiki provides a high level overview of how Microsim currently works as well as various HOW TOs (for example, how to add a new outcome).

We suggest that you begin with the [[objects|Objects]] wiki page that will help you understand the objects on which Microsim based upon. 
The objects wiki page discusses the Person, Population and Trial objects which are at the center of the simulation
and have a hierarchical organization.
Every other object of the simulation is related in some way with one of these three objects and their functions.

After that general overview of the simulation, you can learn more details about the [[person|Person]], [[population|Population]] and 
[[trial|Trial]] objects in their wiki pages. These wiki pages will help you understand how these simulation objects are designed.

In order to help you see how you can use these objects in practice, we have created an [introduction to person](https://github.com/deligkaris/microsimNotebooks/blob/main/introductionToPerson.ipynb), [introduction to population](https://github.com/deligkaris/microsimNotebooks/blob/main/introductionToPopulation.ipynb) and 
[introduction to trial](https://github.com/deligkaris/microsimNotebooks/blob/main/introductionToTrial.ipynb) Jupyter notebooks that go over all main aspects of those objects.

If you are interested in learning how to create Person and Population objects, then the [[object factories|Object-Factories]] wiki page may help. The Jupyter notebooks also go over how the factories can be used in a simulation.

The [[risk factors|Risk-Factors]] wiki page can help you learn about risk factor categories and how Person and Population objects use risk factors. The same applies for the [[default treatments|Default-Treatments]] and [[outcomes|Outcomes]]. The [[treatment strategies|Treatment-Strategies]] wiki page can help you learn about creating treatment interventions, which are deviations from the standard of care, and how to use them with Trial objects.

Finally, to see some examples of how Microsim works in practice, you can run the [validation Jupyter notebook](https://github.com/deligkaris/microsimNotebooks/blob/main/nhanesValidation.ipynb).