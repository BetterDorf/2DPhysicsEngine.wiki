RegionNode is the class the handles all space partitioning. Each node corresponds to a node in a tree where a node has either four children or no children.
If a node has no children it is called a leaf. Leafs hold references to all [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) whose [bounding circle](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#boundingcircleradius) intersects with them.

All RegionNodes are spatially defined by the [splitting point](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#splitpoint_) of their parent.

# Properties
## hasSplit_
> bool hasSplit_ = false;

Wether this region has a [splitting point](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#splitpoint_) and [children](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#children_).

## splitPoint_
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) splitPoint_;

The point at each the region was split into subregions. This is also the quadruple point where all the [child regions](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#children_) meet.

## children_
> std::vector<std::unique_ptr<RegionNode>> children_;

The four children of this node. The first children is the one in the top right when compared to the [splitPoint](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#splitpoint_). the second is bottom right ; third is top left ; fourth is bottom left.

## bodiesInRegion_
> std::unique_ptr<std::unordered_set<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)*>> bodiesInRegion_;

# Methods