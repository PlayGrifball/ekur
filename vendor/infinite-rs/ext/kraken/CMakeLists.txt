cmake_minimum_required(VERSION 3.5)
project(kraken)

set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin/CMake")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin/CMake")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin/CMake")

file(REMOVE_RECURSE "${CMAKE_BINARY_DIR}/bin/CMake")

set(CMAKE_CXX_STANDARD 14)
if(WIN32)
   # disable on win build
   set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -march=native")
endif()


function(add_cxx_compiler_flags)
    set(CMAKE_REQUIRED_QUIET true)
    include(CheckCXXCompilerFlag)
    set(flags ${CMAKE_CXX_FLAGS})
    foreach(flag ${ARGV})
        string(REGEX REPLACE "[^_A-Za-z0-9]" "_" stripped_flag "${flag}")
        set(var "CXX_COMPILER_FLAG_${stripped_flag}")
        check_cxx_compiler_flag("${flag}" "${var}")
        if(${var})
            set(flags "${flags} ${flag}")
        endif()
    endforeach()
    set(CMAKE_CXX_FLAGS ${flags} PARENT_SCOPE)
endfunction()

# -fno-tree-loop-vectorize: on Linux/GCC at -O3, GCC's tree-loop-vectorize pass miscompiles this
# decompressor and silently corrupts a minority of large tags (see the Linux full-dump
# investigation). Kraken's LZ copy routines are tight loops that copy from `dst - offset` into
# `dst` within the *same* output buffer, with a small, runtime-determined `offset`: once `offset`
# is smaller than the vector width, later iterations must observe earlier iterations' stores (this
# is how repeated/RLE-like byte patterns are reconstructed). GCC's loop vectorizer does not
# preserve that intra-loop read-after-write dependency for these self-referencing, pointer-cast
# copy loops (e.g. `Kraken_CopyWholeMatch`'s `for` loop over `*(uint64*)(dst+i) = *(uint64*)(src+i)`),
# so it can load several iterations' source bytes before any of the corresponding stores have
# happened, reading stale/uninitialized bytes instead of the just-written ones.
#
# Confirmed empirically against real game tags, by comparing a tag's redundant inline size field
# against its independently-stored datablock size (they must always agree): at -O3 with this flag,
# or at -O2 (which doesn't enable the loop vectorizer by default), or built with clang++ instead,
# every tag tried decompresses correctly. Without it (plain -O3/GCC), a representative run has
# many mismatches, including some wildly out of range -- matching the corruption this file used to
# work around at the ekur layer instead of fixing at the source.
# -fno-tree-slp-vectorize (SLP/straight-line vectorization, which also runs at -O3) was ruled out
# separately: it does not affect the result either way. Clang accepts GCC's -ftree-* spelling only
# via its own vectorizer controls, so this flag is simply unsupported (and unneeded) there;
# add_cxx_compiler_flags() already skips any flag check_cxx_compiler_flag() rejects.
# -march=x86-64-v3 instead of -march=native: native tunes for the build runner's CPU (GitHub's may have
# AVX-512), and the binary then dies with SIGILL on the cluster's Ryzen 6800H (AVX2). v3 = AVX2, as -mavx2 asks.
add_cxx_compiler_flags(-O3 -fno-tree-loop-vectorize -mavx -mavx2 -msse2 -march=x86-64-v3 -fPIC -pedantic -fpermissive -pedantic-errors -Wstrict-aliasing -Wno-misleading-indentation "-ftemplate-depth=1024" -Wno-unused-parameter -Wno-unused-variable -Wno-unused-but-set-variable -Wno-missing-braces -Wno-deprecated-declarations)
add_definitions(-DSIMDE_ENABLE_NATIVE_ALIASES -DSIMDE_ENABLE_OPENMP)
include_directories(.)

set(SOURCE
        kraken.h
        kraken.cpp
        )

add_library(kraken_static STATIC ${SOURCE})
