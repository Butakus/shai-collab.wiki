# BRIDGE ANTS

## Main ideas

Our approach for an implementation of useful robot collaboration from local rules is to model a basic swarm­ colony hybrid of independent individuals. We are inspired from the principles of swarm behavior and observations of ant colonies with their seemingly complex behavior. We are assigning ourselves the task to model entities, which are able to perform basic movement based on a swarm intelligence. For this first stage, our entities need to be equipped with some kind of topological distance measurement to communicate with the nearby entities of the swarm and a field of awareness based on euclidean distance measure to avoid collision with obstacles as well as fellow entities.

The topological distance, an algorithm to identify the k nearest entities is essential to transfer information about the desired alignment vector of each entity and the desired steering direction to ensure cohesion of the swarm (for example: move towards the center of mass of the swarm).

With this basic swarm behavior the entities have to be able to react on external stimuli, such as food and predators. If a predator is recognized by an individual, a separate behavior can be initialised which causes the swarm to dissolve. Our goal is to implement these behaviors based on a subsumption architecture, so that we’re able to optionally extend these simple behaviors with more ambitious goal­-oriented abstract behaviors like building bridges to reach blocked areas or finding food and bringing it back to a nest. One approach is to model pheromones, used to track food more efficiently.

For the first assignment: just the ant entity and basic swarm behavior.

## Related work

### Ant colony algorithms / swarm intelligence

For reaching our goal in simulating the ant colony behavior, we have to search for a solution to model not only one behavior of an ant, but the whole group of an ant colony. Therefore we find solutions in the category of swarm intelligence and the field of ant colony algorithms. These systems, and in our case the ant colony, consists a population of autonomous agents/robots, which are interacting with the peers and the environment. The individual behavior might pretty simple, but the behavior and therefore the intelligence of the group as a whole is much greater overall.

While we are developing our idea, we keep these approaches in mind, which might be useful for achieving our goal.

## Plan

### The basic swarm behavior

The goal is to implement a basic swarm behavior for our entities. We identified three major components for our agents:

1. sensory

2. rules

3. locomotion

The sensory needs to have at least two components. One component for the information gathering, to reproduce the parameters of the nearby part of the swarm and one to avoid obstacles and other agents. These information is used in the second component, the behavior rules. Depending on the current parameter settings of the swarm, the individual has to adapt its parameters.

**Sensory:** The topological distance measurement unit has to iterate through the swarm and identify the k nearest entities. The behavior parameters of these entities are then the basis for the adjustment. The euclidean measurement is necessary to avoid steering into obstacles.

**Behavior Rules:** We need to implement three basic rules to realize a swarm.
_First_, there has to be a adjustment of the alignment of the individual. The agent has to move towards a Vector which is sufficiently similar to the averaged alignment vector of the k nearest neighbors.
_Second_, the agents have to stay close. The position of the individual has to be dependent on the positions of the k nearest neighbors. For example the agent has to move towards the center of mass of those entities.
_Third_: the agent has to avoid collisions. This is the one simple behavior rule which does not rely on the topological sensory, because we need to know the real euclidean distance to the obstacles.

**Locomotion**: The actual motor movement is done with the information set in the behavior rules. Each agent has to be able to adjust its alignment and its position by itself.

### More ambitious behavior

To display more sophisticated behaviour, we want to add external stimuli to our environment and let the ants react to these stimuli. Ideas for more sophisticated behavior could be [building a bridge](https://www.youtube.com/watch?v=C_ZnA9d6MLk) or [finding the shortest path to food](https://en.wikipedia.org/wiki/Ant_colony_optimization_algorithms#Summary).

**The external stimuli and the environment**

In order to provoke a change in the behavior of the swarm:

* food
* predators
* pheromones of other ants
* options to build bridge
* ability to recognize reachable areas and non­-reachable areas.
* simple obstacles

To react to these stimuli it would be possible to make a single ant respond to the stimuli with a given probability. If more and more ants respond to a stimulus and there's a successful response (like finding a good path to food or escaping predators), this will lead to more sophisticated swarm behavior.

For example, ants will wander around randomly to find food. Once they find food, they lay down pheromone trails when returning to the colony. Other ants will react to these pheromones usually by following their path. However, the longer the path to the food gets, the quicker the pheromones start to evaporate, thus rendering the path useless for other ants. This leads to the shortest path becoming the most used path, because the pheromones have not evaporated once another ant reaches the path.

## First implementation

We created our first running prototype, which simulating random movement from ants. This basic implementation shows a 2D environment, which was programmed in C++ with the SFML graphics library. With this basic approach, we can start quickly realising our ideas, testing algorithms but expand it in the future.

The installation of the library via Debian is
`sudo apt-get install libsfml-dev`

For compiling main.cpp
`g++ -c main.cpp`
`g++ main.o -o sfml-app -lsfml-graphics -lsfml-window -lsfml-system`

Starting the program with
`./sfml-app`

### Windows

There's also a Windows version of the sfml library, downloadable on their [web page](http://www.sfml-dev.org/download/sfml/2.3.2/). Using Visual Studio and the correct library version, the code can also be compiled and run on Windows.