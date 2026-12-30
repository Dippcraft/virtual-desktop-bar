# plugin/CMakeLists.txt
set(virtualdesktopbar_SRCS
        VirtualDesktopBar.cpp
        VirtualDesktopBarPlugin.cpp
        VirtualDesktopBar.hpp
)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

add_library(virtualdesktopbaroccupiedscroll SHARED ${virtualdesktopbar_SRCS})

target_include_directories(virtualdesktopbaroccupiedscroll PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(virtualdesktopbaroccupiedscroll
        Qt::Core
        Qt::DBus
        Qt::Qml
        Qt::Widgets
        KF6::I18n
        KF6::Service
        KF6::WindowSystem
        KWin::kwin
        Plasma::Plasma
        Plasma::Activities
)

install(TARGETS virtualdesktopbaroccupiedscroll DESTINATION ${KDE_INSTALL_QMLDIR}/org/kde/plasma/virtualdesktopbaroccupiedscroll)
install(FILES qmldir DESTINATION ${KDE_INSTALL_QMLDIR}/org/kde/plasma/virtualdesktopbaroccupiedscroll)
