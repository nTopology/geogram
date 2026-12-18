vor_reset_warning_level()

if(WIN32)
  add_definitions(-D_SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS)
else()
  add_definitions(-Wno-deprecated) # PoissonRecon uses hash map
  if("${CMAKE_CXX_COMPILER_ID}" STREQUAL "GNU")
    add_definitions(-Wno-maybe-uninitialized)
  endif()
  if("${CMAKE_CXX_COMPILER_ID}" STREQUAL "Clang")
    add_definitions(-Wno-unknown-warning-option -Wno-zero-as-null-pointer-constant)
  endif()
endif()


# Since we are in a CMake "object library" (i.e.,
# a set of object files compiled with same options),
# the automatically generated geogram_EXPORTS
# pre-processor definition of the parent library
# is not automatically inherited (this is why
# I set it manually)
if(BUILD_SHARED_LIBS)
   add_definitions(-Dgeogram_EXPORTS)
   if(WIN32)
# For Windows, nothing to do, because
# LUA_DL_DLL is by-default activated in luaconf.h
   else()
      add_definitions(-DLUA_USE_DLOPEN)
   endif()
endif()

aux_source_directories(SOURCES "Source Files"               .)
aux_source_directories(SOURCES "Source Files\\rply"         rply)
aux_source_directories(SOURCES "Source Files\\shewchuk"     shewchuk)
aux_source_directories(SOURCES "Source Files\\zlib"         ${ZLIB_INCLUDE_DIR})
aux_source_directories(SOURCES "Source Files\\gzstream"     gzstream)
aux_source_directories(SOURCES "Source Files\\PoissonRecon" PoissonRecon)

if(GEOGRAM_WITH_LUA)
   aux_source_directories(SOURCES "Source Files\\lua"          lua)
endif()

if(GEOGRAM_WITH_HLBFGS)
    aux_source_directories(SOURCES "Source Files\\HLBFGS"       HLBFGS)
endif()

if(GEOGRAM_WITH_TRIANGLE)
    aux_source_directories(SOURCES "Source Files\\triangle" triangle)
endif()

# nTop: with GEOGRAM_USE_EXTERNAL_ZLIB (set by turbo), zlib comes only from the zlibstatic target linked below,
# not from a second, unconfigured copy of its sources (gz*.c then miss HAVE_UNISTD_H, which GCC 14+ needs).
if(GEOGRAM_USE_EXTERNAL_ZLIB AND ZLIB_INCLUDE_DIR)
    file(GLOB _geogram_zlib_sources RELATIVE ${CMAKE_CURRENT_SOURCE_DIR}
        "${ZLIB_INCLUDE_DIR}/*.[ch]" "${ZLIB_INCLUDE_DIR}/*.[ch]pp")
    if(_geogram_zlib_sources)
        list(REMOVE_ITEM SOURCES ${_geogram_zlib_sources})
    endif()
endif()

# nTop: GEOGRAM_WITH_POISSON=OFF drops PoissonRecon (its template code does not compile with GCC 14+).
if(DEFINED GEOGRAM_WITH_POISSON AND NOT GEOGRAM_WITH_POISSON)
    list(FILTER SOURCES EXCLUDE REGEX "^PoissonRecon/")
endif()

add_library(geogram_third_party OBJECT ${SOURCES})

ntop_import(tbb)
target_link_libraries(geogram_third_party tbb::tbb zlibstatic)

set_target_properties(
    geogram_third_party PROPERTIES
    FOLDER "GEOGRAM"
)
