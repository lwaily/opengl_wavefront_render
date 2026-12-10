cmake_minimum_required(VERSION 3.20)

project(yenderer LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_C_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON) # clangd

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

add_executable(${PROJECT_NAME}
    main.cpp
    src/camera.cpp
    src/mesh.cpp
    src/shader.cpp
    src/vertex.cpp
    src/vertex_array.cpp
    src/vertex_buffer.cpp
    src/window.cpp
    src/glad.c
    src/fast_obj.c
)


target_include_directories(${PROJECT_NAME}
    PRIVATE include
)



find_package(OpenGL REQUIRED)
find_package(glfw3 QUIET)

if(glfw3_FOUND)
    target_link_libraries(yenderer PRIVATE glfw)
else()
    message(STATUS "GLFW not found in system, using lib/libglfw3.a")
    target_link_libraries(${PROJECT_NAME}
        PRIVATE ${CMAKE_SOURCE_DIR}/lib/libglfw3.a)
endif()

