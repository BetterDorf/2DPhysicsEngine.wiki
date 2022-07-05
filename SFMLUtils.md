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
> sf::Vector2f WorldToScreenPos([Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) worldPos, [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) cameraPos);

Convert the position in physics coordinate to coordinates in sfml.

## ScreenToWorldPos
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) ScreenToWorldPos(sf::Vector2f screenPos, [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) cameraPos);

Convert the position in smfl coordinates to coordinates that make sense for the physics engine.

## vector2ToSFML
> sf::Vector2f vector2ToSFML([Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D));

Convert a [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) to an sfml vector using only the pixel to meters ratio without considering a camera.

## sfVectorToVector2
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) sfVectorToVector2(sf::Vector2f);

Convert an sfml vector to a [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) using only the pixel to meters ratio without considering a camera.