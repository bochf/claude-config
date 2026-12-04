---
paths:
  - "**/*.{cpp,cc,cxx,h,hpp,hxx,ipp}"
  - "**/CMakeLists.txt"
  - "**/*.cmake"
  - "CMakePresets.json"
---

# C++ Rules

## Language and Formatting

- Standard: C++20 (`CMAKE_CXX_STANDARD 20`, `CMAKE_CXX_EXTENSIONS OFF`). No compiler-specific extensions.
- `.clang-format` is authoritative. Run `clang-format -i` on every file you change; never hand-align code.
- Fix clang-tidy findings in code you touch. Do not add `NOLINT` without a comment explaining why.

## Naming

- Types, classes, enums, concepts: `PascalCase`
- Functions, variables, parameters: `snake_case`
- Private data members: `snake_case_` (trailing underscore)
- Constants and enumerators: `kPascalCase`
- Macros: `UPPER_SNAKE_CASE` (avoid macros when `constexpr` or templates work)
- Namespaces: lowercase; files: `snake_case.hpp` / `snake_case.cpp`

## Headers

- Use `#pragma once`.
- Include what you use; do not rely on transitive includes.
- Include order: matching header, C system, C++ standard, third-party, project (clang-format enforces grouping).
- Never write `using namespace` in a header. In `.cpp` files, only inside function scope.
- Keep implementation out of headers unless it is a template, `constexpr`, or a trivial inline.

## Resources and Ownership

- RAII everywhere. No raw `new`/`delete`, no `malloc`/`free`.
- `std::unique_ptr` is the default owner; `std::shared_ptr` only for genuinely shared ownership.
- Raw pointers and references are non-owning. Use `std::span` and `std::string_view` for non-owning parameters, and never store them beyond the caller's lifetime.
- Follow the rule of zero; if you must write one special member function, define or delete all five.

## Correctness

- `const` by default for variables, parameters, and member functions.
- Mark single-argument constructors `explicit` and overriding functions `override`.
- Add `[[nodiscard]]` to functions whose return value must not be ignored (errors, newly allocated resources).
- Use `enum class`, `static_cast`, and `std::array`; never C-style casts or arrays.
- Error handling: follow the existing convention in the module (exceptions or `std::expected`). Never let exceptions cross a C API, thread, or callback boundary.
- Initialize every variable at declaration.

## Concurrency

- No data races. Guard shared state with `std::mutex` and `std::scoped_lock`; prefer `std::jthread`.
- Document the thread-safety of every public class in its doc comment.
- Run the `asan` preset (and a TSan build if available) after any change to concurrent code.

## CMake

- Target-based only: `target_link_libraries`, `target_include_directories`, `target_compile_options` with explicit `PUBLIC`/`PRIVATE`/`INTERFACE`.
- Never use global `include_directories`, `link_libraries`, or `add_definitions`.
- List source files explicitly; do not use `file(GLOB ...)` for sources.
- Warnings in the dev preset: `-Wall -Wextra -Wpedantic -Werror` (GCC/Clang), `/W4 /WX` (MSVC). Never lower warning levels to make code compile.
- Keep `CMAKE_EXPORT_COMPILE_COMMANDS ON` so clang-tidy and IDEs work.

## Portability

- Code must compile with GCC, Clang, and MSVC.
- Use `std::filesystem::path` for paths; never build paths with string concatenation or hardcoded `/` or `\`.
- No `<bits/stdc++.h>`, no POSIX-only or Windows-only APIs outside a platform layer.

## Performance

- Do not optimize without a measurement (benchmark or profiler output) showing the need.
- Pass cheap types and sink parameters by value; pass large read-only types by `const&`.

## C++ Tests

- Framework: GoogleTest. Test file for `src/net/socket.cpp` is `tests/cpp/net/socket_test.cpp`.
- Register tests with `gtest_discover_tests` so `ctest -R` can select them.
- Use `TEST_P` / `TYPED_TEST` for variations instead of copy-pasted tests.
- Prefer `EXPECT_*` over `ASSERT_*` unless continuing would crash or be meaningless.
- Doc comments: Doxygen style (`///`) on all public API in `include/`.