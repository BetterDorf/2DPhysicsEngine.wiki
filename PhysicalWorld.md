The PhysicalWorld class is pure static and can't be instantiated. It serves as the only way to run the physics simulation.

# Properties
## Rigibodies
> static std::unordered_map<unsigned long, [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)*> rigibodies_;

This is private and has no getters. Instead Rigibodies should only be added or removed through [AddRb](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld#addrb) and [RemoveRb](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld#removerb).

Adding and removing [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) is done automatically by the rigibodies themselves, you only need to call [RemoveRb](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld#removerb) if you wish to remove the rigibody from the physical simulation without destroying it.

**Importantly, the physical world does not own the rigibodies and is not responsible for their deallocation.** This task is left at the discretion of the [Implementation](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Implementation)

# Methods
## Constructor

There is no constructor, this class can't be instantiated as it is purely static.

## AddRb
> static void AddRb([Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)*);

Add the provided Rigibody to the [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld#rigibodies) that the world handles.

[Rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) call this method automatically upon creation.

## RemoveRb
> static void RemoveRb(long);

Use the provided id to remove the corresponding [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) from the world.

[Rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) call this method automatically upon destruction.

## Tick
> static void Tick(double timeElapsed);

Pass a single physic frame using timeElapsed as the time since the last frame (which must be supplied by the [Implementation](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Implementation)).

This is the single most important method in the engine. It splits space by making a quadTree using [RegionNode](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode). Then, each [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) is checked against all the rigibodies in the regions that his bounding circle interacts with. 

Then, [collisions]([Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)) are checked which generate [collision data](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#coldata) which are then used to [respond](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#collision-resolution) to the collisions.

After that, the [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) are [updated](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody#update) and [gravity](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsConstants#gravityacceleration) is applied.