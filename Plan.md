# The basic swarm behavior

The goal is to implement a basic swarm behavior for our entities. We identified three major components for our agents. 

1. sensory
2. rules
3. locomotion

The sensory needs to have at least two components. One component for the information gathering, to reproduce the parameters of the nearby part of the swarm and one to avoid obstacles and other agents. These information is used in the second component, the behavior rules. Depending on the current parameter settings of the swarm, the individual has to adapt its parameters.

Sensory: The topological distance measurement unit has to iterate through the swarm and identify the k nearest entities. The behavior parameters of these entities are then the basis for the adjustment. The euclidean measurement is necessary to avoid steering into obstacles.

Behavior Rules: We need to implement three basic rules to realize a swarm. First, there has to be a adjustment of the alignment of the individual. The agent has to move towards a Vector which is sufficiently similar to the averaged alignment vector of the k nearest neighbors. Second, the agents have to stay close. The position of the individual has to be dependent on the positions of the k nearest neighbors. For example the agent has to move towards the center of mass of those entities.
Third: the agent has to avoid collisions. This is the one simple behavior rule which does not rely on the topological sensory, because we need to know the real euclidean distance to the obstacles.

Locomotion: The actual motor movement is done with the information set in the behavior rules. Each agent has to be able to adjust its alignment and its position by itself.


# More ambitious behavior

TODO: bridge building, pheromone trail tracking, and so on...


# The external stimuli and the environment

In order to provoke a change in the behavior of the swarm:
* food
* predators
* pheromones of other ants
* options to build bridge
* ability to recognize reachable areas and non-reachable areas.
* simple obstacles
