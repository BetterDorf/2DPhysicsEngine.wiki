In the namespace Collision are a collection of methods and struct that are used internally to check and resolve collisions.

If you are using this physic engine you do not need to interact directly with those methods, hence they are hidden behind a namespace.

# Collision Detection
The detection of collision is in reality asking the question of whether or not two [shapes](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape)

The detection of collisions happen through two main techniques.
Firstly, a check if the [bounding circle](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#boundingcircleradius) intersect.
Then, if the [shapes](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape) aren't both of [type](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#shapetype) [circle](https://github.com/BetterDorf/2DPhysicsEngine/wiki/CircleShape), we use the [GJK](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#gjk) algorithm to determine if the two shapes are truly intersecting.

### ColData
> struct ColData

Contains all the necessary information about a given collision

#### [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) a
The first rigibody in the collision

#### [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) b
The second rigibody in the collision

#### bool HasCollided
If the collision happened

#### [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) Normal
The normal of the collision, used to know in which direction to [solve the overlaps](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#solveoverlap)

### CheckCollision
>[ColData](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#coldata) CheckCollision([Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)* rb1, [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)* rb2);

First check if the rigibodies' [bounding circles](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#boundingcircleradius) intersect then call the relevant check, either [CheckCollisionCircle](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#checkcollisioncircle) or [CheckCollisionGJK](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#checkcollisiongjk).

### CheckCollisionCircle
> void CheckCollisionCircle([ColData](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#coldata)&);

Set the collision data's [HasCollided](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#bool-hascollided) field to true if the combined radii of the [circles](https://github.com/BetterDorf/2DPhysicsEngine/wiki/CircleShape) is greater than the distance between their [center](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody#position)

Also add the collision normal which is simply the direction of a center to the next multiplied by a factor of how much they are intersecting.

## GJK

The Gilbert-Johnson-Keerthi algorithm detects if two shapes intersects based on the fact that if their Minkowski difference contains the origin, they must intersect.

Explaining this algorithm is outside the scope of this documentation. However, know that it was implemented following this video : https://www.youtube.com/watch?v=ajv46BSqcK4

The technique only works on [convex shapes](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape) for which a [support function](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#gjksupportfunction) can  allow us to find the [furthest point](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#getfurthestpoint) in a given direction for a shape and the furthest point in the opposite direction for the second shape.

### CheckCollisionGJK
> void CheckCollisionGJK([ColData](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#coldata)&);

Construct an initial simplex (simplest shape in a given number of directions, in 2D a triangle) using  that is part of the Minkowski difference of the two shapes in the collision data.

### GJKSupportFunction
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) GJKSupportFunction(const [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)* rb1, const [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)* rb2, [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) dir);

### GJKHandleSimplex
> bool GJKHandleSimplex(std::vector<[Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D)>& simplex, [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D)& dir);

### GJKGenerateCollisionNormal
> void GJKGenerateCollisionNormal(std::vector<[Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D)>, [ColData](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#coldata)&);

# Collision Resolution

### SolveOverlap

### SolveVelocities