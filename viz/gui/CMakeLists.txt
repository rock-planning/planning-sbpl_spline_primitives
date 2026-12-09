rock_qt_library(
    TARGETPREFIX sbpl_viz_gui
    QT4_SUFFIX ""
    MISSINGQTDEPS_NOBUILD
    SOURCES
        SbplGui.cpp
    HEADERS
        SbplGui.h
    MOC
        SbplGui.h
    DEPS_QT sbpl_spline_primitives-viz
    DEPS_PKGCONFIG base-types
    DEPS_PKGCONFIG_QT vizkit3d vizkit3d-viz base-viz
)

if (TARGET sbpl_viz_gui)
    target_include_directories(sbpl_viz_gui PRIVATE ${CMAKE_SOURCE_DIR}/viz)
endif()

if (TARGET sbpl_viz_gui-qt5)
    target_include_directories(sbpl_viz_gui-qt5 PRIVATE ${CMAKE_SOURCE_DIR}/viz)
endif()

if (TARGET sbpl_viz_gui)
    rock_executable(sbpl_spline_viz_bin
        SOURCES
            main.cpp
        DEPS sbpl_viz_gui)

    if (TARGET sbpl_viz_gui-qt5)
        rock_executable(sbpl_spline_viz-qt5_bin
            SOURCES
                main.cpp
            DEPS sbpl_viz_gui-qt5)
    endif()
elseif (TARGET sbpl_viz_gui-qt5)
    rock_executable(sbpl_spline_viz_bin
        SOURCES
            main.cpp
        DEPS sbpl_viz_gui-qt5)
endif()
