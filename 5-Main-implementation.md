The source code of the implementation based on the Unity framework can be found here: [GitHub](https://github.com/Ipsider/EggplantColony)
A WebGL build is available here: [Ant Colony Simulation](http://truffletest.de/)
Please note, that the loading time can be longer than usual.

## Unity

Unity is a cross-platform game engine, which is available for Windows and OS X and ships with a free personal licence. We chose to use a game engine, because we wanted to focus on an embodied agent witch an actual visual feedback.
Unity provides functionalities for rendering, physics, audio, animation and of course programming. The framework implements the composition over inheritance principle. The base class in Unity, a game object can be extended with a diverse set of components, guaranteeing a lot of flexibility at runtime.

## The Environment

Every agent needs to exist in an appropriate environment. We chose a 3D-space for visual aspects. The center of the simulation is the nest. It serves as the food stock for the ant colony. The food chunks are spread all over the world. Potential paths along this world are blocked by static objects.

## The Ant Agent

The agents of our simulation are simple reflex agents, which represent a classic approach to AI design. They are designed to explore the world and search for food. If food is found it is brought back to the nest. In order to realize a swarm behavior, information needs to be communicated. This is achieved with pheromones. Every ant is able to segregate pheromones on its way back to the nest, indicating for other ants, where food can be found. The pheromones evaporate over a given amount of time to avoid focussing on local optimums. If another ant smells the pheromones, it follows the trail to the food. If there are no food chunks left, the ant goes back to exploring the world. The AI of the agent consists of three components.

### Gathering information
The sensor of the agent is responsible for the perception of the environment. It translates the state of the world in relation to the agent into so called percepts. These parameters are fundamental for the behavior selection. Based on a given configuration of these percepts the proper behavior state is triggered.

### The behavior rules
The behavior selection is based on simple "_when_ p _then_ a"-rules. We implemented these rules by using a finite state machine. There are three states for the agent to be in: EXPLORE, FOLLOW_PHEROMONES and TRANSPORT_FOOD. Each state is active until the conditions for a state transition is fulfilled. 

### Finding a path
The effector, which interacts with the environment and completes the feedback loop relies mostly on the NavMeshAgent-component of Unity. The ants behavior essentially consists of moving from position a to position b. Unity takes care of the path finding algorithm as well as the collision avoidance with other dynamic objects. 

## Further comments
The rendering of the food chunks and the pheromones are as accurate as possible. The evaporation time and the size of the food chunks are consistent with the actual values of the simulation. However there is no relation to real ant colonies, which may have completely different configurations.