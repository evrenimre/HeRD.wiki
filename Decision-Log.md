# Decision Log
## Beforetimes
### Zero-Age Main Sequence Computation: Domain and Error Tolerance
* The mass and metallicity validity ranges for the zero-age main sequence model are reduced and the error tolerances are increased. The algorithm is tested on ZAMS parameters from [MIST models](http://waps.cfa.harvard.edu/MIST/index.html), and the original mass and metallicity range did not meet the error envelope stated in the paper.

### Error Handling
* Error handling to be performed with exceptions, rather than optional return values. Negligible/no overhead on the happy path and eliminates return value checking at every caller context.
* Boost.Exception and Boost.Leaf was considered, but ultimately decided against. An error message explaining why the exception occurred is sufficient for the existing use cases. The decision can be revisited if it becomes necessary to transport more information to higher-level context for exception handling.
