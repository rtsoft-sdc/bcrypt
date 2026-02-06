cmake_minimum_required(VERSION 3.12)

project(bcrypt)

set(CMAKE_CXX_STANDARD 11)

add_library(bcrypt STATIC src/bcrypt.cpp src/blowfish.cpp)
target_include_directories(bcrypt PRIVATE src/)
target_include_directories(bcrypt PRIVATE include/)

if(BUILD_TESTS)
  add_executable(test test/main.cpp)
  target_link_libraries(test PRIVATE bcrypt)
endif()

# Define the usage requirements for the library (public headers location)
target_include_directories(bcrypt PUBLIC
    $<INSTALL_INTERFACE:include>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
)

# Install headers
install(DIRECTORY include/ DESTINATION include)

# Install the static library artifact
install(TARGETS bcrypt
    EXPORT bcryptTargets
    RUNTIME DESTINATION bin
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib # For static libraries
)

# Generate and install the package configuration files ---
include(CMakePackageConfigHelpers)
write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/bcryptConfigVersion.cmake"
    VERSION 1.0.0
    COMPATIBILITY AnyNewerVersion
)

# Configure the H file that will define the imported targets
configure_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/cmake/bcryptConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/bcryptConfig.cmake"
    @ONLY
)

# Install the config files to the correct location for find_package()
install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/bcryptConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/bcryptConfigVersion.cmake"
    DESTINATION lib/cmake/bcrypt # Standard location for CMake packages
)

# Also export the targets file which the Config file will load
install(EXPORT bcryptTargets
    FILE bcryptTargets.cmake
    DESTINATION lib/cmake/bcrypt
)

