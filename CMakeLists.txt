# ballistic-nuon-recomp - Ballistic (NUON, 2000) on the nuonrecomp toolkit.
cmake_minimum_required(VERSION 3.16)
project(ballistic_nuon_recomp C)

if(NOT EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/nuonrecomp/CMakeLists.txt)
    message(FATAL_ERROR "nuonrecomp submodule missing. Run: git submodule update --init --recursive")
endif()
add_subdirectory(nuonrecomp)

# The program extracted from your disc (Setup.cmd step 3). Recompiled at build time;
# the generated C stays in the build tree.
set(COF ${CMAKE_CURRENT_SOURCE_DIR}/work/ballistic.cof)
if(EXISTS ${COF})
    nuon_recomp(ballistic ${COF}
        BLOBS                                       # code Ballistic copies to MPEs 1 and 2
            mpe1:80364360:424:20300000:203003b0     # resident loop
            ov0:803657a0:68:20300400:20300400       # overlays, table at 0x800772a0
            ov1:80365808:a0:20300400:20300400
            ov2:803658c0:64:20300400:20300400
            ov3:80368768:270:20300400:20300400
            ov4:80365928:68:20300400:20300400
            ov5:80365a18:29c:20300400:20300400
            ov6:80365cb8:4a4:20300400:20300400
            ov7:80366a88:9a8:20300400:20300400
            ov8:80365990:7c:20300400:20300400
            ov9:80365a10:8:20300400:20300400
        BLOBTABS
            rast:8029a288:300:20300da8)             # rasteriser variants
else()
    message(STATUS "work/ballistic.cof not found: building the toolkit only (run Setup.cmd)")
endif()
