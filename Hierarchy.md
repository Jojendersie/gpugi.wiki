# Precomputation

* Get triangles, compute BVH
* Compute BRDFs for triangles and above
* [Optional]: Tesselation

# CPU Side Runtime

* Load initial hierarchy
* On Query:
** If in hierarchy -> load more
** If triangle hit -> position known -> do nothing

# GPU Side Runtime

* Magic BRDF on hierarchy levels only
* Something simple (phong, ...) on triangle level and below (Materialindices)
* Mip mapping gives "unbiased" input for BRDF on (sub-)triangles

* Lightsample storing A
  * Put into "vertex" cache of light
  * Reduce pass (weight all, merge only "lightweight")
  * Vertices have a size (relevant for the random connected samples)
  * Different sized samples
  * Divide into light and view-pass samples - connect randomly only to light vertices