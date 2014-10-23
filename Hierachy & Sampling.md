# Precomputation

* Get triangles, compute BVH
* Compute BRDFs for triangles and above
* [Optional]: Tessellation

# CPU Side Runtime

* Load initial hierarchy
* On query (via a buffer by the GPU):
  * If in hierarchy -> load more
  * If triangle hit -> position known -> do nothing

# GPU Side Runtime

* Magic BRDF on hierarchy levels only
* Something simple (phong, ...) on triangle level and below (Materialindices)
* Mip mapping gives "unbiased" input for BRDF on (sub-)triangles

* Lightsample storing
  * path vertices are stored in light cache (see GPU impl survey)
  * path vertices have a size (relevant for the random connected samples)
    * Different sized samples
  * Divide into light and view-pass samples
    * random connections only to light vertices    
    * gathering/radiance estimate for both types
  * compression pass (weight all, merge only "lightweight")
    * goal: keep important samples while saving fewer samples
    * delete randomly to avoid biasing due to start conditions

## Passes
* Light sample creation
  * kernel for each light type, generates samples for light light cache
* Hitpoint sample creation
* compression (?)

## Insights from "understanding-the-efficiency-of-ray-traversal-on-gpus"
[Website with Code & Papers](https://code.google.com/p/understanding-the-efficiency-of-ray-traversal-on-gpus/)

* BVH
  * They use max. 8 triangles per leaf (no explanation)
  * build with greedy surface-area heuristic
  * large triangles split during construction
  * "The two BVH child nodes were stored in 64 bytes, and always fetched and tested together."
* [Woop](http://jcgt.org/published/0002/01/05/) triangle intersection ("requires 48 bytes per test")
* Initial ray assignment in Morton order
* Memory types
  * Nodes in 1D texture enforce use of texture cache
  * Triangles directly from memory
* They actually improved the packet traversal (stack sharing) with ballot voting, just as Johannes predicted
* Looks like they never heard of your, or any other stack-less traversal tree technique o.ô


## Stackless Tree Traversal

* Sources on Johannes traversal idea (escape pointer):
  * Extremely hard to find: [first mentioning](http://dl.acm.org/citation.cfm?id=1198745)
    * Improvement for GPU with coherent ray packets: [Ray casting using a roped BVH with CUDA](http://dl.acm.org/citation.cfm?id=1980483) 2009
      * Very detailed about gpu data structures
  * Page 59: (a master thesis) http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.122.1211
    * No need for child pointer :)
    * NO PRIOR WORK?!!! IMPOSSIBLE O_O
  * [Improvement](https://hal.archives-ouvertes.fr/file/index/docid/497793/filename/wepa_toczek.pdf) upon previous one with multiple lists to alleviate worst cases, didn't understand so far ... 

* 2013 [Stackless Multi-BVH Traversal for CPU, MIC and GPU Ray Tracing](http://cg.iit.bme.hu/~afra/publications/afra2013cgf_mbvhsl.pdf)
  * Excellent related work section! (Or maybe I didn't read the others good enough ;) - sad I found it so late)
  * About escape pointer: "The downside of this approach is that it can traverse the BVH only in a pre-defined order, without taking into account ray directions or node distances, which incurs a major performance penalty."
  *
* [Dynamic Stackless Binay Tree Traversal](https://software.intel.com/en-us/articles/dynamic-stackless-binary-tree-traversal): Cool idea from intel, works with bitmasks. Binary tree only.
  * Personal summary: If you have a more or less balanced binary tree and always go left first, then it is sufficient to store levelStart = 2^currentDepth and levelIndex (index in level from left). Then you know your whole path!
  * I don't see yet what to do with unbalanced trees. But then I didn't read the details yet.
* [Stackless KD-Tree Traversal for High Performance GPU Ray Tracing](http://www.johannes-guenther.net/StacklessGPURT/StacklessGPURT.pdf) Works only on KD-Trees, has many ptrs per node.
* [Restart Trail for Stackless BVH Traversal](hhttps://research.nvidia.com/publication/restart-trail-stackless-bvh-traversal)
  * ppt better than pdf for understanding ;)
  * uses "ray shortening": If ray didn't hit sth. create a shorter ray and restart the process
  * uses "short-stack": Only n topmost stack entries stored. Shorten ray & restart if stack is exhausted
  * introduces "restart trail" (bit mask) to alleviate problems with double processing on ray shortenings
  * don't get the whole picture so far