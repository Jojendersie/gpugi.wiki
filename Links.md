# Vertex Connection Merging
[Paper 1 (Georgiev)](http://www.iliyan.com/publications/VertexMerging/VertexMerging_SigAsia2012.pdf)
[Impl (Georgiev)](http://www.iliyan.com/publications/ImplementingVCM/ImplementingVCM_TechRep2012_rev2.pdf)

[Paper 2 (Hachisuka)](http://www.ci.i.u-tokyo.ac.jp/~hachisuka/ups.pdf)


# BVH Research

[Efficiency issues for ray tracing](http://dl.acm.org/citation.cfm?id=1198745) [2005]
* First (?) mentioning of escape pointers (at least cited for it)
* Improvement for GPU with coherent ray packets:
  * [Ray casting using a roped BVH with CUDA](http://dl.acm.org/citation.cfm?id=1980483) [2009]
  * Very detailed about exact gpu data structures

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

Asynchronous BVH Construction for Ray Tracing Dynamic Scenes on Parallel Multi-core Architectures [2007]
* Let a single thread continually rebuild the BVH on CPU for dynamic scenes
* The BVH must be double buffered
* The one used for rendering must be refit every frame
* No details to BVH-building algorithms

[Understanding the Efficiency of Ray Traversal on GPUs](https://code.google.com/p/understanding-the-efficiency-of-ray-traversal-on-gpus/) [2009]
* Simulate theoretical boundaries for different tracing implementations
* Several easier ideas run faster than packet based traversal
  * if-if: distinguish leave and inner nodes interleaved
  * while-while: iterate as long as inner nodes are hit and than while triangles
* It is worth to keep threads running (persistent) by using global queues
* All compared methods relay on stacks
* If possible normalize the amount of ray-node and ray-primitive intersections or if an other thread computes one of both try to do the same for other elements from the own thread.
* Some interesting implantation details
  * They use max. 8 triangles per leaf (no explanation)
  * build with greedy surface-area heuristic
  * large triangles split during construction
  * "The two BVH child nodes were stored in 64 bytes, and always fetched and tested together."
  * [Woop](http://jcgt.org/published/0002/01/05/) triangle intersection ("requires 48 bytes per test")
  * Initial ray assignment in Morton order
  * Nodes in 1D texture enforce use of texture cache
  * Triangles directly from memory

[Restart Trail for Stackless BVH Traversal](https://research.nvidia.com/publication/restart-trail-stackless-bvh-traversal) [2010]
* ppt better than pdf for understanding ;)
* uses "ray shortening": If ray didn't hit sth. create a shorter ray and restart the process
* uses "short-stack": Only n topmost stack entries stored. Shorten ray & restart if stack is exhausted
* introduces "restart trail" (bit mask) to alleviate problems with double processing on ray shortenings

[Dynamic Stackless Binay Tree Traversal](https://software.intel.com/en-us/articles/dynamic-stackless-binary-tree-traversal) [2013]
* good idea from intel, works with bitmasks. Binary tree only.
* Summary: If you have a more or less balanced binary tree and always go left first, then it is sufficient to store levelStart = 2^currentDepth and levelIndex (index in level from left). Then you know your whole path!
* don't see yet what to do with unbalanced trees. But then I didn't read the details yet.

[Stackless Multi-BVH Traversal for CPU, MIC and GPU Ray Tracing](http://cg.iit.bme.hu/~afra/publications/afra2013cgf_mbvhsl.pdf) [2013]
* Excellent related work section! (Or maybe I didn't read the others good enough ;) - sad I found it so late)
* About escape pointer: _"The downside of this approach is that it can traverse the BVH only in a pre-defined order, without taking into account ray directions or node distances, which incurs a major performance penalty."_