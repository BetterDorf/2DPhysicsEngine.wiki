Contains a few constants used by the physics engine and that don't concern pure mathematics (as that would belong in [MathsUtils](https://github.com/BetterDorf/2DPhysicsEngine/wiki/MathsUtils)).

### gravityAcceleration
> constexpr [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) gravityAcceleration(0.0, -9.806);

The direction and intensity of the gravity

### maxBodiesInRegion
> static constexpr int maxBodiesInRegion = 5;

The maximum number of bodies a [RegionNode](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode) can hold before splitting.

### maxQuadDepth
> static constexpr int maxQuadDepth = 5;

The maximum number of time a [RegionNode](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode) can be split.