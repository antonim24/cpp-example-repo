#
# Root CMakeLists.txt for the project
#
cmake_minimum_required(VERSION 3.24)

project(
    CppExampleRepository
    VERSION 0.1.0
    DESCRIPTION "An example repository for C++ projects."
    LANGUAGES CXX
)

# C++ version
set(CXX_STANDARD 20)
set(CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Generate a compilation database
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# The location of source code can be found here
add_subdirectory(src)

# Only run the following pieces if testing is enabled
include(CTest)
if(BUILD_TESTING)
    # Add the tests directory
    add_subdirectory(tests)
endif()
