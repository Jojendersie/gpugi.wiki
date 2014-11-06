### Local Size (Block Size)

testscene.txt, pathtracer, 16 bounces RR

    GPU     Date    Size    Performance
    GM107   03.11.  4x4     340 ms
    GM107   03.11.  8x8     255 ms
    GM107   03.11.  8x16    261 ms
    GM107   03.11.  16x16   283 ms
    GK104   03.11.  4x4     325 ms
    GK104   03.11.  8x8     165 ms
    GK104   03.11.  8x16    168 ms
    GK104   03.11.  16x16   191 ms
    GK104   03.11.  32x32   237 ms

    GM107   04.11.  4x8     206 ms
    GM107   04.11.  8x8     200 ms
    GM107   04.11.  8x16    203 ms
    GM107   04.11.  16x16   212 ms
    GK104   04.11.  8x8     135 ms
    GK104   04.11.  16x16   128 ms

    GM107   05.11.  8x8     195 ms (before fix) 
    GM107   05.11.  8x16    200 ms (before fix) 
    GM107   05.11.  16x16   218 ms (before fix) 
    GK104   05.11.  8x8     135 ms (146ms before fix) (145ms no if-if)
    GK104   05.11.  8x16    116 ms (137ms before fix) (125ms no if-if)
    GK104   05.11.  16x16   128 ms (158ms before fix) (138ms no if-if)
    GM107   06.11.  8x8     175 ms (after fix)
    GM107   06.11.  8x16    178 ms (after fix)
    GM107   06.11.  16x16   188 ms (after fix)

* Optimization 03.11.->04.11.: using TextureBuffer instead of ShaderStorageBuffer
* Optimization+Feature 04.11.->05.11.: if-if implementation, light cache instead hard coded light


### Notes on Architecture
Kepler -> Maxwell
* Larger L2 Cache
* Less Bandwidth ( -> 256bit)
* Twice as many resident blocks per Multiprocessor (16 -> 32)
* More or equal Rops (total 16 (GK104, GM107) -> 32 (GM204))
* More Texture Units (32 (GK104) -> 40 (GM207))
* Similar Occupancy behaviour
* Both 255 registers (float) per Thread
* Dependent math latencies "significantly reduced", better integer throughput
* L1 and texture caches are now merged
* More Shared Memory.. per SM not per Thread
  * 48KB (GK104) -> 64kB (GM107), 86KB (GM204)
  * no longer in L1 Cache
* New features (GM104): Conservative Rasterization, third generation of delta color compression (passive!)

General notes:
* "As with Kepler, global loads in Maxwell are cached in L2 only, unless using the LDG read-only data cache mechanism introduced in Kepler."
  * const + restrict activates it in CUDA (so propably readonly + restrict in GLSL)
* Only very few differences between GM107 -> GM204
  * Mainly in newer "PolyMorph Engine" (~ fixed function stuff)
* Special function units still exist!
  * one Load/Store & SpecialFunctionUnit every 
     * .. 4 cores GM204
     * .. 6 cores GK104
* Signed int is faster than Unsigned int


Sources:
 * [Wikipedia on Maxwell](http://en.wikipedia.org/wiki/Maxwell_%28microarchitecture%29), [Wikipedia on CUDA](http://en.wikipedia.org/wiki/CUDA)
 * [GeForce GTX750 Whitepaper](http://international.download.nvidia.com/geforce-com/international/pdfs/GeForce-GTX-750-Ti-Whitepaper.pdf), [GeForce GTX980 Whitepaper](http://international.download.nvidia.com/geforce-com/international/pdfs/GeForce_GTX_980_Whitepaper_FINAL.PDF)
 * [Tuning CUDA Applications for Maxwell](http://docs.nvidia.com/cuda/maxwell-tuning-guide/index.html#axzz3I2Ix1ubW)