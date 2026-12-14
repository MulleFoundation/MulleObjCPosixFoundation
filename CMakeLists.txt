cmake_minimum_required( VERSION 3.13...99.99)

project( MulleObjCPosixFoundation C)


### mulle-sde environment

# add cmake module paths to search path
list( INSERT CMAKE_MODULE_PATH 0 "${PROJECT_SOURCE_DIR}/cmake/share")
list( INSERT CMAKE_MODULE_PATH 0 "${PROJECT_SOURCE_DIR}/cmake/reflect")
list( INSERT CMAKE_MODULE_PATH 0 "${PROJECT_SOURCE_DIR}/cmake")

include( Environment)

include( Files)

### Platform gate
#
# This project only provides Posix code, so it builds everywhere except
# Windows. On Windows it must still configure harmlessly, so it can sit in a
# cross-platform craft order (see REPOS). It then stops before any library is
# defined.
#
# Returning early is deliberate. Clearing SOURCES alone leaves a header-only
# INTERFACE target behind, and PostLibrary.cmake then calls
# target_compile_definitions( PRIVATE ...) with an empty target name as soon as
# BUILD_SHARED_LIBS is on - so every dynamic build of this project fails before
# anything links. A consumer tolerates the absence: the node is marked
# `no-require-link` and `_Dependencies.cmake` falls back to find_library.
#
if( WIN32)
   message( STATUS "${PROJECT_NAME}: not Posix, building to nothing")
   set( SOURCES)
   set( STAGE2_SOURCES)
   return()
endif()

### Library

if( HEADERS_PHASE)
   install( FILES ${INSTALL_PUBLIC_HEADERS}  DESTINATION "include/MulleObjCPosixFoundation")
   install( FILES ${INSTALL_PRIVATE_HEADERS} DESTINATION "include/MulleObjCPosixFoundation")
   install( FILES ${INSTALL_CMAKE_INCLUDES}          DESTINATION "include/MulleObjCPosixFoundation/cmake")

   # short cut out
   if( NOT COMPILE_PHASE AND NOT LINK_PHASE)
      return()
   endif()
endif()

if( LINK_PHASE)
   include( Dependencies OPTIONAL)
endif()

include( Library)
include( InstallLibrary)
include( FinalOutput OPTIONAL)
