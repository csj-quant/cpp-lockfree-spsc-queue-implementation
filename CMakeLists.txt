cmake_minimum_required(VERSION 3.16)
project(cpp_lockfree_spsc_queue LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
add_executable(spsc_queue src/main.cpp)
