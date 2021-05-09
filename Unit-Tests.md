# Unit Tests
## Unit Test Organisation
* Unit tests for a library live under the folder UnitTest.
* The file for the entry point is named as Test\<library name\>.cpp.
* Files for actual tests are named \<name\>UnitTests.cpp.
## CMake Integration
* Unit tests are run at each build as a post-build step. This is achieved by defining a custom target in CMakeLists.txt, which is dependent on the test targets listed in src/CMakeLists.txt.
* clang-tidy emits a lot of false alarms when processing `BOOST_TEST` macros, so skips files ending with UnitTests.cpp.
* include-what-you-use incorrectly reports that Boost.Tests components need includes other than unit_test.hpp. Indicating the association in a map file solves this.
## Adding New Unit Tests
* Create a new UnitTest directory, Test\<library name\>.cpp for the entry point, \<name\>UnitTests.cpp files and CMakeLists.txt
* Add the new subdirectory to the CMakeLists.txt file of its parent
* Add the new test to `TEST_TARGETS` in src/CMakeLists.txt
* If the test adds a new command line argument, it must be added to `s_RegisteredArguments` in UnitTestUtilityFunctions.cpp.
## Unit Test Command Line Parameters
* Any unit test that employs randomly generated cases accepts the argument `-- --seed=\<value\>` to set the random number generator seed for investigating unit test failures
* Argument interpretations is local: an argument might signify different things to different callers
 


