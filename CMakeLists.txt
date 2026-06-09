cmake_minimum_required(VERSION 3.10)
project(computacao-grafica CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE FONTES_AUX   src/auxiliares/*.cpp)
file(GLOB_RECURSE FONTES_OBJ   src/objetos/*.cpp)

add_executable(cena
    TrabalhoFinal/TrabalhoFinal.cpp
    ${FONTES_AUX}
    ${FONTES_OBJ}
)

target_include_directories(cena PRIVATE include)

set_target_properties(cena PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/output"
)

add_custom_command(TARGET cena PRE_BUILD
    COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_SOURCE_DIR}/output"
)

add_custom_command(TARGET cena POST_BUILD
    COMMAND "${CMAKE_SOURCE_DIR}/output/cena"
    WORKING_DIRECTORY "${CMAKE_SOURCE_DIR}"
)