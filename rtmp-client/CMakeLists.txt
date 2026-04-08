# For more information about using CMake with Android Studio, read the
# documentation: https://d.android.com/studio/projects/add-native-code.html

# Sets the minimum version of CMake required to build the native library.

cmake_minimum_required(VERSION 3.4.1)

# Creates and names a library, sets it as either STATIC
# or SHARED, and provides the relative paths to its source code.
# You can define multiple libraries, and CMake builds them for you.
# Gradle automatically packages shared libraries with your APK.


#add_library( # Sets the name of the library.
#             rtmp-jni
#
#             # Sets the library as a shared library.
#             SHARED
#
#             # Provides a relative path to your source file(s).
#             src/main/cpp/rtmpmuxer.c
#             src/main/cpp/librtmp-jni.h
#             src/main/cpp/librtmp-jni.c
#             src/main/cpp/librtmp/amf.c
#             src/main/cpp/librtmp/amf.h
#             src/main/cpp/librtmp/bytes.h
#             src/main/cpp/librtmp/dh.h
#             src/main/cpp/librtmp/dhgroups.h
#             src/main/cpp/librtmp/handshake.h
#             src/main/cpp/librtmp/hashswf.c
#             src/main/cpp/librtmp/http.h
#             src/main/cpp/librtmp/log.c
#             src/main/cpp/librtmp/log.h
#             src/main/cpp/librtmp/parseurl.c
#             src/main/cpp/librtmp/rtmp.c
#             src/main/cpp/librtmp/rtmp.h
#             src/main/cpp/librtmp/rtmp_sys.h
#             src/main/cpp/flvmuxer/xiecc_rtmp.c
#             src/main/cpp/flvmuxer/xiecc_rtmp.h)


add_library(
        rtmp-jni
        SHARED
        src/main/cpp/rtmpmuxer.c
        src/main/cpp/librtmp-jni.c
        src/main/cpp/librtmp/amf.c
        src/main/cpp/librtmp/hashswf.c
        src/main/cpp/librtmp/log.c
        src/main/cpp/librtmp/parseurl.c
        src/main/cpp/librtmp/rtmp.c
        src/main/cpp/flvmuxer/xiecc_rtmp.c
)

#include_directories(src/main/cpp/librtmp)

include_directories(
        src/main/cpp/librtmp
        third_party/openssl/include
)

# OpenSSL을 사용할 것이므로 NO_CRYPTO 는 정의하지 않음
#add_definitions(-DNO_CRYPTO)


# Searches for a specified prebuilt library and stores the path as a
# variable. Because CMake includes system libraries in the search path by
# default, you only need to specify the name of the public NDK library
# you want to add. CMake verifies that the library exists before
# completing its build.

find_library( # Sets the name of the path variable.
              log-lib

              # Specifies the name of the NDK library that
              # you want CMake to locate.
              log )


# Import prebuilt OpenSSL static libraries
add_library(ssl STATIC IMPORTED)
set_target_properties(ssl PROPERTIES
        IMPORTED_LOCATION
        ${CMAKE_CURRENT_SOURCE_DIR}/third_party/openssl/${ANDROID_ABI}/libssl.a
        )

add_library(crypto STATIC IMPORTED)
set_target_properties(crypto PROPERTIES
        IMPORTED_LOCATION
        ${CMAKE_CURRENT_SOURCE_DIR}/third_party/openssl/${ANDROID_ABI}/libcrypto.a
        )



# Specifies libraries CMake should link to your target library. You
# can link multiple libraries, such as libraries you define in this
# build script, prebuilt third-party libraries, or system libraries.

#target_link_libraries( # Specifies the target library.
#                       rtmp-jni
#
#                       "-Wl,-z,max-page-size=16384"
#
#                       # Links the target library to the log library
#                       # included in the NDK.
#                       ${log-lib} )

target_link_libraries(
        rtmp-jni
        ssl
        crypto
        "-Wl,-z,max-page-size=16384"
        ${log-lib}
)