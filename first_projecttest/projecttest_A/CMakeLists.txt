cmake_minimum_required(VERSION 3.10)
project(funcusingtest)

add_library(math_plus STATIC math_plus.cpp)

target_include_directories(math_plus PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})