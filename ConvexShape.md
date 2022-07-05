A convex shape is described by a set of points which forms the outer edges of the shape.
The shape must be convex in order for the [GJK](https://github.com/BetterDorf/2DPhysicsEngine/wiki/gjk) algorithm used in this engine to work.

# Properties
## Points
> std::vector<Vector2D>

The set of points that describe the shape.

Edges are inferred from this set by defining points next to each other (in the std::vector) form an edge
ex : points[4] and points[5] form an edge.

Points can be accessed through GetPoints and should only be modified by using [InsertPoint](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#insertpoint).

## BoundingCircleRadius
> double

Describes a circle that encapsulate the shape so that [collisions](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Collision) will not be calculated if two bounding circle don't intersect

In this case, boundingCircleRadius describes the distance to the point amongst [Points](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#points) that is furthest from the center.

Can be accessed through GetBoundingCircleRad;

# Methods
## Constructors
> explicit CircleShape(const double radius) : radius_(radius) { boundingCircleRadius_ = radius_; }

> CircleShape() : CircleShape(0.5) {}

By default, a circle has a radius of 0.5 which gives it a diameter of 1.0.

## GetShapeType
> [[nodiscard]] ShapeType GetShapeType() const override { return ShapeType::Circle; }

Returns the type of shape that this is. Used for polymorphism.

## GetFurthestPoint
> [[nodiscard]] Vector2D GetFurthestPoint(Vector2D dir) const override;

In the case of a circle, the furthest point is always the point directly pointed by the direction vector.
This returns `return dir.Normalize() * radius_;`.