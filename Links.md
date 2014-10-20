# Vertex Connection Merging
[Paper 1 (Georgiev)](http://www.iliyan.com/publications/VertexMerging/VertexMerging_SigAsia2012.pdf)
[Impl (Georgiev)](http://www.iliyan.com/publications/ImplementingVCM/ImplementingVCM_TechRep2012_rev2.pdf)

[Paper 2 (Hachisuka)](http://www.ci.i.u-tokyo.ac.jp/~hachisuka/ups.pdf)


# BVH Research

A Comparison of Acceleration Structures for GPU Assisted Ray Tracing [2005]
* Compares uniform grids, kd-trees, different build AABB BVHs
* Section 9 lists interesting references for BVH approaches
* Uses the traversalorder tree structure (child and skip pointer)
  * Even faster on CPU compared to the same tree and an recursive impl.
  * Outperformes the grids and kd-trees

Realtime Ray Tracing on GPU with BVH-based Packet Traversal [2007]
* Building a binary AABox BVH with binning
* Traversal with a shared stack
  * The concurrent threads vote which of two children should be traversed first
  * The other one is pushed if at least one stack wants to visit it
* Requires similar rays within a work group

Understanding the Efficiency of Ray Traversal on GPUs [2009]
* Simulate theoretical boundaries for different tracing implementations
* Several easier ideas run faster than packet based traversal
  * if-if: distinguish leave and inner nodes interleaved
  * while-while: iterate as long as inner nodes are hit and than while triangles
* It is worth to keep threads running (persistent) by using global queues
* All compared methods relay on stacks
* If possible normalize the amount of ray-node and ray-primitive intersections or if an other thread computes one of both try to do the same for other elements from the own thread.

Asynchronous BVH Construction for Ray Tracing Dynamic Scenes on Parallel Multi-core Architectures [2007]
* Let a single thread continually rebuild the BVH on CPU for dynamic scenes
* The BVH must be double buffered
* The one used for rendering must be refit every frame
* No details to BVH-building algorithms