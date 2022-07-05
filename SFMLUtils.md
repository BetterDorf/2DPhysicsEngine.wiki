A few utilities created to make working with SFML easier.

# Constants
## PIXELSTOMETERSRATIO
> constexpr double PIXELSTOMETERSRATIO = 50.0;

Ratio between a physical meter and an sfml unit.

## MAXTIMESTEP
> constexpr double MAXTIMESTEP = 1.0 / 10.0;

The highest timestep value possible for [World](https://github.com/BetterDorf/2DPhysicsEngine/wiki/World).

# Methods
## WorldToScreenPos
> sf::Vector2f WorldToScreenPos(Vector2D worldPos, Vector2D cameraPos);