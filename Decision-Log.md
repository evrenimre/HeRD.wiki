# Decision Log
## Beforetimes
### Zero-Age Main Sequence Computation: Domain and Error Tolerance
* The minimum mass is set to 0.2, as at 0.1, error tolerance stated in the paper is violated
* The unit test data is generated via the original implementation of the SSE from [AMUSE](https://github.com/amusecode/amuse) over the mass and the metallicity ranges [0.1, 100] and [1e-4, 0.03], respectively.
* With [MIST models](http://waps.cfa.harvard.edu/MIST/index.html), the radius and the luminosity errors are well outside the envelope reported in the paper. However, unit test data generated from the original implementation is more suitable for testing correctness.

### Error Handling
* Error handling to be performed with exceptions, rather than optional return values. Negligible/no overhead on the happy path and eliminates return value checking at every caller context.
* Boost.Exception and Boost.Leaf was considered, but ultimately decided against. An error message explaining why the exception occurred is sufficient for the existing use cases. The decision can be revisited if it becomes necessary to transport more information to higher-level context for exception handling.
