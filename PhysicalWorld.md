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