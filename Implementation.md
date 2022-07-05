**Note that this is not part of the physics engine but merely an example of how to use it**

# Approach and concept

Physics engine handles all of the physics so we only have to define which [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) we want to create.

The rigibodies themselves don't have any information as to where they should be drawn on the screen so we need to handle that part too. To draw on the screen we'll use [SFML](https://www.sfml-dev.org/).

We'll work by components by creating an [Entity](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Entity) class that owns a rigibody. This is an easy structure to later expand with specific components like player controls etc...

Since we now need a structure for to handle the entities and another to update the [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld) we can fuse them both into a generic [World](https://github.com/BetterDorf/2DPhysicsEngine/wiki/World) class.

After having defined some [Entities](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Entity), we can simply let the [World](https://github.com/BetterDorf/2DPhysicsEngine/wiki/World) handle running the simulation, drawing etc... by calling [Start](https://github.com/BetterDorf/2DPhysicsEngine/wiki/World#start)

Additional note : given that the physics defines precisely distances and has clear vectorial operations, we'll use the physics' [vectors](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) and coordinate system.