# SSE Unit Tests
* Unit test data is created by running AMUSE.SSE over the mass and metallicity combinations stated in Hurley00. The mass values are approximate, but should be close. See the script at [here.](https://github.com/evrenimre/HeRD/blob/main/src/SSE/UnitTests/Scripts/DataGeneratorSSE.py)
* Test data generator script uses two attributes for versioning
    * Version: Version of the XML document. New version number when there is a semantic or a structural change.
    * UUID: Indicates a new run of the generator. This could be, for example, due to running AMUSE.SSE with different parameters.
    * There is also a timestamp in ISO 8601 format
## Updating Datasets
* Unit tests use version and UUID to prevent unexpected updates to the dataset.
* When there is a new version of a dataset, just run the unit tests, and amend expected version/UUID numbers for the failing tests
## ZAMS Unit Tests
* ZAMS unit test data is created from the first track points of evolutionary tracks generated for SSE unit tests. Each track point belongs to the ZAMS state of a different star.
