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

The Gilbert-Johnson-Keerthi (GJK) algorithm detects if two shapes intersects based on the concept of the Minnkowski addition.

A Minnkowski addition is when we add all the points of one shape to all the points of another shape to obtain a third, larger shape
![](https://static1.squarespace.com/static/54851541e4b0fb60932ad015/t/57374db101dbae313db0899b/1463242167936/)

In the case of the GJK we use the Minnkowski difference which is the similar to the Minnkowski sum with the exception that we subtract the points instead of adding them.
![](https://static1.squarespace.com/static/54851541e4b0fb60932ad015/t/57374dc7d51cd47f8191a975/1463242189214/)

Following that, the observation that allows the GJK to function is that if the two shapes intersect, then the Minnkowski difference **must** contain the origin (0.0; 0.0).

What the GJK algorithm does, is allowing to check if the Minnkowski difference contains the origin without ever having to construct it (as that would take too long for a real-time collision detection algorithm). We do that by repeatedly constructing triangles that would be contained within the Minnkowski difference and checking if they contain the origin.

This particular implementation was made by following this video : https://www.youtube.com/watch?v=ajv46BSqcK4

The technique only works on [convex shapes](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape) for which a [support function](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#gjksupportfunction) can  allow us to find the [furthest point](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#getfurthestpoint) in a given direction for a shape and the furthest point in the opposite direction for the second shape (as this is necessary to construct a triangle within the Minnkowski difference).

### CheckCollisionGJK
> void CheckCollisionGJK([ColData](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#coldata)&);

Construct an initial simplex (simplest shape in a given number of directions. In 2D, a triangle) using [GJKSupportFunction](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#gjksupportfunction) that is part of the Minkowski difference of the two shapes in the collision data.

Then, repeatedly call [GJKHandleSimplex](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#gjkhandlesimplex) which will remove a point from our simplex and add a new point (that corresponds to one of the point of the Minkowski difference) to it. This process is repeated until we either run out of points or find a simplex that contains the origin, in which case the shapes intersect.

If the shape intersects, we then call [GJKGenerateCollisionNormal](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#gjkgeneratecollisionnormal) to create the normals of the collision.

### GJKSupportFunction
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) GJKSupportFunction(const [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)* rb1, const [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)* rb2, [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) dir);

Returns the difference (substraction) between the [furthest point](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#getfurthespoint) in the given direction and the [furthest point](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#getfurthespoint) in the opposite direction on the second shape.

### GJKHandleSimplex
> bool GJKHandleSimplex(std::vector<[Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D)>& simplex, [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D)& dir);

Check if the supplied simplex contains the origin and return true if it does.

Remove the worst point from it if it doesn't.

### GJKGenerateCollisionNormal
> void GJKGenerateCollisionNormal(std::vector<[Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D)>, [ColData](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#coldata)&);

This method is an implementation of the EPA (Expanding Polytope Algorithm) as it is presented here : https://blog.winter.dev/2020/epa-algorithm/

Repeatedly "unfold" the final simplex that contained the origin until we find points that correspond to our initial shapes. We then calculate the normal from them to the origin which is the normal of our collision.

# Collision Resolution

When a collision is detected, we then need to respond to it.

We must first move the rigibodies out of each other and then solve their post-collision velocities.
To do this, we use the two methods below : 

### SolveOverlap
> void SolveOverlap(const [ColData](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#coldata)&);

Move away the two intersecting rigibodies so that they no longer intersect using the collision normal for the direction of "push".

Rigibodies are moved in accordance to their masses i.e. a rigibody twice the mass of the other its colliding will be moved by a third of the total distance (as its mass is 2/3 of the total masses so we move it proportionately less).

A static rigibody will not be moved.

### SolveVelocities
> void SolveVelocities(const [ColData](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision#coldata)&);

Use the elastic collisions formulas to determine the final velocity of the bodies according to their masses.

A static rigibody will not be moved.