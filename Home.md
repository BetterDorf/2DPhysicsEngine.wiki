# 2D Physics Engine
## What it does
Simulate a 2D world of physical shapes with collisions and handles their positions, velocities etc...
## What it doesn't do
The physic engine in itself doesn't draw any of the [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) to the screen. This detail is left to the [Implementation](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Implementation).

The same concept applies to updating the physics. Each physics frame are to be called by the implementation which must supply the elapsed time between frames.
## How to use
Interacting through the physic engine is mainly done by creating and adding forces to [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) and defining [physicsShapes](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape) for them.

After having defined [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody), you should call the Tick method on [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld) to make the simulation advance by a frame.

You can later add forces to the rigibodies, delete them or redefine some of their properties.

It is recommended to create entities that will own and link rigibodies to visual representations as well as a generic world that will update the [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld)