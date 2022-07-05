# What's a Vector ?
A vector is made up of two values that constitute a displacement in space (Euclidian space in this context).

Since the physical engine is in 2D, the vectors are also 2D, that is to say they have two coordinates, x and y for the x-axis and the y-axis.

## Points and Vectors
In this engine, there are no points. All points are vectors that are considered to be applied at the origin (0.0; 0.0).

# Properties
## X, Y
> double

Represent the displacement in the x and y axes.

Both are public, so there is no getter nor setter.

# Methods
## Constructor
Vector only defines two trivial constructors, the default one which sets X and Y to 0.0 and :
>constexpr explicit Vector2D(const double x, const double y) : X(x), Y(y) {}

which sets X and Y to the given values.

## DotProduct
> static double DotProduct(Vector2D, Vector2D);

Returns the dot product of two vectors.

## CrossProduct
> static double CrossProduct(Vector2D a, Vector2D b);

This method assumes a third dimension, the z axis.

Vector a and b are both coplanar, in the plane that all Vector2D lay in.

The return value is the z component of the cross product of a and b. As this vector has necessarily 0.0 in both it's X and Y components, it is fully represented by this single value.

The equivalent methods :

> static Vector2D CrossProduct(double a, Vector2D b);

> static Vector2D CrossProduct(Vector2D a, double b);

return a vector in the XY plan by computing the cross product of another vector in the XY plan and a vector perpendicular to that plan. That second vector is defined solely by it's z component.

## TripleProduct
> static Vector2D TripleProduct(Vector2D a, Vector2D b, Vector2D c);

Does the cross product of c with the cross product of a and b.

## Distance
> static double Distance(Vector2D a, Vector2D b);

Gives the distance that seperates the points pointed by the two vectors.

## Set
> void Set(double x, double y);

Shorthand for setting both X and Y.

## SqrtMagnitude
> [[nodiscard]] double SqrtMagnitude() const;

The square root of the [Magnitude](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D/#magnitude)

## Magnitude
a