# 2D Physics Engine
## Features

* [Vectors](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) and vector arithmetics.
* [Rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) that can have variable [mass](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody#mass) and be [static](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody#isstatic).
* [collision](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision) detection and resolution using the [GJK](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#gjk) algorithm as well as [EPA](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#gjkgeneratecollisionnormal) between [convex shapes](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape).
* Space partitioning via a [Quad Tree](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode).

## What it doesn't do
The physic engine in itself doesn't draw any of the [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) to the screen. This detail is left to the [Implementation](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Implementation).

The same concept applies to updating the physics. Each physics frame are to be called by the implementation which must supply the elapsed time between frames.
## How to use
Interacting through the physic engine is mainly done by creating and adding forces to [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) and defining [physicsShapes](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape) for them.

After having defined [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody), you should call the Tick method on [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld) to make the simulation advance by a frame.

You can later add forces to the rigibodies, delete them or redefine some of their properties.

It is recommended to create entities that will own and link rigibodies to visual representations as well as a generic world that will update the [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld)