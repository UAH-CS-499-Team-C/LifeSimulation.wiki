# Life Simulation Life Form Behavior Rules

### Notes
Terms shown in all caps inside of angle brackets (<>) are the XML tag names in the sample simulation data file.

### Plant
* Plants grow from seeds in a hemispherical form, that is, it will be as high as the radius of its circular area on the ground.
* A plant seed will begin growing 10 seconds of simulation time after it is ejected from its’ parent. In this first growth it will start with a radius of 1/100 of a DU.
* A plant grows at a rate defined in a simulation data file (<GROWTH_RATE>) as a fraction of its’ maximum size.The maximum size of a plant is defined in a simulation data file (<MAX_SIZE>).
* The plant continues to grow until it reaches its maximum size after which every hour of simulation time it will produce a seedpod which will pop spreading a random number of seeds. The maximum number of seeds that can be produced is defined in a simulation data file (<MAX_SEED_NUMBER>).  The seeds will be distributed in a circular region around the plant.  The maximum distance a seed can be thrown is defined in a simulation data file (<MAX_SEED_CAST_DISTANCE>).
* A percentage of the seeds distributed will germinate and grow.  The percentage of viable seeds is defined in a simulation data file (<SEED_VIABILITY>).
* The number of plants present when the simulation starts is defined in a simulation data file (<INITIAL_PLANT_COUNT>).A plant will be defined in the data file with an X and Y coordinate (<X_POS> and <Y_POS>) and a diameter <P_DIAMETER>.

### Grazer
* Grazers feed on plants.
* When food is available the Grazer is able to eat enough to gain a number of EU per minute of simulation time.  The number of EUs gained is defined in a simulation data file (<ENERGY_INPUT>).
* After 10 minutes of simulation time the Grazer will have eaten all food with in its’ reach (5 DU) and will have to move.
* A Grazer will expend a number of EU each time it moves 5 DU.  The amount of energy expended is defined in a simulation data file (<ENERGY_OUTPUT>). The energy output is the same whether the Grazer is looking for food or fleeing from a Predator. A Grazer can see any edible plant that is within its’ direct line of sight (not blocked by other obstructions) and within 150 DU of it.
* If a Grazer’s energy level drops below 25 it will be unable to move more than 10 DU because of weakness.If a Grazer’s energy level drops to zero it dies and disappears from the simulation.
* If a Grazer’s energy level rises above a level as defined in the data file (<ENERGY_TO_REPRODUCE> it will reproduce and produce two Grazer organisms each of which will have half of the original Grazer’s energy level. A Grazer will see a Predator if it is within 25 DU and not hidden by an obstruction.  It will attempt to escape by running or hiding behind an obstruction.  A Grazer can run faster than a Predator but only for a time defined in a simulation data file for a given number of simulation minutes (<MAINTAIN_SPEED>), it will then slow to 75% of its’ maximum speed <MAX_SPEED>. The initial number of grazers, their energy levels, and locations will be defined in a simulation data file.A grazer will be defined in the data file with an X and Y coordinate (<X_POS> and <Y_POS>) and an initial energy level <G_ENERGY_LEVEL>.

### Predator
The predator behavior is quite a bit more complex than the other organisms' behavioral patterns. Because of this, it will be given its own page and hyperlinked here (when completed).

### Obstacle
* An obstacle can be thought of as a round dome shaped rock.An obstacle will be defined in the data file with an X and Y coordinate (<X_POS> and <Y_POS>), a diameter  <O_DIAMETER> and a height  <O_HEIGHT>.