Base abstract class for all physics shape.

Describes a set of points or region in space.

# ShapeType
Shapes uses an enum called ShapeType that inform what kind of shape it is. Its main purpose is for polymorphism.

the possible values are :
* None
* Circle
* Convex

# Properties
## BoundingCircleRadius
> double

Describes a circle that encapsulate the shape so that [collisions](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision) will not be calculated if two bounding circle don't intersect

Can be accessed through GetBoundingCircleRad;

# Methods
## GetShapeType
> [[nodiscard]] virtual [ShapeType](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#shapetype) GetShapeType() const = 0;

Returns the type of shape that this is. Useful for polymorphism.

## GetFurthesPoint
> [[nodiscard]] virtual Vector2D GetFurthestPoint(Vector2D dir) const = 0;

Find the point with the greatest dot product with the given vector and return it.

# Children
There are only types of shape in this physic engine :

* [CircleShape](https://github.com/BetterDorf/2DPhysicsEngine/wiki/CircleShape)
* [ConvexShape](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape)