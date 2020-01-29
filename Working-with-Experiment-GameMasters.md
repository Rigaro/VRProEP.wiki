# GameMaster Information
## What is the GameMaster
The GameMaster is the script that handles the experiment logic and runs on Unity's Engine. It is derived from Unity's MonoBehaviour class and thus follows the MonoBehaviour structure. It adds additional States to facilitate the running of experiments.

An Experiment's GameMaster has the following jobs:
* Handle the flow of the experiment through a state machine. This is detailed in the "Order of Execution" section.
* Handle the interaction between the subject and the experiment objects (GameObjects).
* Handle experiment data logging.
* Facilitates new experiment development by limiting it to method implementation.

## Order of Execution
The order of execution of the experiment states and functions is explained in the following flow diagram:
![GameMaster Order of Execution](https://i.ibb.co/SRjGJmD/Game-Master.png)

# GameMaster Development
A Template for a GameMaster has already been created, called "MyExperimentTemplate" **([Link](https://github.com/Rigaro/VRProEP/blob/v0.6/VRProEP/Assets/2_Scripts/4_GameEngineCore/5_GameMasters/0_Bases/MyExperimentTemplate.cs))**. This example describes all the methods that need to be implemented when creating a new GameMaster. The GameMaster is separated in 3 different regions:
1. Unity Objects: All the MonoBehaviour derived objects that run on Unity's Engine. Generally added (set) in the Unity inspector.
2. Experiment Variables: All variables related to the implementation of the new Experiment.
3. Dynamic Configuration: The class and variables used for dynamic experiment configuration from a file.
4. GameMaster Inherited Methods: The methods that need to be implemented when developing the new Experiment.
