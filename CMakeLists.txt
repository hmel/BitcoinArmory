CMAKE_MINIMUM_REQUIRED(VERSION 3.10)
SET(CMAKE_CXX_STANDARD 17)
PROJECT(BitcoinArmory C CXX)

# Find system liblmdb
find_package(PkgConfig REQUIRED)
pkg_check_modules(LMDB REQUIRED lmdb)

# Find system libcapnp
#Workaround for buggy debian cmake file
set(FOUND_LIBATOMIC TRUE)
find_package(CapnProto REQUIRED)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

OPTION(ENABLE_TESTS "enable building of tests" OFF)
SET(THIRD_PARTY_PATH ".." CACHE STRING "path 3rd party libs")

#### detect build env ####

IF (CMAKE_SYSTEM_NAME STREQUAL "MSYS")
    SET(MINGW 1)
ENDIF ()

#### absolute 3rd party path ####
IF (NOT IS_ABSOLUTE ${THIRD_PARTY_PATH})
    GET_FILENAME_COMPONENT (THIRD_PARTY_PATH ${THIRD_PARTY_PATH} REALPATH)
ENDIF ()
MESSAGE (" * third party libs path: ${THIRD_PARTY_PATH} * ")

#### find libraries ####
IF (MINGW)
    SET(CMAKE_FIND_LIBRARY_PREFIXES "")
    SET(CMAKE_FIND_LIBRARY_SUFFIXES .a .so .dll)
    SET(CMAKE_LIBRARY_HINTS /usr/lib /usr/include)
ELSE ()
    SET(CMAKE_FIND_LIBRARY_PREFIXES "lib")
    SET(CMAKE_FIND_LIBRARY_SUFFIXES .a .so)
    SET(CMAKE_LIBRARY_HINTS "")
ENDIF ()

## libbtc ##
IF (IS_ABSOLUTE ${THIRD_PARTY_PATH})
    SET(LIBBTC_PATH ${THIRD_PARTY_PATH}/libbtc)
ELSE ()
    SET(LIBBTC_PATH ${CMAKE_SOURCE_DIR}/${THIRD_PARTY_PATH}/libbtc)
ENDIF ()

FIND_LIBRARY (LIBBTC_LIB libbtc HINTS
    ${LIBBTC_PATH}/.libs
    ${LIBBTC_PATH}/lib
    ${LIBBTC_PATH}/build
)
IF (NOT LIBBTC_LIB)
    MESSAGE(FATAL_ERROR "Could not find libbtc")
ENDIF ()
SET(LIBBTC_INCLUDE_DIR ${LIBBTC_PATH})

## lws ##
IF (IS_ABSOLUTE ${WITH_LWS})
    # do nothing
ELSE ()
    SET(WITH_LWS ${CMAKE_SOURCE_DIR}/${WITH_LWS})
ENDIF ()

## libwebsockets ##
IF (IS_ABSOLUTE ${THIRD_PARTY_PATH})
    SET(LWS_PATH ${THIRD_PARTY_PATH}/libwebsockets)
ELSE ()
    SET(LWS_PATH ${CMAKE_SOURCE_DIR}/${THIRD_PARTY_PATH}/libwebsockets)
ENDIF ()

FIND_LIBRARY (LIBWEBSOCKETS_LIB libwebsockets_static HINTS
    ${LWS_PATH}/build/lib)
IF (NOT LIBWEBSOCKETS_LIB)
    MESSAGE(FATAL_ERROR "Could not find WS lib")
ENDIF ()
SET(LIBWEBSOCKETS_INCLUDE_DIRS ${LWS_PATH}/build/include)

SET(CAPNP_SUFFIX c++/src)
SET(CAPNP_INCLUDE_DIRS ${CAPNP_SUFFIX})

## gtest ##
IF (ENABLE_TESTS)
    FIND_LIBRARY(GTEST_LIB libgtest_main.dll HINTS ${CMAKE_LIBRARY_HINTS})
    IF (NOT GTEST_LIB)
        MESSAGE(FATAL_ERROR "Could not find gtest lib")
    ENDIF ()
    MESSAGE ("gtest lib: ${GTEST_LIB}")
ENDIF (ENABLE_TESTS)

IF (NOT CMAKE_BUILD_TYPE)
    SET(CMAKE_BUILD_TYPE RelWithDebInfo CACHE STRING "Release with debug info version" FORCE)
ENDIF ()

include(GCCToolchain)
include(CompilerColorDiagnostics)
include(CompilerWarnings)

SET(CMAKE_POSITION_INDEPENDENT_CODE ON)
IF (MSVC OR MINGW)
    add_definitions(-DNOMINMAX -D_WINSOCKAPI_)
ENDIF ()

# this is the main project
add_subdirectory(cppForSwig)
