A convex shape is described by a set of points which forms the outer edges of the shape.
The shape must be convex in order for the [GJK](https://github.com/BetterDorf/2DPhysicsEngine/wiki/gjk) algorithm used in this engine to work.

To ensure that, Convex shapes automatically call [ConvertToConvex](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#converttoconvex) and and [RepositionCenter](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#repositioncenter) when they are created and when they are modified.

# Properties
## Points
> std::vector<Vector2D>

The set of points that describe the shape.

All points are described by [vectors](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#converttoconvex) and and [RepositionCenter](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#vector2d) with (0.0; 0.0) being the center of the shape. (which means points are expressed in local coordinate in relation to the shape). Use [LocalToWorldPos](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody#localtoworldpos) on a relevant [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) to have them expressed in world coordinates.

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
> [[nodiscard]] [ShapeType](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#shapetype) GetShapeType() const override { return ShapeType::Convex; }

Returns the type of shape that this is. Used for polymorphism.

## GetFurthestPoint
> [[nodiscard]] Vector2D GetFurthestPoint(Vector2D dir) const override;

Find the point with the highest dotProduct with the direction vector and return it.

## GetPointID
> [[nodiscard]] int GetPointId(Vector2D point) const;

Find a point equal to the supplied one in [Points](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#points) and return its position.

## InsertPoint
> void InsertPoint(Vector2D point, int id);

Add a point at a given position in [Points](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#points) and then call [ConvertToConvex](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#converttoconvex) and and [RepositionCenter](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#repositioncenter).

## ConvertToConvex
> void ConvertToConvex();

Remake the set of [Points](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#points) to ensure that the final shape is convex.

It does so by first selecting the left-most point and then rotating a line around it until it finds another point at which point it will continue from this new point with the current rotation. This guarantees that the found points form a single convex shape that encapsulate all other points.

## RepositionCenter
> void RepositionCenter();

calculate the current center of the shape by averaging all the [Points](https://github.com/BetterDorf/2DPhysicsEngine/wiki/ConvexShape#points) and then shifts them all by that amount so that their center lies in (0.0; 0.0)