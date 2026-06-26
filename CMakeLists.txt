cmake_minimum_required(VERSION 3.10)
project(KRSApp VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Include directories
include_directories(include)

# Source files
set(SOURCES
    src/main.cpp
    src/menu.cpp
    src/student_manager.cpp
    src/course_manager.cpp
    src/krs_manager.cpp
    src/grade_manager.cpp
    src/data_manager.cpp
    src/globals.cpp
    src/utils.cpp
)

# Executable
add_executable(krs_app ${SOURCES})

# Compiler warnings
if(MSVC)
    target_compile_options(krs_app PRIVATE /W4)
else()
    target_compile_options(krs_app PRIVATE -Wall -Wextra -Wpedantic)
endif()
