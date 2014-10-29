### 29.10. Differentials and LODs
* Ray differentials are not feasible for non-perfect reflections
* Use importance to optimize a tree cut
* Importance = transported radiance
  * Roulette:
    * After returning from path recursion and direct light samples compute a "brightness" from this sum as importance.
    * Add this importance to the hit node at the current path location
    * Add the same importance to all nodes on the light pass (backpropagation to increase importance of reflecting scene elements)
    * The hit probability ensures the correct weighting automatically
  * Fixed Pathdepth:
    * Compute the absorption till the current point and multiply it with the "brightness" to get a weighted importance.
* Automatic importance convergence simulation:
  * start at with all tree nodes, each hit increases the node's importance
  * if importance is above an increasing threshold visit children
  * propagate new importance only upwards
    * for each traversal save one random ancestor
    * override it randomly when descending
    * add importance multiplied with 1/p^(currentlevel-ancestorlevel)
* Out-of-core
  * very similar to simulation
  * when loading new children initialize with meaningful importance
  * decide greedily to unload and load nodes

### 27.10.
* hierarchy
  * escape pointer
    * n-ary trees (with the same 2 pointers)
    * stackless
    * sparse trees
    * disadvantage: no heuristic ordered traversal
  * use first bit of child pointer to determine inner node/leaf
  * bounding volumes in nodes
  * triangles stored directly in leaves, constant number

* Pathtracer
  * russian roulette currently faster
  * implementation seems correct