**Note that this is not part of the physics engine but merely an example of how to use it**

Contrarily to [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld), World must be instantiated as it is not a static class.

World holds all of the [Entities](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Entity) and tells the [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld) when to update a frame and what time has elapsed.

# Properties
## entities_
> std::map<long, std::unique_ptr<[Entity](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Entity)>> entities_;

Owning pointers to all of the entities in this world.

##window_
> std::unique_ptr<sf::RenderWindow> window_;

Owning pointer to the sfml window this world renders to.

## cameraPos_
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) cameraPos_;

The position of the camera in [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld) coordinates.

## physicsTimstep_
> double physicsTimestep_;

The minimum time in between simulation frames of the [PhysicalWorld](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld). I.E. how often to call [Tick](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicalWorld#tick).

# Methods
## Constructors
> explicit World(std::unique_ptr<sf::RenderWindow> window, double physicsTimestep) : window_(std::move(window)), physicsTimestep_(physicsTimestep){}

Create the world with using the specified window and timestep.

## AddEntity
> void AddEntity(std::unique_ptr<[Entity](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Entity)>);

Add the given Entity to [entities_](https://github.com/BetterDorf/2DPhysicsEngine/wiki/World#entities_).

## RemoveEntity
> void RemoveEntity(long);

Destroy the [Entity](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Entity) with the corresponding id.
As Entities are stored by owning pointers, this will delete the entity.

## Update
> void Update(double);

Take the elapsed time between this call of update and the last one as parameter.
Update the graphics by clearing the screen and re-drawing all entities.