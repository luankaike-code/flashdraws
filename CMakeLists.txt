# SPDX-FileCopyrightText: 2026 luankaike-code <https://github.com/luankaike-code>
#
# SPDX-License-Identifier: GPL-3.0-or-later

cmake_minimum_required(VERSION 3.16)

project(flashdraws VERSION 0.2.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTORCC ON)

find_package(Qt6 REQUIRED COMPONENTS
    Quick
    Widgets
)

if(WIN32)
    find_program(WINDEPLOYQT_EXECUTABLE NAMES windeployqt)
    set(CMAKE_INSTALL_PREFIX "${CMAKE_CURRENT_SOURCE_DIR}/dist/windows")
elseif(UNIX AND NOT APPLE)
    set(CMAKE_INSTALL_PREFIX "${CMAKE_CURRENT_SOURCE_DIR}/dist/linux")
endif()

qt_standard_project_setup(REQUIRES 6.5)

qt_add_executable(appflashdraws
    config/appicon.rc

    source/backend/utils/filesGrabber/filesGrabber.cpp
    source/backend/componentsQml/timer/timer.cpp
    source/backend/utils/clipboard/clipboard.cpp
    source/backend/componentsQml/homeWindowBackend/homeWindowBackend.cpp
    source/backend/applicationBackend/applicationBackend.cpp
    source/backend/componentsQml/imagesWindowBackend/imagesWindowBackend.cpp
    source/backend/utils/sessionModeReader/sessionModeReader.cpp
    source/backend/componentsQml/sessionControlWindowBackend/sessionControlWindowBackend.cpp
    source/backend/componentsQml/sessionControlWindowBackend/utils/sessionControlWindowMode/sessionControlWindowMode.cpp
    source/backend/helpers/classroomSessionHelper/classroomSessionHelper.cpp
    source/backend/helpers/classroomSessionHelper/helpers/classroomSessionRoadmapStep/classroomSessionRoadmapStep.cpp
    source/backend/helpers/timeConvertion/timeConvertion.cpp
)

qt_add_qml_module(appflashdraws
    URI flashdraws
    VERSION 1.0

    SOURCES
        source/backend/main.cpp
        source/backend/utils/filesGrabber/filesGrabber.h source/backend/utils/filesGrabber/filesGrabber.cpp
        source/backend/componentsQml/timer/timer.h source/backend/componentsQml/timer/timer.cpp
        source/backend/utils/clipboard/clipboard.h source/backend/utils/clipboard/clipboard.cpp

        source/backend/applicationBackend/applicationBackend.hpp source/backend/applicationBackend/applicationBackend.cpp

        source/backend/componentsQml/sessionControlWindowBackend/sessionControlWindowBackend.h source/backend/componentsQml/sessionControlWindowBackend/sessionControlWindowBackend.cpp
        source/backend/componentsQml/homeWindowBackend/homeWindowBackend.h source/backend/componentsQml/homeWindowBackend/homeWindowBackend.cpp
        source/backend/componentsQml/imagesWindowBackend/imagesWindowBackend.h source/backend/componentsQml/imagesWindowBackend/imagesWindowBackend.cpp

        source/backend/enums/sessionModes.h

        source/backend/utils/sessionModeReader/sessionModeReader.h source/backend/utils/sessionModeReader/sessionModeReader.cpp

        source/backend/componentsQml/sessionControlWindowBackend/utils/sessionControlWindowMode/sessionControlWindowMode.h source/backend/componentsQml/sessionControlWindowBackend/utils/sessionControlWindowMode/sessionControlWindowMode.cpp
        source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMInfinityTime/SCWMInfinityTime.h source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMInfinityTime/SCWMInfinityTime.cpp
        source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMSandbox/SCWMSandbox.h source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMSandbox/SCWMSandbox.cpp
        source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMNormal/SCWMNormal.h source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMNormal/SCWMNormal.cpp
        source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMInfinityImages/SCWMInfinityImages.h source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMInfinityImages/SCWMInfinityImages.cpp
        source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMClassroom/SCWMClassroom.h source/backend/componentsQml/sessionControlWindowBackend/utils/SCWMClassroom/SCWMClassroom.cpp

        source/backend/helpers/classroomSessionHelper/classroomSessionHelper.h source/backend/helpers/classroomSessionHelper/classroomSessionHelper.cpp
        source/backend/helpers/classroomSessionHelper/helpers/classroomSessionRoadmapStep/classroomSessionRoadmapStep.h source/backend/helpers/classroomSessionHelper/helpers/classroomSessionRoadmapStep/classroomSessionRoadmapStep.cpp
        source/backend/helpers/timeConvertion/timeConvertion.h source/backend/helpers/timeConvertion/timeConvertion.cpp

        source/backend/helpers/responseData/responseData.h
    QML_FILES
        source/frontend/Main.qml
        source/frontend/components/defaultWindow/DefaultWindow.qml

        source/frontend/components/homeWindow/HomeWindow.qml

        source/frontend/components/inputs/Input.qml
        source/frontend/components/inputs/InputNumber.qml
        source/frontend/components/inputs/InputNumberWithMagnitude.qml

        source/frontend/components/magnitudeDisplay/MagnitudeDisplay.qml
        source/frontend/components/magnitudeDisplay/MagnitudeObj.qml
        source/frontend/components/magnitudeDisplay/TimeDisplay.qml
        source/frontend/components/toggleButton/ToggleButton.qml
        source/frontend/components/imageButton/ImageButton.qml

        source/frontend/components/sessionWrapper/SessionWrapper.qml
        source/frontend/components/sessionWrapper/components/dialogConfirmFinishSession/DialogConfirmFinishSession.qml
        source/frontend/components/sessionWrapper/components/sessionControlWindow/SessionControlWindow.qml
        source/frontend/components/sessionWrapper/components/imagesWindow/ImagesWindow.qml

        source/frontend/components/buttonFolderDialog/ButtonFolderDialog.qml
    RESOURCES
        application.qrc
)

