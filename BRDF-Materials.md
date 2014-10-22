## Per-Triangle

Key problem: Whatever BRDF we have, we need to sample it (generate random rays with probability given by BRDF).

Brute Force method: Generate random rays (uniform), calculate BRDF to attenuate color.
-> Bad convergence to expect.

Opposed to: Importance Sampling. Sample either with exact probability or with almost correct probability and weight difference.
There is an analytical solution for phong! According to multiple other sources, there are no analytical solutions to other BRDFs. However, this isn't necessarily the best method.. (may resemble paths that are important to not very well)

Resources on the topic:
* (The Brigade Engine Guy's Master Thesis (Must be good ;))) http://repository.tudelft.nl/view/ir/uuid%3A4a5be464-dc52-4bd0-9ede-faefdaff8be6/
  * Good explanation of Importance Sampling on page 25, exactly what I searched for
* (2004 paper) Efficient BRDF Importance Sampling Using a Factored Representation  http://cseweb.ucsd.edu/~ravir/papers/brdf/
* (2010 course) Importance Sampling for Production Rendering http://www.igorsklyar.com/system/documents/papers/4/fiscourse.comp.pdf
  * Derives analytical phong (comparatively easy)
  * Some infos to good Cook-Torrance sampling
  * Much infos about sampling of env probes
  * Complicated and lengthy
* (GPUGems3) http://http.developer.nvidia.com/GPUGems3/gpugems3_ch20.html
  * Phong again *yawn*
  * AaaaHA! "Similar importance sampling methods can be used for other material models, such as the Lafortune BRDF (Lafortune et al. 1997) or Ward's anisotropic BRDF (Walter 2005). Pharr and Humphreys 2004 gives more details on deriving sampling formulas for various BRDFs." This refers to the book ["Physically Based Rendering: From Theory to Implementation"](http://books.google.de/books?id=9nJBAJhTxt8C&printsec=frontcover&dq=Physically+Based+Rendering:+From+Theory+to+Implementation&hl=en&sa=X&ei=q8RHVLu1MIGTPLb8gcAD&redir_esc=y#v=onepage&q&f=false)



## Hierarchical BRDF

TODO