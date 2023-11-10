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

### 10 Nov 2023
* Keep the unit tests for SSE modules to valid/invalid input behaviour, if the actual operation is covered by the single star evolution tests. 
    * CI tests are pretty comprehensive, testing the computed evolution trajectories against a large number of reference trajectories. This renders the per-module tests redundant.
    * It is not always easy to set up valid input data for the tests, especially if quantities not present in the SSE tracks are required.
    * The downside is loss of granularity. However, as long as the work focuses on one section of the code at a time, CI can narrow down the search space to a manageable size.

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
