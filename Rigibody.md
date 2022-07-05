Rigibodies are the backbone of the physics engine and the part you will interact the most with.

# What's a Rigibody
A rigibody is short for rigid body. It's a solid object which can physically collide with other rigibodies.
Rigibodies are defined by their
* **position**
* **velocity**
* **mass**
* **collider**

the collider is the representation of the physical space the rigibody occupies. There are 7 different constructors for a Rigibody but they all need at least a unique pointer towards a [PhysicsShape](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape) that will act as their collider.

# Properties
## ID
unique identifier automatically assigned to each rigibody. Internally used to delete rigibodies from [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld) when the rigibody's destructor is called.
## Position
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D)
# Methods