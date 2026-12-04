cmake_minimum_required(VERSION 3.25)

# Rename "myproject" / "MYPROJECT_" throughout (also in CMakePresets.json).
project(myproject VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(MYPROJECT_BUILD_TESTS "Build unit tests" ON)
option(MYPROJECT_WARNINGS_AS_ERRORS "Treat compiler warnings as errors" OFF)
option(MYPROJECT_ENABLE_SANITIZERS "Build with AddressSanitizer and UBSan" OFF)

# ---- Warnings (link PRIVATE into every target you own) ----
add_library(myproject_warnings INTERFACE)
if(MSVC)
    target_compile_options(myproject_warnings INTERFACE /W4 /permissive-
        $<$<BOOL:${MYPROJECT_WARNINGS_AS_ERRORS}>:/WX>)
else()
    target_compile_options(myproject_warnings INTERFACE -Wall -Wextra -Wpedantic -Wshadow
        $<$<BOOL:${MYPROJECT_WARNINGS_AS_ERRORS}>:-Werror>)
endif()

# ---- Sanitizers (MSVC supports AddressSanitizer only) ----
add_library(myproject_sanitizers INTERFACE)
if(MYPROJECT_ENABLE_SANITIZERS)
    if(MSVC)
        target_compile_options(myproject_sanitizers INTERFACE /fsanitize=address)
    else()
        target_compile_options(myproject_sanitizers INTERFACE
            -fsanitize=address,undefined -fno-omit-frame-pointer)
        target_link_options(myproject_sanitizers INTERFACE -fsanitize=address,undefined)
    endif()
endif()

# ---- Library: list sources explicitly (no file(GLOB)) ----
add_library(myproject
    src/example.cpp   # replace with your sources
)
add_library(myproject::myproject ALIAS myproject)
target_include_directories(myproject
    PUBLIC  $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
    PRIVATE ${PROJECT_SOURCE_DIR}/src
)
target_compile_features(myproject PUBLIC cxx_std_20)
target_link_libraries(myproject PRIVATE myproject_warnings myproject_sanitizers)

# ---- Tests ----
if(MYPROJECT_BUILD_TESTS)
    enable_testing()
    include(FetchContent)
    FetchContent_Declare(googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG        v1.16.0
        GIT_SHALLOW    TRUE
    )
    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)  # MSVC runtime consistency
    set(INSTALL_GTEST OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(googletest)

    include(GoogleTest)
    add_executable(myproject_tests
        tests/cpp/example_test.cpp   # replace with your test files
    )
    target_link_libraries(myproject_tests PRIVATE
        myproject GTest::gtest_main myproject_warnings myproject_sanitizers)
    gtest_discover_tests(myproject_tests)
endif()
