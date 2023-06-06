# Decision Log

## Error Handling
### May 2021
* Error handling to be performed with exceptions, rather than optional return values. Negligible/no overhead on the happy path and eliminates return value checking at every caller context.
* Boost.Exception and Boost.Leaf was considered, but ultimately decided against. An error message explaining why the exception occurred is sufficient for the existing use cases. The decision can be revisited if it becomes necessary to transport more information to higher-level context for exception handling.

## Precompiled Headers
### 18 July 2021
* Not using precompiled headers
* Clang and gcc create incompatible files, pch and gch, respectively. clang-tidy internally uses a clang compiler, so is unable to process the gch files. 
* The only workaround appears to be separately compiling pch files for clang-tidy in g++ builds. Might be an option later.

## Quantities
### 9 June 2021
* Decided against using Boost.Operators. Although it greatly simplifies adding new operators, inheritance adds an extra pointer. Since the type wraps a lone double, this means twice the memory.
* Common use cases for Quantities so far do not require operators:
    * Square of mass is not mass, but mass^2. Quantities is not a unit system, so cannot capture that.
    * Operations mixing different quantity types cannot be correctly handled by member operators of a type. Again, Quantities is not a unit system.
    * No unit-preserving operations (addition, subtraction, scaling) between quantities of the same type so far. Likely to be rare
    * Double conversion operator seems to successfully simplify expressions in many cases
* Equality operator can only perform exact comparisons, i.e. no equality with tolerance. This makes it mostly useless in unit tests.

### 30 July 2021
* Added basic arithmetic operators as a few use cases cropped up.

## Track files
### 26 June 2021
* Track files will report luminosity, radius and temperature in logarithmic units in base 10. Rationale: compatibility, as both SSE and MIST do this.

## Unit Tests
### 1 June 2021
* Tests snowball: each test tier runs all the tests belonging to the lower levels. Rationale:
    * If the test filter does not return any hits, the tests fail. So, a "trivial" tier is needed. Since compile tests are very cheap, might as well be this trivial tier.
    * Tests that use some reference data and do not have a stochastic element could be Compile or CI. However, since CI is run only when there is a new changeset, unless there are frequent commits, it can miss any problems caused by changes in dependencies. At present, Nightly is run more often than CI.
### 6 July 2023
* When comparing two track points, if the ages do not match beyond a tolerance, issue a warning and do not compare the rest of the track point properties.
* Rationale: Due to numerical errors, it is sometimes not possible to compute the evolutionary state at the same time point as the reference data. This can happen for clipped timesteps due to large radius change between two successive track points, or when divergence in mass loss computations cause a divergence in main sequence lifetimes, and the timestep sizes. When this happens, the rest of the properties will be computed at a different time point until the next evolutionary stage, and naturally will not match the reference data.

## Zero-Age Main Sequence Computation: Domain and Error Tolerance
### May 2021
* The minimum mass is set to 0.2, as at 0.1, error tolerance stated in the paper is violated
* The unit test data is generated via the original implementation of the SSE from [AMUSE](https://github.com/amusecode/amuse) over the mass and the metallicity ranges [0.1, 100] and [1e-4, 0.03], respectively.
* With [MIST models](http://waps.cfa.harvard.edu/MIST/index.html), the radius and the luminosity errors are well outside the envelope reported in the paper. However, unit test data generated from the original implementation is more suitable for testing fidelity to original implementation.

## Ubuntu Packages in GitHub Actions
### December 2021
* Problem: how to prevent reinstallation of the Ubuntu packages necessary for compiling the code every time a workflow runs?
* Caching the installed packages does not work, as it does not execute the pre- and post-installation scripts.
* Containers do not work, as Ubuntu containers are too large for caching. One can use a light-weight distro, such as Alpine. But it is not my local development environment, so not guaranteed to have all the packages.
* Conclusion: keep reinstalling.
