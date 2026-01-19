cmake_minimum_required(VERSION 3.16)
project(svg_parser LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(robot_app
  src/thresvg_parser.cpp
)

target_compile_options(robot_app PRIVATE
  -Wall -Wextra -Wpedantic
)
