cmake_minimum_required(VERSION 3.16)
project(Space)

set(CMAKE_CXX_STANDARD 17)

# find dependencies
find_package(glfw3 3.3 REQUIRED)
find_package(OpenGL REQUIRED)

# third-party libraries
add_library(glad external/glad/src/glad.c)
target_include_directories(glad PUBLIC external/glad/include)

# set output directory for binaries
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/bin)

# add main executable
add_executable(space src/main.cpp)

# add project's main include directory
target_include_directories(space PUBLIC include)

# link all libraries to your main executable
target_link_libraries(space PRIVATE glfw glad OpenGL::GL)