if(UNIX AND NOT APPLE)
    add_compile_definitions(__float80=long\ double)
endif()

set_target_properties(appflashdraws PROPERTIES
    WIN32_EXECUTABLE TRUE
)

target_include_directories(appflashdraws PRIVATE
    source/backend/utils/filesGrabber
    source/backend/componentsQml/timer
    source/backend/utils/clipboard
    source/backend/componentsQml/homeWindowBackend
    source/backend/applicationBackend/
    source/backend/componentsQml/imagesWindowBackend/
    source/backend/enums/
    source/backend/utils/sessionModeReader/
    source/backend/helpers/classroomSessionHelper/
    source/backend/componentsQml/sessionControlWindowBackend/
    source/backend/helpers/classroomSessionHelper/helpers/classroomSessionRoadmapStep/
    source/backend/helpers/timeConvertion/
)

target_link_libraries(appflashdraws
    PRIVATE
        Qt6::Quick
        Qt6::Widgets
)

install(TARGETS appflashdraws
    BUNDLE DESTINATION .
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

## RELEASE CONFIGURATION

if(WIN32)
    set(APP_INSTALL_DATADIR ".")
elseif(UNIX AND NOT APPLE)
    set(APP_INSTALL_DATADIR "${CMAKE_INSTALL_DATADIR}/doc/flashdraws")
endif()

string(TIMESTAMP APP_RELEASE_DATE "%Y-%m-%d")
set(APP_OUTPUT_DIR "${CMAKE_INSTALL_PREFIX}" )
set(APP_OUTPUT_CONFIG_DIR "${APP_OUTPUT_DIR}/config")

set(CPACK_PACKAGE_NAME "FlashDraws")
set(CPACK_PACKAGE_VENDOR "luankaike-code")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Ferramenta para facilitar a prática de desenhos gestuais")
set(CPACK_PACKAGE_DESCRIPTION "Ferramenta para facilitar a prática de desenhos gestuais")
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE.md")
set(CPACK_PACKAGE_CONTACT "luankaikemacksantos@gmail.com")
set(CPACK_PACKAGE_HOMEPAGE_URL "https://github.com/luankaike-code/flashdraws")
set(CPACK_PACKAGE_VERSION "${PROJECT_VERSION}")

install(
    FILES
        "assets/screenshot_home.png"
        "assets/screenshot_home.png.license"
        "assets/screenshot_session_started.png"
        "assets/screenshot_session_started.png.license"
        "assets/screenshot_session_no_started.png"
        "assets/screenshot_session_no_started.png.license"
    DESTINATION "${APP_INSTALL_DATADIR}/assets/"
    PERMISSIONS
        OWNER_READ OWNER_WRITE
        GROUP_READ WORLD_READ
        WORLD_READ WORLD_EXECUTE
)

install(FILES "README.md"
    DESTINATION "${APP_INSTALL_DATADIR}"
    PERMISSIONS
        OWNER_READ OWNER_WRITE
        GROUP_READ WORLD_READ
        WORLD_READ WORLD_EXECUTE
)

install(FILES "LICENSE.md"
    DESTINATION "${APP_INSTALL_DATADIR}/copyright"
    PERMISSIONS
        OWNER_READ OWNER_WRITE
        GROUP_READ WORLD_READ
        WORLD_READ WORLD_EXECUTE
)

if(WIN32)
    set(APP_NAME "FlashDraws")
    set(APP_VERSION "${PROJECT_VERSION}")
    set(APP_PUBLISHER "luankaike-code")
    set(APP_URL "https://github.com/luankaike-code/flashdraws")
    set(APP_EXE_NAME "appflashdraws.exe")
    set(APP_EXE_REL_PATH "bin/appflashdraws.exe")
    set(APP_ID_GUID "864FBCDE-5315-4A5D-979C-5F736A4284E1")
    set(APP_ICO_FILE "${CMAKE_CURRENT_SOURCE_DIR}/assets/flashdraws.ico")
    set(APP_STAGING_DIR "${CMAKE_INSTALL_PREFIX}")

    file(TO_NATIVE_PATH "${CMAKE_INSTALL_PREFIX}" APP_STAGING_DIR)
    file(TO_NATIVE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/assets/flashdraws.ico" APP_ICO_FILE)

    configure_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/config/flashdraws.iss.in"
        "${CMAKE_CURRENT_BINARY_DIR}/flashdraws.iss"
        @ONLY
    )

    # GET ALL DEPENDENCIES
    install(CODE "
        set(EXE_PATH \"\$ENV{DESTDIR}\${CMAKE_INSTALL_PREFIX}/bin/appflashdraws.exe\")
        set(QML_DIR \"${CMAKE_CURRENT_SOURCE_DIR}\")

        execute_process(
            COMMAND \"${WINDEPLOYQT_EXECUTABLE}\"
                    --compiler-runtime
                    --verbose 1
                    --qmldir \"\${QML_DIR}\"
                    \"\${EXE_PATH}\"
            RESULT_VARIABLE deploy_result
        )
    ")
elseif(UNIX AND NOT APPLE)
    set(CPACK_PACKAGE_DIRECTORY "${APP_OUTPUT_DIR}")

    install(TARGETS appflashdraws
        BUNDLE DESTINATION .
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        PERMISSIONS
            OWNER_READ OWNER_WRITE OWNER_EXECUTE
            GROUP_READ GROUP_EXECUTE
            WORLD_READ WORLD_EXECUTE
    )

    install(FILES "assets/flashdraws.svg"
            DESTINATION "share/icons/hicolor/scalable/apps/"
            PERMISSIONS
                OWNER_READ OWNER_WRITE
                GROUP_READ WORLD_READ
                WORLD_READ WORLD_EXECUTE
    )

    configure_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/config/io.github.luankaikecode.flashdraws.metainfo.xml.in"
        "${APP_OUTPUT_CONFIG_DIR}/io.github.luankaikecode.flashdraws.metainfo.xml"
        @ONLY
    )

    configure_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/config/io.github.luankaikecode.flashdraws.desktop.in"
        "${APP_OUTPUT_CONFIG_DIR}/io.github.luankaikecode.flashdraws.desktop"
        @ONLY
    )

    install(FILES "${APP_OUTPUT_CONFIG_DIR}/io.github.luankaikecode.flashdraws.metainfo.xml"
        DESTINATION "${CMAKE_INSTALL_DATADIR}/metainfo"
    )

    install(FILES "${APP_OUTPUT_CONFIG_DIR}/io.github.luankaikecode.flashdraws.desktop"
        DESTINATION share/applications
        PERMISSIONS
            OWNER_READ OWNER_WRITE
            GROUP_READ WORLD_READ
            WORLD_READ WORLD_EXECUTE
    )

    # RPM (FEDORA) CONFIGURATION
    set(CPACK_DEBIAN_PACKAGE_DESCRIPTION "Um aplicativo para facilitar a prática de desenho gestual")
    set(CPACK_RPM_PACKAGE_ARCHITECTURE "x86_64")
    set(CPACK_RPM_PACKAGE_REQUIRES
        "qt6-qtdeclarative, qt6-qtbase-gui, qt6-qtimageformats"
    )
    set(CPACK_RPM_PACKAGE_AUTOREQ ON)
    set(CPACK_RPM_PACKAGE_LICENSE "GPL-3.0-or-later")

    # DEB (DEBIAN) CONFIGURATION
    set(CPACK_DEBIAN_PACKAGE_SECTION "devel")
    set(CPACK_RPM_PACKAGE_DESCRIPTION "Um aplicativo para facilitar a prática de desenho gestual")
    set(CPACK_DEBIAN_PACKAGE_DEPENDS
        "qt6-declarative-dev"
    )
    set(CPACK_DEBIAN_PACKAGE_GENERATE_SHLIBS ON)
endif()

include(CPack)
