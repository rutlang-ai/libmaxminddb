cmake_minimum_required (VERSION 3.9...3.30)

project(maxminddb
  LANGUAGES C CXX
  VERSION 1.14.1
)
set(MAXMINDDB_SOVERSION 0.0.7)
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_EXTENSIONS OFF)

if (WIN32)
  option(MSVC_STATIC_RUNTIME "When ON the library will be built by using MT/MTd run-time libraries" OFF)
endif()
option(BUILD_SHARED_LIBS "Build shared libraries (.dll/.so) instead of static ones (.lib/.a)" OFF)
option(BUILD_TESTING "Build test programs" ON)
option(BUILD_FUZZING "Build with fuzzer" OFF)
option(MAXMINDDB_BUILD_BINARIES "Build binaries" ON)
option(MAXMINDDB_INSTALL "Generate the install target" ON)
option(MAXMINDDB_USE_SAFECPP "Harden libmaxminddb with rutlang-ai/safecpp (freestanding C++23, zero libstdc++)" ON)
set(MAXMINDDB_SAFECPP_DIR "" CACHE PATH "Optional local path to rutlang-ai/safecpp checkout")

include(GNUInstallDirs)

include(CheckTypeSize)
check_type_size("unsigned __int128" UINT128)
check_type_size("unsigned int __attribute__((mode(TI)))" UINT128_USING_MODE)
if(HAVE_UINT128)
  set(MMDB_UINT128_USING_MODE 0)
  set(MMDB_UINT128_IS_BYTE_ARRAY 0)
elseif(HAVE_UINT128_USING_MODE)
  set(MMDB_UINT128_USING_MODE 1)
  set(MMDB_UINT128_IS_BYTE_ARRAY 0)
else()
  set(MMDB_UINT128_USING_MODE 0)
  set(MMDB_UINT128_IS_BYTE_ARRAY 1)
endif()

include (TestBigEndian)
TEST_BIG_ENDIAN(IS_BIG_ENDIAN)

if (${CMAKE_SYSTEM_NAME} MATCHES "Linux")
  set(CMAKE_POSITION_INDEPENDENT_CODE ON)
endif()

configure_file(${PROJECT_SOURCE_DIR}/include/maxminddb_config.h.cmake.in
          ${CMAKE_CURRENT_BINARY_DIR}/generated/maxminddb_config.h)

add_library(maxminddb
  src/maxminddb.c
  src/data-pool.c
)
add_library(maxminddb::maxminddb ALIAS maxminddb)

if(MAXMINDDB_USE_SAFECPP)
  if(MAXMINDDB_SAFECPP_DIR)
    set(_MMDB_SAFECPP_INCLUDE_DIR "${MAXMINDDB_SAFECPP_DIR}/include")
  else()
    include(FetchContent)
    FetchContent_Declare(
      safecpp
      GIT_REPOSITORY https://github.com/rutlang-ai/safecpp.git
      GIT_TAG a5261b430a15f6ca2bd5f40cba48eeeac6e2e8b2
      GIT_SHALLOW TRUE)
    set(SAFECPP_BUILD_TESTS OFF CACHE BOOL "" FORCE)
    set(SAFECPP_BUILD_CLANG_PLUGIN OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(safecpp)
    set(_MMDB_SAFECPP_INCLUDE_DIR "${safecpp_SOURCE_DIR}/include")
  endif()
  set_source_files_properties(src/maxminddb.c src/data-pool.c PROPERTIES
    LANGUAGE CXX
    COMPILE_OPTIONS "-std=c++23;-fno-exceptions;-fno-rtti;-fno-threadsafe-statics;-fno-unwind-tables;-fno-asynchronous-unwind-tables;-Wno-deprecated;-Wno-switch-enum;-Wno-pedantic;-Wno-writable-strings;-Wno-reorder-init-list"
  )
  target_include_directories(maxminddb SYSTEM PRIVATE "${_MMDB_SAFECPP_INCLUDE_DIR}")
  target_compile_definitions(maxminddb PRIVATE MAXMINDDB_USE_SAFECPP=1)
  set_target_properties(maxminddb PROPERTIES LINKER_LANGUAGE C)
endif()

set_target_properties(maxminddb PROPERTIES VERSION ${MAXMINDDB_SOVERSION})

target_compile_definitions(maxminddb PRIVATE PACKAGE_VERSION="${PROJECT_VERSION}")

if(NOT IS_BIG_ENDIAN)
  target_compile_definitions(maxminddb PRIVATE MMDB_LITTLE_ENDIAN=1)
endif()

if(MSVC)
  target_compile_definitions(maxminddb PRIVATE _CRT_SECURE_NO_WARNINGS)
endif()

if(WIN32)
  target_link_libraries(maxminddb ws2_32)
  if(BUILD_SHARED_LIBS)
    set_target_properties(maxminddb PROPERTIES WINDOWS_EXPORT_ALL_SYMBOLS ON)
  endif()
  if(MSVC_STATIC_RUNTIME)
    # On MSVC, when MSVC_STATIC_RUNTIME is ON, MT (Release) and MTd (Debug)
    # run-time libraries will be used instead of MD/MDd. The default is OFF so
    # MD/MDd are used when nothing related is passed.
    #
    # Adapted from https://gitlab.kitware.com/cmake/community/-/wikis/FAQ#make-override-files
    set(CMAKE_USER_MAKE_RULES_OVERRIDE
        ${CMAKE_CURRENT_SOURCE_DIR}/c_flag_overrides.cmake)
    set(CMAKE_USER_MAKE_RULES_OVERRIDE_CXX
        ${CMAKE_CURRENT_SOURCE_DIR}/cxx_flag_overrides.cmake)
  endif()
endif()

target_include_directories(maxminddb PUBLIC
  $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}>
  $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
  $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/generated/>
  $<INSTALL_INTERFACE:include>
)

