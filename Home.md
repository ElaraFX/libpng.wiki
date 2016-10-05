## How to build LIBPNG on Windows

- Open CMake to generate MSVC solution
- In CMAKE_CXX_FLAGS_RELEASE and CMAKE_C_FLAGS_RELEASE, replace all /MD with /MT
- In CMAKE_CXX_FLAGS_DEBUG and CMAKE_C_FLAGS_DEBUG, replace all /MDd with /MTd

Name|Value
---|---
PNGARG|OFF
PNG_DEBUG|OFF
PNG_FRAMEWORK|OFF
PNG_SHARED|OFF
PNG_STATIC|ON
PNG_TESTS|OFF
ZLIB_INCLUDE_DIR|zlib/include
ZLIB_LIBRARY_DEBUG|zlib/lib/zlibstaticd.lib
ZLIB_LIBRARY_RELEASE|zlib/lib/zlibstatic.lib
ld-version-script|ON
