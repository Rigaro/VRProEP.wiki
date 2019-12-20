# Game Master Information
## What is the Game Master
An Experiment's GameMaster has the following jobs:
* Handle the flow of the experiment through a state machine. This is detailed in the "Order of Execution" section.
* Handle the interaction between the subject and the experiment objects (GameObjects).
* Handle experiment data logging.
* Facilitates new experiment development by limiting it to method implementation.

## Order of Execution
The order of execution of the experiment is explained in the following flow diagram:
![GameMaster Order of Execution](https://i.ibb.co/SRjGJmD/Game-Master.png)