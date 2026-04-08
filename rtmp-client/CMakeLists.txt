# For more information about using CMake with Android Studio, read the
# documentation: https://d.android.com/studio/projects/add-native-code.html

# Sets the minimum version of CMake required to build the native library.

cmake_minimum_required(VERSION 3.4.1)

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

include_directories(
        src/main/cpp/librtmp
        third_party/openssl/include
)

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

target_link_libraries(
        rtmp-jni
        ssl
        crypto
        "-Wl,-z,max-page-size=16384"
        ${log-lib}
)