set(MAXMINDB_HEADERS
  include/maxminddb.h
  ${CMAKE_CURRENT_BINARY_DIR}/generated/maxminddb_config.h
)
set_target_properties(maxminddb PROPERTIES PUBLIC_HEADER "${MAXMINDB_HEADERS}")

if (MAXMINDDB_INSTALL)
  install(TARGETS maxminddb
    EXPORT maxminddb)

  # This is required to work with FetchContent
  install(EXPORT maxminddb
          FILE maxminddb-config.cmake
          NAMESPACE maxminddb::
          DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/maxminddb)
endif()

if (MAXMINDDB_BUILD_BINARIES)
  add_subdirectory(bin)
endif()

# Check if man pages exist, if not, generate them
if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/man")
    find_program(PERL perl)
    if(PERL)
        message(STATUS "Generating man pages")
        execute_process(
            COMMAND ${PERL} ${CMAKE_CURRENT_SOURCE_DIR}/dev-bin/make-man-pages.pl
            WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
        )
    else()
        message(WARNING "Perl not found. Unable to generate man pages.")
    endif()
endif()

# Install man pages if they exist
if(MAXMINDDB_INSTALL AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/man")
    install(
        DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/man/man1
        DESTINATION ${CMAKE_INSTALL_MANDIR}
    )

    install(
        DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/man/man3
        DESTINATION ${CMAKE_INSTALL_MANDIR}
    )
endif()

if (BUILD_TESTING)
  enable_testing()
  add_subdirectory(t)
endif()

# Generate libmaxminddb.pc file for pkg-config
# Set the required variables as same with autotools
set(prefix ${CMAKE_INSTALL_PREFIX})
set(exec_prefix ${CMAKE_INSTALL_PREFIX})
set(libdir ${CMAKE_INSTALL_LIBDIR})
set(includedir ${CMAKE_INSTALL_INCLUDEDIR})
set(PACKAGE_VERSION ${maxminddb_VERSION})

if (MAXMINDDB_INSTALL)
  configure_file(${CMAKE_CURRENT_SOURCE_DIR}/src/libmaxminddb.pc.in
    ${CMAKE_CURRENT_BINARY_DIR}/src/libmaxminddb.pc
    @ONLY)

  install(FILES ${CMAKE_CURRENT_BINARY_DIR}/src/libmaxminddb.pc
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/pkgconfig)
endif()

# uninstall target
if(NOT TARGET uninstall)
  configure_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/cmake_uninstall.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/cmake_uninstall.cmake"
    IMMEDIATE @ONLY)

  add_custom_target(uninstall
    COMMAND ${CMAKE_COMMAND} -P ${CMAKE_CURRENT_BINARY_DIR}/cmake_uninstall.cmake)
endif()
