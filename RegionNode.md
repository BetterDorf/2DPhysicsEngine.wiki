RegionNode is the class the handles all space partitioning. Each node corresponds to a node in a tree where a node has either four children or no children.
If a node has no children it is called a leaf. Leafs hold references to all [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) whose [bounding circle](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#boundingcircleradius) intersects with them.

All RegionNodes are spatially defined by the splitting point of their parent.

# Properties
## hasSplit_
> bool hasSplit_ = false;

Wether this region has a splitting point and children

## splitPoint_
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) splitPoint_;

# Methods