cmake_minimum_required(VERSION 4.2)
project(OpenGL)

set(CMAKE_CXX_STANDARD 20)

find_package(glfw3 REQUIRED)
find_package(OpenGL REQUIRED)

add_executable(OpenGL main.cpp
        glad.c
        Shader.h
        Shader.cpp
        stb_image.cpp
)

target_link_libraries(OpenGL PRIVATE glfw)