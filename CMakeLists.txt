cmake_minimum_required(VERSION 3.20)
project(TAA VERSION 1.0)

set(CMAKE_CXX_STANDARD 20)

include(FetchContent)

set(avk_UseVMA ON)

FetchContent_Declare(
    Auto_Vk_Toolkit
    GIT_REPOSITORY      https://github.com/cg-tuwien/Auto-Vk-Toolkit.git
    GIT_TAG             v1.0
    GIT_SUBMODULES      "auto_vk"
)

FetchContent_MakeAvailable(Auto_Vk_Toolkit)

add_executable(${PROJECT_NAME})
add_subdirectory(source)

target_include_directories(${PROJECT_NAME} PRIVATE source)
target_include_directories(${PROJECT_NAME} PRIVATE shaders)
target_include_directories(${PROJECT_NAME} PRIVATE external/include)

target_include_directories(${PROJECT_NAME} PUBLIC Auto_Vk_Toolkit)
target_link_libraries(${PROJECT_NAME} PUBLIC Auto_Vk_Toolkit)

# Shader compilation (simple example)
# add_custom_command(TARGET ${PROJECT_NAME} PRE_BUILD
#     COMMAND ${CMAKE_COMMAND} -E copy_if_different shaders/*.glsl ${CMAKE_BINARY_DIR}/shaders/)