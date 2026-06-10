cmake_minimum_required(VERSION 3.22.1)
project("hello-jni" LANGUAGES CXX)
include(AppLibrary)
find_package(base CONFIG REQUIRED)

set(PASS_PLUGIN
    "/Users/abdullahqureshi/Desktop/llvm-string-obfuscation-pass/pass/build19/StringObfuscationPass.so"
)

set(LLVM_OPT
    "/opt/homebrew/opt/llvm@19/bin/opt"
)

set(OBFUSCATED_OBJ
    "${CMAKE_CURRENT_BINARY_DIR}/hello-jni-obfuscated.o"
)

add_custom_command(
    OUTPUT ${OBFUSCATED_OBJ}
    COMMAND ${CMAKE_CXX_COMPILER}
        --target=aarch64-none-linux-android21
        --sysroot=${CMAKE_SYSROOT}
        -isystem
        /Users/abdullahqureshi/Desktop/android-obfuscation-demo/ndk-samples/base/src/main/cpp/include
        -DANDROID
        -fPIC
        -S
        -emit-llvm
        ${CMAKE_CURRENT_SOURCE_DIR}/hello-jni.cpp
        -o
        ${CMAKE_CURRENT_BINARY_DIR}/hello-jni.ll
    COMMAND ${LLVM_OPT}
        -load-pass-plugin
        ${PASS_PLUGIN}
        -passes=string-obfuscation
        -S
        ${CMAKE_CURRENT_BINARY_DIR}/hello-jni.ll
        -o
        ${CMAKE_CURRENT_BINARY_DIR}/hello-jni-obfuscated.ll
    COMMAND ${CMAKE_CXX_COMPILER}
        --target=aarch64-none-linux-android21
        --sysroot=${CMAKE_SYSROOT}
        -c
        ${CMAKE_CURRENT_BINARY_DIR}/hello-jni-obfuscated.ll
        -o
        ${OBFUSCATED_OBJ}
    DEPENDS
        hello-jni.cpp
)

add_app_library(hello-jni SHARED
    decode.cpp
    ${OBFUSCATED_OBJ}
)

target_link_libraries(hello-jni
    PRIVATE
    base::base
    android
    log
)
