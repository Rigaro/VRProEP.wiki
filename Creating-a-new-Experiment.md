When creating a new Experiment, two components need to be developed:
1. An Experiment Prefab with all the GameObjects and Scripts required to run the experiment.
2. The Experiment GameMaster to handle running the experiment.

Experiments run on Worlds which have already been developed. The Worlds are just virtual environments that can be selected when running an experiment. This reduces the time required for experiment development as only the assets required for the experiment need to be added or developed. This also allows the dynamic creation of new experiments without requiring to build the entire platform from scratch.

# The Experiment Prefab
The experiment Prefab contains all the objects and scripts needed to run an experiment. It follows the following structure:
* GameObject (Name: ExperimentName) (Script: ExperimentGameMaster)
  *  GameObject (Name: SubjectPositionMarker)
  *  Your GameObjects

Experiment Prefabs are located in the Resources folder under Experiments (Resources/Experiments).

MyExperimentTemplate contains an example of an Experiment Prefab with the MyExperimentTemplate GameMaster **(ADD LINK)**. The Template is not located in the Resources folder to avoid it being enabled in the menu.