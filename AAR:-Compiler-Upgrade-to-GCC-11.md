# Compiler Upgrade to GCC 11

## Background
GitHub actions deploy the code to a 20.04 Ubuntu. The most recent version of GCC on 20.04 is 9.3, and that of LLVM tools (for clang-tidy) is 10. This was limiting the C++20 features I could use in the code. Also the divergence in the default versions of GCC in 20.04 and 21.04 (10.3) was causing test failures.

## Objective
* Upgrade GCC from 9.3 to 11
* Upgrade clang-tidy to use LLVM 12

## Summary of Events
* Since 20.04 did not have the necessary packages, pulled them from a 21.04 kernel
    * sudo add-apt-repository 'deb http://mirrors.kernel.org/ubuntu hirsute main universe'
    * sudo apt-get update
* Installed GCC 11 and llvm-12-tools. 
    * sudo apt-get install g++-11  llvm-12-tools
* Boost 1.71 did not compile with g++-11. Actually it was only tested up to 8. So, upgraded boost to 1.74 (available in 21.04)
    * sudo apt-get install libboost-all-dev
* Since I gained access to 21.04 packages, also upgraded CMake to 3.18
    * sudo apt-get install cmake
* Passed the binary names for the new g++ and clang-tidy to CMake
    * cmake -B ${{github.workspace}}/build -DCMAKE_BUILD_TYPE=${{env.BUILD_TYPE}}  -DENABLE_CODE_COVERAGE=ON -DCMAKE_CXX_COMPILER=g++-11 -DCLANG_TIDY_NAME=clang-tidy-12
* The code compiled, but CodeCov reported 1% coverage. Reason: lcov was using the gcov for 9.3.0. So, passed the name of the new gcov to lcov
    * lcov --directory . --capture --output-file coverage.lcov --gcov-tool gcov-11

## Outcome
* Successfully upgraded GCC and clang-tidy
* Also upgraded Boost and CMake

## Comments
* At one point tried compiling Boost from source. Took very long.
* An alternative solution was by adding the repositories ppa:ubuntu-toolchain-r/test for g++ and ppa:mhier/libboost-latest . The latter failed- no libboost package
* Package installations take a lot of time. Should find a way to cache the build environment
* Boost is not testing with the cutting-edge GCC. Even 1.76 is tested only up to 8.0.1
 