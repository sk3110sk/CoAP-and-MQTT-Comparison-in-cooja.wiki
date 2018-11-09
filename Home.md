Welcome to the CoAP-and-MQTT-Comparison-in-cooja wiki!
## **Welcome to the CoAP-and-MQTT-Comparison-in-cooja wiki!**
## Week1:(Sep-09 to Sep-15)
1. Created a GitHub profile and repository.
2. Added collaborators.
3. Discussed with the course Instructor and confirmed the assignment.
## Week2:(Sep-16 to Sep-21)
1. Installed Contiki and Cooja.                                                  
2. Performed some basic examples to understand the Simulator on the sky,z1 motes.                                                           
     a.Hello world example.                                                                              
     b.Client-server example with a border router.
## Week3:(Sep-30 to Oct-06)
1. Reading the relevant document/paper on COAP.
## Week4:(Oct-07 to Oct-12)
1. Reading, discussing and understanding the  CoCOA and CoAP congestion control mechanisms.
2.Met course Instructor and updated about the Status of the project.
## Week5:(Oct-14 to Oct-19)
1. Differentiating the CoAP, CoCOA, and CoCOA+ congestion control mechanisms.
## Week6:(Oct-21 to Oct-26)
  ## Task:                           
       To generate different 6 digits random seed to built-in RNG function for each reload of the simulation automatically.                                    
 ##  Solution:
       Tried using built in time.h functions for hello world program then took the same logic to the er-rest example,
       worked at a command line, but on COOJA simulator with  Z1 motes did not compile due to lack of support for time.h.
## Week7:(Oct-28 to Nov -02)
1. Discussed with course Instructor on assignment and Got our doubts clarified about the parameters for experiments and number of simulations to be conducted etc.                                                                         
2. 
   ## Task:                           
       To generate the different random seed to random_init() function of COOJA for each reload using COOJA's built-in functions.                                   
  ## Solution:
       1. Tried using built in time.h functions for to er-rest example worked at the command line, but on COOJA simulator with  Z1 motes did not compile due to lack of support for time.h.
       2. Each node should have a different random seed since the seed is set (using node ID) during initialization     (platform/sky/Contiki-sky-main.c). In either case, you could always call the "random_init(unsigned short seed)" function to manually set a seed. Didn't work.
       3. When you create a new simulation in COOJA you can specify the random seed, by default '123456'. You can either change it manually or make COOJA automatically generate a new random seed each time you load the simulation (via the checkbox) Note however that if you emulate Sky motes, Contiki's random seed is fixed (see Contiki-sky-main.c:261). Although this is perhaps not ideal, COOJA should reflect the behavior of real nodes. If you want COOJA's random seed to propagate into Contiki, you can use the following trick: * Create a variable named 'rseed' in Contiki, either in Contiki-sky-main.c, or in your own application * Re-initialize the random library using this variable: random_init(rseed); This variable (if existing) is set to a node and  seed-specific value when Contiki boots (see MspMoteID.java:179).
I have found something:random_init(ds2411_id[0] + node_id);
does not work for Z1 motes.
So we are initializing random seed before starting of every simulation.

## Week-8:(Nov-04 to Nov -09)
    ## 1.Performing simulations on COOJA for dumbbell,line,grid,flower topologies.
    ## 2.The topologies for simulations are prepared.
    ## 3.Simulations are not running as expected and some errors  encountered.
## Week-9:(Nov-11 to Nov -16)
