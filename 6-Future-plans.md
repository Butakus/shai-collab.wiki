As can be seen in the [second implementation](5-Second-implementation), the Unity implementation is very open and can be extended easily. There are currently three states the ant can be in (Exploring, following a trail, and transporting food).

As we have outlined in [Plan](3-Plan), we were planning on imitating different behaviour. We have implemented so far:
- finding food
- overcoming obstacles
- following pheromones of other ants

So that leaves two more possible extensions from our original plan:
- predators
- building bridges

### Building bridges

[Scientific studies](https://www.princeton.edu/main/news/archive/S44/84/72G99/index.xml?section=topstories) show that ants capable of building bridges are willing to sacrifice themselves for building an ant up to a certain number of ants being used for this. This is due to the fact that if a certain number of ants are needed to become parts of the bridge, it becomes less efficient to actually build the bridge, because less ants are available to actually gather food.

To implement this kind of behaviour, we could introduce gaps in our landscape and mimic this behavior. Ants would be willing to become part of the bridge up to a certain, configurable number. We would have to add another state, that of "being" a part of the bridge, which would mean to stay at their designated spot. Ants would stay in this state until no more ants are actually crossing the bridge carrying food or until the threshold of ants that should be used for building a bridge is reached.

### Predators

We could also introduce a new agent which would prey on the ants. If such a predator is encountered, other ants could be warned and stay at the nest for a while. For this, we could also introduce another state, that of "Warning of predators", which would notify the other ants that they should stay inside the nest.