cmake_minimum_required(VERSION 2.8.11...3.30)
set(PROJECT_NAME "UmlTexter")
project(${PROJECT_NAME})

project(${PROJECT_NAME} VERSION 0.1 LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(${PROJECT_NAME} main.cpp parseClass.cpp)
