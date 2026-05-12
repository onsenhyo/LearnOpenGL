cmake_minimum_required(VERSION 3.10)
project(LearnOpenGL)

set(CMAKE_CXX_STANDARD 17)

# Include directories
include_directories(${CMAKE_SOURCE_DIR}/include)

# Link directories
link_directories(${CMAKE_SOURCE_DIR}/lib)

# Add executable (glad.c + main.cpp)
add_executable(LearnOpenGL src/glad.c src/main.cpp)

# Link GLFW and Windows OpenGL libraries
target_link_libraries(LearnOpenGL glfw3 opengl32 user32 gdi32 shell32)
