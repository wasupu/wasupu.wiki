# Functional

* Optimal algorithm for space traversal.
* A way for each robot to know its position in places where there's no magnetic field or external references.
* Kind of sensors to ship in.
* How to simulate batteries consumption to calculate robot's energy drain.
* Identification of the full swarm, (collective), part of it (sub-collective) and each robot (individual).
* Means for grid calculation to provide complex operations joining different collective member forces.
* How to define collective, sub-collective and individual targets.
  * How to define robot "satisfaction" due to target completion (individual and collective).
  * How to define a target hierarchy (commanded orders, tactical temporal targets, structural targets like energy conservation).
  * Target transfer
  * Target assignment (request for candidates, availability, best candidate)
  * Result / satisfaction transmission
* Individual / sub-collective available functionalities register and catalog.
* Planning algorithm to develop dynamical evaluation of alternatives.

# Modelling behavioural interaction of Robots

One of the most challenged aspects of modelling a Robot, maybe is its behaviour interacting with an environment. I think,  we could model a robot as a set of subsystems (movement sensors, communication, traction and transportation, power unit, cpu, etc.) collaborating all together. Every subsystem has a response function, in which a set of inputs (stimuli) are transformed to several outputs (actions). Stimuli can be internal or external.

Every subsystem can react to specific stimuli, in a deterministic way, and then do something. So we could model environment like a set of external stimuli. For example.. a wall is a detection stimuli for obstacle sensors, dust or clouds that cover sun light could be certain temporally lost of power in unit power.. and so on..

So a given scenario is a set of external stimuli that appear in a time line.
