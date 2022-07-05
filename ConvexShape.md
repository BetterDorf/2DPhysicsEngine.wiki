A convex shape is described by a set of points which forms the outer edges of the shape.
The shape must be convex in order for the [GJK](https://github.com/BetterDorf/2DPhysicsEngine/wiki/gjk) algorithm used in this engine to work.

To ensure that, Convex shapes automatically call [ConvertToConvex](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#converttoconvex) and and [RepositionCenter](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#repositioncenter) when they are created and when they are modified.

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
> explicit ConvexShape(std::vector<Vector2D>);

You must supply a set of points of at least 3 points to describe a full shape.

If some points make the shape concave they will be ignored out using [ConvertToConvex](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#converttoconvex).

The shape will then be recentered using [RepositionCenter](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#repositioncenter).

## GetShapeType
> [[nodiscard]] ShapeType GetShapeType() const override { return ShapeType::Convex; }

Returns the type of shape that this is. Used for polymorphism.

## GetFurthestPoint
> [[nodiscard]] Vector2D GetFurthestPoint(Vector2D dir) const override;

In the case of a circle, the furthest point is always the point directly pointed by the direction vector.
This returns `return dir.Normalize() * radius_;`.