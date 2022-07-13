RegionNode is the class the handles all space partitioning. Each node corresponds to a node in a tree where a node has either four children or no children.
If a node has no children it is called a leaf. Leafs hold [references](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#bodiesinregion_) to all [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) whose [bounding circle](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#boundingcircleradius) intersects with them.

The method used here to split space into regions is working by quadrants (for example: a point is in the top right quadrant if its x and y coordinate are higher than the middle point). This way, all RegionNodes are spatially defined by the [splitting point](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#splitpoint_) of their parent.

The difference with using quadrants as opposed to using delimited finite regions is in the case that a [rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) is particularly far. If there was a maximum size to the region then, necessarily, there would need to be multiple consecutive empty regions to reach the rigibody.

# Properties
## depth_
> int depth_;

How deep this region is in the tree.

## hasSplit_
> bool hasSplit_ = false;

Wether this region has a [splitting point](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#splitpoint_) and [children](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#children_).

Can be accessed through HasSplit().

## splitPoint_
> [Vector2D](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Vector2D) splitPoint_;

The point at each the region was split into subregions. This is also the quadruple point where all the [child regions](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#children_) meet.

Can be accessed through SplitPoint().

## children_
> std::vector<std::unique_ptr<RegionNode>> children_;

The four children of this node. The first children is the one in the top right when compared to the [splitPoint](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#splitpoint_). the second is bottom right ; third is top left ; fourth is bottom left.

## bodiesInRegion_
> std::unique_ptr<std::unordered_set<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)*>> bodiesInRegion_;

references to all of the [rigibodies](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody) whose [bounding circle](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsShape#boundingcircleradius) intersects with this region.

# Methods
## Constructors
> explicit RegionNode(std::unique_ptr<std::unordered_set<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)*>> inRegion, int depth);

Takes all the rigibodies that lay in the region as argument.
Immediately call [TrySplit](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#trysplit) to check if the region should be split into subregions.

## GetBodiesInRegionInRadius
> [[nodiscard]] std::unordered_set<std::unordered_set<[Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)*>*> GetBodiesInRegionsInRadius(const [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)*);

First find all regions inside this one that are intersecting with the rigibody by recursively calling this method on them.
Then, return all the rigibodies in those regions.

## FindSubregionForBody
> [[nodiscard]] int FindSubregionForBody(const [Rigibody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/Rigibody)* body) const;

Return the position of the [child](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#children_) node in which the rigibody is.

## TrySplit
> void TrySplit();

Check if the number of rigibodies in the region exceeds the [maximum number of rigibody in a region](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsConstants#maxbodiesinregion) and if the current [depth](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#depth_) is under the [maximum depth](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsConstants#maxquaddepth). If both are true, call [Split](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#split) and set [hasSplit_](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#hassplit_) to true.

## Split
> void Split();

Find the average of all rigibodies in the region and use that as the [splitting point](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsConstants#maxbodiesinregion). Then split the rigibodies among the four new [children](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#children_) regions with [FindSubregionForBody](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#findsubregionforbody).

As this method [constructs](https://github.com/BetterDorf/2DPhysicsEngine/wiki/RegionNode#constructors) four new RegionNodes, they will also call Split() if the number of bodies that are within them exceeds the [maximum number of rigibody in a region](https://github.com/BetterDorf/2DPhysicsEngine/wiki/PhysicsConstants#maxbodiesinregion).