# CMakeLists.txt has to be located in the project folder and cmake has to be
# executed from 'project/build' with 'cmake ../'.
cmake_minimum_required(VERSION 3.10)
project(sbpl_spline_primitives VERSION 0.1 DESCRIPTION "Library for generating motion primitivies")
find_package(Rock)
set(ROCK_TEST_ENABLED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
rock_init()
rock_feature(NOCURDIR)
rock_standard_layout()
