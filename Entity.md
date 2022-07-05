**Note that this is not part of the physics engine but merely an example of how to use it**

inherits from [sf::Drawable](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Drawable.php) and [sf::Transformable](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Transformable.php).

Entity represents any object that we want to physically exist within our simulation. It acts as a bridge between [Rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) and the rest of the [Implementation](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Implementation).

# Properties
## id_
> int id_;

Unique identifier to easily delete Entities from a [World](https://github.com/BetterDorf/2DPhysicsEngine/wiki/World).

Can be accessed through GetId();

## rbPrt_
> std::unique_ptr<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)> rbPtr_;

Owning pointer to a [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody).
**It is strongly recommended that if you do implement your own kind of entities, it possesses its rigibody**.

It can be accessed through GetRigibody();

## visualPtr_
> std::unique_ptr<[sf::Drawable](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Drawable.php)> visualPtr_;

Owning pointer to an sfml shape or sprite.

# Methods 
## Constructors
> explicit Entity(std::unique_ptr<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)>);

> Entity(std::unique_ptr<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)>, std::unique_ptr<sf::CircleShape>);

> Entity(std::unique_ptr<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)>, std::unique_ptr<sf::RectangleShape>);

> Entity(std::unique_ptr<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)>, std::unique_ptr<sf::Sprite>);

> Entity(std::unique_ptr<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)>, std::unique_ptr<sf::Drawable>, sf::Vector2f centerOffset);

Creates an Entity with a [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody). If no shape is specified, a corresponding shape will be automatically constructed.

## UpdateGraphicsPosition
void UpdateGraphicsPosition([Vector2D] https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D cameraPos);

Convert [our rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Entity#rbprt_)'s position into an sfml position using [WorldToScreenPos](https://github.com/BetterDorf/2DPhysicsEngine/wiki/SFMLUtils#worldtoscreenpos).

## Draw
> void draw(sf::RenderTarget& target, sf::RenderStates states) const override;

Redefines the basic draw function of sf::Drawable so that we can re-specify where to draw our [visual](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Entity#visualptr_).