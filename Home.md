# Life Simulation 

### Rationale
In October 1970 John H. Conway, a mathematician at the University of Cambridge published a description of a game he called “Life”.  It had only simple rules but became a sensation with many computer simulations written based on it.  Conway’s Game of Life also led to many other simulation of the behavior of living organisms.  The latest is Virtual Worm which simulates the nematode Caenorhabditis elegans.  The complexity of the simulation for this project lies somewhere between Conway’s Game of Life and Virtual Worn.

### Relevant Terms
* Energy Unit (EU) – A measure of the life energy of a simulated life form.  When a life form eats food it gains energy units, and when it performs any action it uses energy units.  
* Distant Unit (DU) – This is a measure of the distance in the simulated world.  The developer team may call this any unit desired (inch, foot, yard, centimeter, meter, etc.) depending on how large the life forms are defined to be.

### Features
The features listed below shall be included in the software.
1. A data file will be provided giving the initial settings of the simulation. 
1. A source file will be provided which will handle reading the simulation data file.  The file is available in both C++ and Java.  Note comments in the source files about use.
1. The graphical display of the simulation shall meet all the following requirements:
   * The GUI display shall display the simulation “world” from a top down view with appropriate color graphical representation of all simulated life forms and terrain features
   * The primary life forms shall be represented as multicellular life forms.  The exact representation is left up to the project developers but it must meet all requirements as stated in this and relevant documents.
   * There shall be three life forms required in the simulation (1) Plant, (2) Grazer, and (3) Predator.  The development team may choose any desired names for the life forms.  Other life forms may be simulated if desired but they must not modify the behavior of the required life forms.
   * When the simulation runs each second of real time shall represent one second of simulation so the display must be updated at a minimum of once every second.  The simulation shall also be capable of being run at 10X, 50X, and 100X speeds.  The speed shall be changeable while the simulation is running.
   * The Plant is a botanical organism that provides food to the Grazers. The Plant grows by spreading outward in a hemispherical form following rules defined in a file to be provided by the instructor.
   * The Grazer feeds on the Plants.  The behavior, growth, and reproduction of Grazers follows rules defined in a file to be provided by the instructor.
   * The Predators feed on the Grazers. A Predator’s behavior patterns are influenced by its’ genetic makeup as defined in the provided data file. In this simulation there will be three genetic traits studied: Aggression, Strength, and Speed.  Details of these traits are defined in the data file and in the rules file.
   * A number of obstacles (large boulders) will be defined in a simulation data file.  These will be defined giving an X,Y location, a radius, and a height.  Obstacles can be represented as circles in the graphical display.   
   * There shall be a button on the GUI that shall produce a report giving the current status of the simulation.  This shall include the number and state of all plants, grazers, and predators.  Any number of reports shall be produced while a simulation is running. A good default name for the data file is SimReport_hh_mm_ss.txt where “hh” is the current time in hours, “mm” the current time in minutes, and “ss” the current time in seconds.
1. Values in the simulation data file are only approximate.  The team may need to modify these values as needed to produce a stable world population. 
1. A final code report must be provided to the instructor giving the source file and line numbers and/or function name(s) where each rule defined in the life form behavior rules file was implemented.  This report should also include any problems you encountered in getting the simulation to run without eliminating one or more of the organisms.

### Constraints
The application shall be written in C++ or Java as selected by the team.
The system will be considered to be open source and in the public domain, therefore all code must be original and may not include any copyrighted material. 
No canned gaming engine may be used.  All graphics and object control must be done using original code that the team writes.