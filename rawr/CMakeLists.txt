cmake_minimum_required(VERSION 3.28)

project(rawr VERSION 0.1.0 LANGUAGES CXX)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# --- Options ---
option(RAWR_ENABLE_LTO "Enable Interprocedural Optimization (LTO)" ON)
option(RAWR_NATIVE_OPT "Enable -march=native (not suitable for cross-compilation)" OFF)
option(RAWR_ASAN "Enable AddressSanitizer" OFF)
option(RAWR_UBSAN "Enable UndefinedBehaviorSanitizer" OFF)

# --- Tools ---
find_program(CLANG_TIDY_EXE clang-tidy)
find_program(CLANG_FORMAT_EXE clang-format)

if(CLANG_TIDY_EXE)
  file(GLOB_RECURSE TIDY_SOURCES "examples/*.cpp")

  add_custom_target(tidy
    COMMAND ${CLANG_TIDY_EXE} -p ${CMAKE_BINARY_DIR} --config-file=${CMAKE_CURRENT_SOURCE_DIR}/.clang-tidy --header-filter=${CMAKE_CURRENT_SOURCE_DIR}/include/rawr/.* ${TIDY_SOURCES}
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
    COMMENT "Running clang-tidy"
  )
endif()

if(CLANG_FORMAT_EXE)
  file(GLOB_RECURSE FORMAT_SOURCES 
       "include/**/*.hpp" 
       "examples/*.cpp" 
       "benchmarks/*.hpp"
       "benchmarks/*.cpp" 
       "tests/*.hpp"
       "tests/*.cpp")

  add_custom_target(format
    COMMAND ${CLANG_FORMAT_EXE} -i -style=file ${FORMAT_SOURCES}
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
    COMMENT "Running clang-format"
  )
endif()


# --- Standard settings ---
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# --- Compiler Warnings ---
if(MSVC)
  set(RAWR_WARNING_FLAGS /W3)
  add_compile_definitions(_CRT_SECURE_NO_WARNINGS _CRT_NONSTDC_NO_WARNINGS)
else()
  set(RAWR_WARNING_FLAGS -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wformat=2 -Wcast-qual -Wold-style-cast -Wundef -Werror)
  if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    list(APPEND RAWR_WARNING_FLAGS -Wno-pass-failed)
  endif()
endif()

# --- Sanitizers ---
if(RAWR_ASAN)
  add_compile_options(-fsanitize=address -fno-omit-frame-pointer -fno-optimize-sibling-calls)
  add_link_options(-fsanitize=address)
endif()

if(RAWR_UBSAN)
  add_compile_options(-fsanitize=undefined -fno-omit-frame-pointer -fno-optimize-sibling-calls -fno-sanitize-recover=undefined)
  add_link_options(-fsanitize=undefined)
endif()

# --- Native Optimization ---
if(RAWR_NATIVE_OPT)
  add_compile_options(-march=native)
  message(STATUS "Enabled -march=native (machine-specific optimization)")
endif()

# --- Library ---
add_library(rawr INTERFACE)
target_include_directories(rawr INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/sha3/include>
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/subtle/include>
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/RandomShake/include>
  $<INSTALL_INTERFACE:include>
)
target_compile_features(rawr INTERFACE cxx_std_20)

# --- LTO ---
if(RAWR_ENABLE_LTO)
  include(CheckIPOSupported)
  check_ipo_supported(RESULT result OUTPUT output)
  if(result)
    set(CMAKE_INTERPROCEDURAL_OPTIMIZATION TRUE)
  else()
    message(WARNING "LTO is not supported: ${output}")
  endif()
endif()

# --- Install ---
include(GNUInstallDirs)
install(TARGETS rawr EXPORT rawr-config INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(DIRECTORY sha3/include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(DIRECTORY RandomShake/include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(DIRECTORY subtle/include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(EXPORT rawr-config NAMESPACE rawr:: DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/rawr)

