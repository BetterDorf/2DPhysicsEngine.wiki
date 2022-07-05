# What's a Vector ?
A vector is made up of two values that constitute a displacement in space (Euclidian space in this context).

Since the physical engine is in 2D, the vectors are also 2D, that is to say they have two coordinates, x and y for the x-axis and the y-axis.

Vectors can be added and substracted by other vectors ; multiplied and divided by scalars ; compared to other vectors using https://github.com/BetterDorf/2DPhysicsEngine/wiki/MathsUtils#approximatelyequal).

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

The square root of the [Magnitude](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D#magnitude).

This is faster to compute than the magnitude and still guarantees that longer vectors return longer sqrtMagnitude.

Use this if the exact distance doesn't matter but perfomance does.

## Magnitude
> [[nodiscard]] double Magnitude() const;

Returns the length of the vector.

This is slower to compute than [SqrtMagnitude](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D#sqrtmagnitude), use it only if you have a use for the exact length of the vector.

## Normalize
> [[nodiscard]] Vector2D Normalize() const;

Returns the unitary vector. Wich points in the same direction as the vector it is called on but with a length of 1.

In the case that vector is (0.0; 0.0), returns (0.0; 0.0)

## GetPerpendicularVector
> [[nodiscard]] Vector2D GetPerpendicularVector(bool clockwise = true) const;

Get a vector that is perpendicular to this one by flipping its components and adding a minus in front of one of them.

Defaults to giving the perpendicular vector to the right.

## AngleRadWith
> [[nodiscard]] double AngleRadWith(Vector2D other) const;

Gives the smallest angle in radians with another vector.

## AngleDegWith
> [[nodiscard]] double AngleDegWith(Vector2D other) const;

Gives the smallest angle in degrees between this and another vector

## AngleClockwiseWith
> [[nodiscard]] double AngleClockwiseWith(Vector2D other) const;

Gives the angle between this and another vector expressing its value between 0 and 360 degrees.

## AngleRadWithOAxis
> [[nodiscard]] double AngleRadWithOAxis() const;

Give the angle in radians of this vector with the X axis.
Can only give back positive values.

## IsPerpendicular
> [[nodiscard]] bool IsPerpendicular(Vector2D other) const;

Returns true if the dot product of the two vectors is [ApproximatelyEqual](https://github.com/BetterDorf/2DPhysicsEngine/wiki/MathsUtils#approximatelyequal) to zero.

## ToString
> [[nodiscard]] std::string ToString() const;

Convert the X and Y values into a single string