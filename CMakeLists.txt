cmake_minimum_required(VERSION 3.25)
project(sqlite_slim LANGUAGES C)

file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/sqlite3.h" _sqlite_version_line
    REGEX "^#define SQLITE_VERSION ")
string(REGEX REPLACE "^#define SQLITE_VERSION +\"([0-9.]+)\"" "\\1"
    SQLITE_VERSION_STRING "${_sqlite_version_line}")

add_library(sqlite_slim STATIC sqlite3.c)
target_include_directories(sqlite_slim PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
set_target_properties(sqlite_slim PROPERTIES C_STANDARD 11)
# GDAL requires column-metadata support to build its SQLite-backed drivers.
target_compile_definitions(sqlite_slim PUBLIC SQLITE_ENABLE_COLUMN_METADATA)

message(STATUS "sqlite_slim: SQLite ${SQLITE_VERSION_STRING}")
