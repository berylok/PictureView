cmake_minimum_required(VERSION 3.16)

# ============================================================
# vcpkg 集成（必须在 project() 之前设置）
# Windows 下使用 vcpkg 提供的 x64-mingw-dynamic 三元组
# 注意：如果 build 目录已存在，必须删除后重新配置，否则缓存不会更新
# ============================================================
if(WIN32)
    set(CMAKE_TOOLCHAIN_FILE
        "D:/vcpkg/vcpkg-2026.04.27/scripts/buildsystems/vcpkg.cmake"
        CACHE STRING "vcpkg toolchain file" FORCE)
    set(VCPKG_TARGET_TRIPLET "x64-mingw-dynamic"
        CACHE STRING "vcpkg target triplet" FORCE)
    set(VCPKG_HOST_TRIPLET "x64-mingw-dynamic"
        CACHE STRING "vcpkg host triplet" FORCE)
endif()

project(PictureView VERSION 1.6.1 LANGUAGES CXX)

# 设置 C++ 标准
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)

# 查找 Qt6 包
find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets Concurrent LinguistTools)

# 查找 X11 库 (仅Linux/Unix系统需要，且非macOS)
if(UNIX AND NOT APPLE)
    find_package(X11 REQUIRED)
    find_package(X11 COMPONENTS Xext)
endif()

# 启用 Qt 的自动处理
qt_standard_project_setup()

# ============================================================
# 查找 libarchive
# Windows: 用 CMake 内置 FindLibArchive 模块，通过 vcpkg 自动处理依赖
# Linux:   继续用 pkg-config，但加 IMPORTED_TARGET 以便统一目标名
# ============================================================
if(UNIX AND NOT APPLE)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(LIBARCHIVE REQUIRED IMPORTED_TARGET libarchive)
    set(LIBARCHIVE_TARGET PkgConfig::LIBARCHIVE)
else()
    set(LibArchive_INCLUDE_DIR "D:/vcpkg/vcpkg-2026.04.27/installed/x64-mingw-dynamic/include")
    set(LibArchive_LIBRARY "D:/vcpkg/vcpkg-2026.04.27/installed/x64-mingw-dynamic/lib/libarchive.dll.a")
    find_package(LibArchive REQUIRED)
    set(LIBARCHIVE_TARGET LibArchive::LibArchive)
    message(STATUS "LibArchive target: ${LIBARCHIVE_TARGET}")
endif()

# 设置源文件
set(SOURCES
    src/main.cpp
    src/archivehandler.cpp
    src/canvascontrolpanel.cpp
    src/configmanager.cpp
    src/imagewidget_archive.cpp
    src/imagewidget_canvas.cpp
    src/imagewidget_config.cpp
    src/imagewidget_core.cpp
    src/imagewidget_file.cpp
    src/imagewidget_fileops.cpp
    src/imagewidget_help.cpp
    src/imagewidget_keyboard.cpp
    src/imagewidget_menu.cpp
    src/imagewidget_mouse.cpp
    src/imagewidget_shortcuts.cpp
    src/imagewidget_slideshow.cpp
    src/imagewidget_transform.cpp
    src/imagewidget_view.cpp
    src/imagewidget_viewmode.cpp
    src/thumbnailwidget.cpp
)

# 设置头文件
set(HEADERS
    src/archivehandler.h
    src/canvascontrolpanel.h
    src/configmanager.h
    src/imagewidget.h
    src/thumbnailwidget.h
)

# 创建可执行文件
qt_add_executable(PictureView
    ${SOURCES}
    ${HEADERS}
    src/platform_compat.h
    src/canvasoverlay.h
    src/canvasoverlay.cpp

    "${CMAKE_CURRENT_SOURCE_DIR}/app.qrc"
)


# 链接库（用导入目标替代手动列依赖库）
target_link_libraries(PictureView PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::Widgets
    Qt6::Concurrent
    ${LIBARCHIVE_TARGET}
)

# Linux 平台单独链接 X11 库
if(UNIX AND NOT APPLE AND X11_FOUND)
    target_link_libraries(PictureView PRIVATE
        ${X11_LIBRARIES}
    )
    if(X11_Xext_FOUND)
        target_link_libraries(PictureView PRIVATE ${X11_Xext_LIBRARY})
    endif()
endif()

# 包含目录（LibArchive::LibArchive 会自动带上头文件路径）
target_include_directories(PictureView PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
)

# 翻译文件设置
# ===== 翻译暂时停用，先保证 exe 能生成 =====

