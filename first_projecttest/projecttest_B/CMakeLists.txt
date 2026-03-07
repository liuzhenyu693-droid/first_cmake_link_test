cmake_minimum_required(VERSION 3.10)
project(firstlink)

add_executable(linktest maintest.cpp)

target_link_libraries(linktest PRIVATE mathplus::math_plus)