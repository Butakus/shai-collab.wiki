# Our Implementation

The source code of the implementation based on the Unity framework can be found here: [GitHub](https://github.com/Ipsider/EggplantColony)

## Unity

Unity is a cross-platform game engine, which is available for Windows and OS X and ships with a free personal licence. We chose to use a game engine, because we wanted to focus on an embodied agent witch an actual visual feedback.
Unity provides functionalities for rendering, physics, audio, animation and of course programming. The framework implements the composition over inheritance principle. The base class in Unity, a game object can be extended with a diverse set of components, guaranteeing a lot of flexibility at runtime.

## The Environment

Every agent needs to exist in an appropriate environment. We chose a 3D-space for visual aspects. The center of the simulation is the nest. It serves as the food stock for the ant colony. The food chunks are spread all over the world. Potential paths along this world are blocked by static objects.

## The Ant Agent



### Gathering information

### The behavior rules

### Finding a path