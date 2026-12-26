# app_shell Host for Android (was app_shell/os/*android*, activity_bridge, launch_intent, safe_area,
# storage_permission, target app_shell_android). Add after the engine and app_shell:
#   set(APP_SHELL_NATIVE_APP_GLUE_DIR ${ANDROID_NDK}/sources/android/native_app_glue)
#   add_subdirectory(<glue>/android/app_shell app_shell_android)
#
# activity_bridge.cc is the C++ end of java/io/nava/appshell/AppShellActivity.java. The Java half is NOT
# compiled by CMake (it is Gradle's), so the consumer adds this directory to its own sourceSets:
#   sourceSets.main.java.srcDirs += '<glue>/android/app_shell/java'
# Without it the JNI method lookups fail and every service of that file becomes a no-op (quiet
# degradation, not a crash: see the exception handling in activity_bridge.cc).
if(NOT ANDROID)
    return()
endif()
if(NOT VK_CANVAS_DIR)
    set(VK_CANVAS_DIR ${CMAKE_CURRENT_LIST_DIR}/../../../../src_VkCanvasLbLaw CACHE PATH
        "src_VkCanvasLbLaw source root")
endif()
if(NOT APP_SHELL_NATIVE_APP_GLUE_DIR)
    message(FATAL_ERROR
        "app_shell on Android needs APP_SHELL_NATIVE_APP_GLUE_DIR "
        "(the NDK's sources/android/native_app_glue)")
endif()
add_library(app_shell_android STATIC
    activity_bridge.cc
    android_host.cc
    app_paths_android.cc
    launch_intent.cc
    safe_area.cc
    storage_permission.cc)
target_link_libraries(app_shell_android PUBLIC app_shell android log)
# jni_util.hh, android_platform.hh and fullscreen.hh live in the parent directory (the engine's Android
# backend of this glue).
target_include_directories(app_shell_android PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${APP_SHELL_NATIVE_APP_GLUE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/..)
