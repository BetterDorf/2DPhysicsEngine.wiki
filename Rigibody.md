Rigibodies are the backbone of the physics engine and the part you will interact the most with.

**It is important to note that the physic engine doesn't have ownership of the rigibodies and it is the responsibility of the [Implementation](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Implementation) to create them and manage their memory.**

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
>unsigned long

unique identifier automatically assigned to each rigibody. Internally used to delete rigibodies from [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld) when the rigibody's destructor is called.
## Position
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D)

The position is the vector from the origin to the point the center of the Rigibody.

It can be accessed and modified through GetPos and SetPos, respectively.
## Velocity
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D)

Represents how fast a rigibody is moving. Each frame, the rigibody will move in the direction of the velocity vector by the factor time provided in its Update method. Assuming a precise delta time, It will have moved by the full distance of the velocity vector in 1 second.

It can be accessed and modified through GetVelocity and SetVelocity, respectively.
## Mass
> double

The higher the mass, the more force is necessary to accelerate/deccelerate the rigibody. It's an important factor in [collision](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision) resolution, changing how much a rigibody is affected by the other.

It can be accessed and modified through GetMass and SetMass, respectively.
## UseGravity
> bool

Wether the rigibody should be affected by the constant acceleration defined in [PhysicsConstants](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsConstants).

It can be accessed through UseGravity.
## IsStatic
> bool

If an object is static, it is not affected by the others. As such, other objects will be moved out of it when there is a collision and it will restitute the velocity completely when it collides with a non-static object.

Two static objects simply go through each other.

It can be accessed through IsStatic.
## ColliderPtr
> unique_ptr<[PhysicsShape](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape)> 

An owning pointer, pointing to the shape that is used for collisions.

It can be accessed through GetCollider and the pointer can be re-set to a new collider with SetCollider.
# Methods
## Constructors
All constructors are near exact copies of each other with additional parameters.
They are : 
>explicit Rigibody(std::unique_ptr<PhysicShape>);

>Rigibody(std::unique_ptr<PhysicShape>, Vector2D pos);

>Rigibody(std::unique_ptr<PhysicShape>, Vector2D pos, double mass);

>Rigibody(std::unique_ptr<PhysicShape>, Vector2D pos, Vector2D vel);

>Rigibody(std::unique_ptr<PhysicShape>, Vector2D pos, Vector2D vel, double mass);

>Rigibody(std::unique_ptr<PhysicShape>, Vector2D pos, Vector2D vel, double mass, bool isStatic);

>Rigibody(std::unique_ptr<PhysicShape>, Vector2D pos, Vector2D vel, double mass, bool isStatic, bool useGravity);