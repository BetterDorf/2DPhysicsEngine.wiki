MathsUtils is a namespace in which resides a few constants and methods to help work with the mathematics of a physic engine.

# Constants
### epsilon
> static double epsilon = 0.001;

small value used to compare doubles and when there needs to be a small margin.

### pi
> static double pi = 3.14159265358979323846264;

Approximation for the value of pi used in radians calculations.

# Methods
### ApproximatelyEqual
> bool isApproximatelyEqual(double a, double b);

Check if two double are close enough to be considered equal.

## RadToDeg
> double radToDeg(double rad);

Convert an angle in radians to an angle in degrees.

### DegToRad
> double degToRad(double deg);

Convert an angle in degrees to an angle in radians.

### SignNum_c
> double signnum_c(double x);

Returns the sign of x. (-1.0 if x < 0 and 1.0 otherwise)