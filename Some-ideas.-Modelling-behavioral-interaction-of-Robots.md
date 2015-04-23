One of the most challenged aspects of modelling a Robot, maybe is its behavior interacting with an environment. I think,  we could model a robot as a set of subsystems (movement sensors, communication, traction and transportation, power unit, cpu, etc.) collaborating all together. Every subsystem has a response function, in which a set of inputs (stimuli) are transformed to several outputs (actions). Stimuli can be internal or external.

Every subsystem can react to specific stimuli, in a deterministic way, and then do something. So we could model environment like a set of external stimuli. For example.. a wall is a detection stimuli for obstacle sensors, dust or clouds that cover sun light could be certain temporally lost of power in unit power.. and so on..

So a given scenario is a set of external stimuli that appear in a time line.
