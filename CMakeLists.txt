# ====================================================================
#
# This file is part of Resvg4JUCE.
#
# This Source Code Form is subject to the terms of the Mozilla Public
# License, v. 2.0. If a copy of the MPL was not distributed with this
# file, You can obtain one at http://mozilla.org/MPL/2.0/.
#
# ====================================================================

cmake_minimum_required (VERSION 3.16)

project (RESVG4JUCE VERSION 0.3.0)

set (RESVG_CAPI_DIR ${CMAKE_CURRENT_LIST_DIR}/Ext/resvg/crates/c-api)

# Some CMake exporters (e.g. ninja) need a dummy library file to be present before the 
# build target referencing this file and triggering the prior build has been executed.
# Therefore we create a dummy library output file here first
set (RESVG_LIB_OUTPUT_DIR ${CMAKE_CURRENT_LIST_DIR}/Ext/resvg/target/release)

if (WIN32)
    set (RESVG_LIB_OUTPUT ${RESVG_LIB_OUTPUT_DIR}/resvg.lib)
else()
    set (RESVG_LIB_OUTPUT ${RESVG_LIB_OUTPUT_DIR}/libresvg.a)
endif()

file (MAKE_DIRECTORY ${RESVG_LIB_OUTPUT_DIR})
file (TOUCH ${RESVG_LIB_OUTPUT})

# Look up cargo at configure time. IDEs often run the build with a PATH that differs from the one
# of an interactive shell, so we also search the default rustup install locations and call cargo
# by its absolute path afterwards. Set RESVG_CARGO_EXECUTABLE to override the lookup.
if (RESVG_CARGO_EXECUTABLE AND NOT EXISTS "${RESVG_CARGO_EXECUTABLE}")
    # The cached cargo has been removed in the meantime, e.g. after switching the Rust installation
    unset (RESVG_CARGO_EXECUTABLE CACHE)
endif()

# Always look up rustc again next to the cargo found below
unset (RESVG_RUSTC_EXECUTABLE CACHE)

find_program (RESVG_CARGO_EXECUTABLE cargo
        HINTS
            "$ENV{CARGO_HOME}/bin"
            "$ENV{HOME}/.cargo/bin"
            "$ENV{USERPROFILE}/.cargo/bin"
            /opt/homebrew/opt/rustup/bin
            /usr/local/opt/rustup/bin
        DOC "Path to the cargo executable used to build resvg")

if (NOT RESVG_CARGO_EXECUTABLE)
    message (FATAL_ERROR "Resvg4JUCE: cargo was not found. Please install the Rust toolchain via rustup "
                         "(https://rustup.rs) or set RESVG_CARGO_EXECUTABLE to the full path of cargo.")
endif()

# cargo itself looks up rustc via PATH, so we explicitly point it to the rustc next to cargo
get_filename_component (RESVG_CARGO_DIR "${RESVG_CARGO_EXECUTABLE}" DIRECTORY)
find_program (RESVG_RUSTC_EXECUTABLE rustc HINTS "${RESVG_CARGO_DIR}" NO_DEFAULT_PATH)

if (NOT RESVG_RUSTC_EXECUTABLE)
    message (FATAL_ERROR "Resvg4JUCE: rustc was not found next to cargo in ${RESVG_CARGO_DIR}")
endif()

set (RESVG_CARGO ${CMAKE_COMMAND} -E env RUSTC=${RESVG_RUSTC_EXECUTABLE} ${RESVG_CARGO_EXECUTABLE})

message (STATUS "Resvg4JUCE: Using cargo at ${RESVG_CARGO_EXECUTABLE}")

# The target to trigger the rust cargo based compilation of the resvg library used.
# For macOS we need to ensure the C-Parts of it being built for the right deployment
# target by setting an environment variable first. The deployment targets used are the
# minimum ones supported by the Rust standard library for the respective architecture.
# Building the universal binary requires both Rust targets to be installed, e.g. via
# rustup target add aarch64-apple-darwin x86_64-apple-darwin
if (APPLE)
    add_custom_target (resvg_cargo_build_arm64
            WORKING_DIRECTORY ${RESVG_CAPI_DIR}
            COMMAND ${CMAKE_COMMAND} -E env MACOSX_DEPLOYMENT_TARGET=11.0 ${RESVG_CARGO} build --release --target aarch64-apple-darwin)

    add_custom_target (resvg_cargo_build_x86_64
            WORKING_DIRECTORY ${RESVG_CAPI_DIR}
            COMMAND ${CMAKE_COMMAND} -E env MACOSX_DEPLOYMENT_TARGET=10.12 ${RESVG_CARGO} build --release --target x86_64-apple-darwin)

    add_custom_target (resvg_cargo_build
            WORKING_DIRECTORY ${RESVG_LIB_OUTPUT_DIR}
            COMMAND lipo -create -output libresvg.a ../aarch64-apple-darwin/release/libresvg.a ../x86_64-apple-darwin/release/libresvg.a)

    add_dependencies (resvg_cargo_build resvg_cargo_build_arm64 resvg_cargo_build_x86_64)
else()
     add_custom_target (resvg_cargo_build
            WORKING_DIRECTORY ${RESVG_CAPI_DIR}
            COMMAND ${RESVG_CARGO} build --release)
endif()

# Make an imported targe that references the library just built
add_library (resvg STATIC IMPORTED)
add_dependencies (resvg resvg_cargo_build)
set_target_properties (resvg PROPERTIES IMPORTED_LOCATION ${RESVG_LIB_OUTPUT})
target_include_directories (resvg INTERFACE ${RESVG_CAPI_DIR})

if (CMAKE_CXX_COMPILER_ID MATCHES "Clang" OR CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    # Only apply SSE3 optimization to x86 architectures
    if (CMAKE_SYSTEM_PROCESSOR MATCHES "(x86_64|AMD64|i686)")
        target_compile_options (resvg INTERFACE -mssse3)
    endif()
endif()

# Create the Resvg4JUCE juce module target. This depends on the resvg library created above and on the juce_gui_basics module
juce_add_module (Modules/Resvg4JUCE)
target_link_libraries (Resvg4JUCE INTERFACE resvg)

# Export an alias target
add_library (jb::Resvg4JUCE ALIAS Resvg4JUCE)
