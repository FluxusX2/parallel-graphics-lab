cmake_minimum_required(VERSION 3.21)
project(ParallelGraphicsLab LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Threads REQUIRED)

add_executable(raytracer src/main.cpp)
target_link_libraries(raytracer PRIVATE Threads::Threads)

# CUDA nur, wenn vorhanden: auf dem Mac wird es übersprungen
include(CheckLanguage)
check_language(CUDA)
if(CMAKE_CUDA_COMPILER)
  enable_language(CUDA)
  add_executable(raytracer_cuda src/main.cu)
endif()