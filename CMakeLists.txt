cmake_minimum_required(VERSION 3.16)
project(Space)

set(CMAKE_CXX_STANDARD 17)

# Find GLFW
find_package(glfw3 3.3 REQUIRED)

# Find OpenGL (comes with macOS)
find_package(OpenGL REQUIRED)

# Add GLAD source files
add_library(glad external/glad/src/glad.c)
target_include_directories(glad PUBLIC external/glad/include)

# Add the main executable
add_executable(space src/main.cpp)

# Add your project's main include directory
target_include_directories(space PUBLIC include)

# Link all libraries
target_link_libraries(space PRIVATE glfw glad OpenGL::GL)
