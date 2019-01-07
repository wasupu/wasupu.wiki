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

# Subsystems

Planetary exploration using microrobots is a complex task that must take into account several challenges:

1.- Robots must be able to gather information using several sensors (temperature, humidity, composition of soil, detect some specific elements , position, etc, etc).

2.- Robots must be able to move in order to explore the planet, maybe over surface or under it (seas, rivers, etc).

3.- They must be able to support a wide range of temperatures and changing ambiental conditions.

4.- They must be autonomous in theirs movements and detect obstacles avoiding or overcoming them.

5.- They must be able to transmit those all information to someone.

6.- They must have a power unit to produce energy.

And must have at least following subsystems:

Structural Hardware: This structure must be rigid enough to provide an attachment for the rest of hardware elements (battery, Solar panels, Cameras, wheels, wings, sensors, CPU, Communication devices, etc). Depending of the size we need a specific desing in order to minimize the energy neccesary to move the robot. We have several posibilities: spread like seeds (for example due to winds or flow) or move like an insect in a collaborating manner.
Talking about spread like a seeds we draft the following design:

Communications: Hardware and Software neccesary for data and commands transmission.
Power supply: Hardware and Sofware to provide power to rest of devices.
Propulsion: Engine, Wheels, wings or any kind of propulsion elements.
CPU: Hardware and software of main computer.
Sensors: Hardware and software of all sensors designed to gather data.

# Introduction to Autonomous Mobile Robots (Notes)

## Locomotion

* Stability
 * Number and geometry of contact points
 * Center of gravity
 * Static/dynamic stability
 * Inclination of terrain
 * Characteristics of contact
 * Contact point/path size and shape
 * angle of contact 
 * friction
 * Type of environment
 * structure
 * medium (e.g, water, air, soft or hard ground)

### Legged mobile robots

* Adaptability and manoeuvrability in rough terrain
* Is capable of crossing a hole or chasm 
* Potential to manipulate objects
* The main disadvantages include power and mechanical complexity
 
### Wheeled mobile robots

#### Different wheel arrange in a robot

* [Omni wheel](https://en.wikipedia.org/wiki/Omni_wheel)
* [Onmi wheel crab](https://www.youtube.com/watch?v=cTFnv3jHx3M) 

# Space ship trajectories

* https://trajbrowser.arc.nasa.gov/index.php

# Mars rovers

* [Curiosity](https://marsmobile.jpl.nasa.gov/msl/multimedia/interactives/learncuriosity/index-2.html)