set(TS_FILES
    translations/PictureView_zh_CN.ts
    translations/PictureView_en_US.ts
    translations/PictureView_ja_JP.ts
    translations/PictureView_ko_KR.ts
    translations/PictureView_fr_FR.ts
    translations/PictureView_de_AT.ts
    translations/PictureView_es_AR.ts
    translations/PictureView_ru_RU.ts
    translations/PictureView_pt_BR.ts
    translations/PictureView_pt_PT.ts
    translations/PictureView_zh_TW.ts
    translations/PictureView_fr_CA.ts
    translations/PictureView_it_IT.ts
    translations/PictureView_en_CA.ts
    translations/PictureView_ar_SA.ts
    translations/PictureView_hi_IN.ts
    translations/PictureView_id_ID.ts
    translations/PictureView_nl_NL.ts
    translations/PictureView_pl_PL.ts
    translations/PictureView_tr_TR.ts
    translations/PictureView_th_TH.ts
    translations/PictureView_vi_VN.ts
)

# 添加翻译目标，并保存生成的 .qm 文件列表
qt6_add_translations(PictureView
    TS_FILES ${TS_FILES}
    QM_FILES_OUTPUT_VARIABLE qm_files
    QM_FILES_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}"
)

# 关键：确保生成 .qm 的目标先于 PictureView 构建
add_dependencies(PictureView release_translations)

# 构建后处理：将生成的 .qm 文件复制到 translations 目录
add_custom_command(TARGET PictureView POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:PictureView>/translations"
    COMMENT "Copying .qm files to translations folder"
)
foreach(qm_file ${qm_files})
    add_custom_command(TARGET PictureView POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "${qm_file}"
        "$<TARGET_FILE_DIR:PictureView>/translations"
        COMMENT "Copying ${qm_file}"
    )
endforeach()



# 设置应用程序属性
set_target_properties(PictureView PROPERTIES
    OUTPUT_NAME "PictureView"
    MACOSX_BUNDLE_BUNDLE_NAME "PictureView"
    MACOSX_BUNDLE_COPYRIGHT "Copyright @ 2025 berylok"
    MACOSX_BUNDLE_GUI_IDENTIFIER ""
    MACOSX_BUNDLE_BUNDLE_VERSION "${PROJECT_VERSION}"
    MACOSX_BUNDLE_SHORT_VERSION_STRING "${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}"
    WIN32_EXECUTABLE TRUE
)

# Linux 特定设置
if(UNIX AND NOT APPLE)
    if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/icons/PictureView.png")
        set_target_properties(PictureView PROPERTIES
            MACOSX_BUNDLE_ICON_FILE PictureView.png
        )
    endif()

    install(TARGETS PictureView
        RUNTIME DESTINATION bin
    )

    if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/PictureView.desktop")
        install(FILES PictureView.desktop
            DESTINATION share/applications
        )
    endif()

    if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/icons/PictureView.ico")
        install(FILES icons/PictureView.png
            DESTINATION share/icons/hicolor/256x256/apps
            RENAME PictureView.png
        )
    endif()
endif()

# Windows 特定设置
if(WIN32)
    set(_icon_file "${CMAKE_CURRENT_SOURCE_DIR}/icons/PictureView.ico")
    if(EXISTS "${_icon_file}")
        file(TO_NATIVE_PATH "${_icon_file}" _icon_native)
        file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/app_icon.rc"
            "1 ICON \"${_icon_native}\"\n"
        )
        enable_language(RC)
        target_sources(PictureView PRIVATE
            "${CMAKE_CURRENT_BINARY_DIR}/app_icon.rc"
        )
    else()
        message(WARNING "Icon file NOT FOUND: ${_icon_file}")
    endif()

    target_link_libraries(PictureView PRIVATE ole32)

endif()

# 编译特性设置
target_compile_definitions(PictureView PRIVATE
    APP_VERSION="${PROJECT_VERSION}"
    $<$<CONFIG:Debug>:QT_QML_DEBUG>
    $<$<CONFIG:Release>:QT_NO_DEBUG_OUTPUT>
)

# 设置版本信息
set_target_properties(PictureView PROPERTIES
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
)

if(UNIX)
    configure_file(
        ${CMAKE_CURRENT_SOURCE_DIR}/PictureView.desktop.in
        ${CMAKE_BINARY_DIR}/PictureView.desktop
        @ONLY
    )

    add_custom_command(TARGET PictureView POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
        ${CMAKE_BINARY_DIR}/PictureView.desktop
        $ENV{HOME}/.local/share/applications/PictureView.desktop
        COMMENT "Installing .desktop to ~/.local/share/applications"
    )
endif()

# 运行时 DLL 复制（Windows 动态库必做）
if(WIN32)
    add_custom_command(TARGET PictureView POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
        "D:/vcpkg/vcpkg-2026.04.27/installed/x64-mingw-dynamic/bin"
        "$<TARGET_FILE_DIR:PictureView>"
        COMMENT "Copying libarchive DLLs to output dir"
    )
endif()