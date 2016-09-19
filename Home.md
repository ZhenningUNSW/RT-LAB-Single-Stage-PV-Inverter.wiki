Welcome to the RT-LAB-Single-Stage-PV-Inverter wiki!

* For the missing sfun in the controller, please refer to the post:
http://www.opal-rt.com/KMP/index.php?/article/AA-00942/0/icpc-error-10236-sfun_discreteVariableDelay-during-the-compilation.html

* The model should be running using XHP mode, otherwise there is a chance that you might encounter overruns.

* Before running the simulation, uncheck the box for limiting data storage of scope up to 5k points. Ran the simulation for 1min, there are visible data missing in the scope(and the data is interpolate by the OPAL-RT). So the waveform is not always the same as expected. Looking for ways to resolve this issue. 

*  When building the simulation model, the powergui module have to be placed in the top level. Possibility to overrun the powergui within submodel needs to be verified. 

* One interesting thing worth noting on how to use op4500 DB connectors. http://www.opal-rt.com/KMP/index.php?/article/AA-00897/10/Problem-Solution/OP4500%3A-Channels-16-to-31-are-not-working.html