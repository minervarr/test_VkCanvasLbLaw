# app_shell Host for Win32 (was app_shell/os/win32_host.cc, target app_shell_win32).
# Add after the engine and app_shell:  add_subdirectory(<glue>/windows/host app_shell_win32)
if(NOT VK_CANVAS_DIR)
    set(VK_CANVAS_DIR ${CMAKE_CURRENT_LIST_DIR}/../../../../src_VkCanvasLbLaw CACHE PATH
        "src_VkCanvasLbLaw source root")
endif()
add_library(app_shell_win32 STATIC win32_host.cc)
target_link_libraries(app_shell_win32 PUBLIC app_shell)
# win32_platform.hh lives one directory up; file_byte_reader.hh in app_shell/os.
target_include_directories(app_shell_win32 PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/..
    ${VK_CANVAS_DIR}/app_shell/os)
# ole32/shell32: the folder picker (IFileOpenDialog) and ShellExecuteW.
target_link_libraries(app_shell_win32 PUBLIC dbghelp winmm ole32 shell32)
