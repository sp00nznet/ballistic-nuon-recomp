# ballistic-nuon-recomp - Ballistic (NUON, 2000) on the nuonrecomp toolkit.
cmake_minimum_required(VERSION 3.16)
project(ballistic_nuon_recomp C)

if(NOT EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/nuonrecomp/CMakeLists.txt)
    message(FATAL_ERROR "nuonrecomp submodule missing. Run: git submodule update --init --recursive")
endif()
add_subdirectory(nuonrecomp)
# ponytail: the game host (recompiled C + runtime) lands here once the toolkit can decode and emit.
