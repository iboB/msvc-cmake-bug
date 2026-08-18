cmake_minimum_required(VERSION 3.24 FATAL_ERROR)

project(msvc-cmake-bug)

add_library(mylib INTERFACE)
target_sources(mylib
    INTERFACE FILE_SET HEADERS
    BASE_DIRS
        include
    FILES
        mylib.hpp
)

add_executable(myexe myexe.cpp)
target_link_libraries(myexe PRIVATE mylib)
