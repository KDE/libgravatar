# SPDX-FileCopyrightText: none
# SPDX-License-Identifier: BSD-3-Clause
add_definitions(-DTRANSLATION_DOMAIN=\"libgravatar6\")
add_library(KPim6Gravatar)
add_library(KPim6::Gravatar ALIAS KPim6Gravatar)

target_sources(
    KPim6Gravatar
    PRIVATE
        misc/gravatarcache.cpp
        misc/hash.cpp
        widgets/gravatardownloadpixmapwidget.cpp
        widgets/gravatardownloadpixmapdialog.cpp
        widgets/gravatarconfiguresettingswidget.cpp
        widgets/gravatarconfiguresettingsdialog.cpp
        job/gravatarresolvurljob.cpp
        job/gravatarresolvurljob.h
        misc/hash.h
        misc/gravatarcache.h
        gravatar_private_export.h
        widgets/gravatarconfiguresettingswidget.h
        widgets/gravatardownloadpixmapdialog.h
        widgets/gravatardownloadpixmapwidget.h
        widgets/gravatarconfiguresettingsdialog.h
)

ecm_qt_declare_logging_category(KPim6Gravatar HEADER gravatar_debug.h IDENTIFIER GRAVATAR_LOG CATEGORY_NAME org.kde.pim.gravatar
        OLD_CATEGORY_NAMES log_gravatar
        DESCRIPTION "libgravatar (libgravatar)" EXPORT GRAVATAR
)

kconfig_add_kcfg_files(KPim6Gravatar
    settings/gravatarsettings.kcfgc
)

if(COMPILE_WITH_UNITY_CMAKE_SUPPORT)
    set_target_properties(
        KPim6Gravatar
        PROPERTIES
            UNITY_BUILD
                ON
    )
endif()
ecm_generate_export_header(KPim6Gravatar
    BASE_NAME gravatar
    VERSION ${GRAVATAR_VERSION}
    DEPRECATED_BASE_VERSION 0
    USE_VERSION_HEADER
)
target_link_libraries(
    KPim6Gravatar
    PUBLIC
        Qt::Widgets
    PRIVATE
        KF6::ConfigCore
        KF6::I18n
        KF6::WidgetsAddons
        KF6::ConfigGui
        KF6::ConfigWidgets
        Qt::Network
)
target_include_directories(KPim6Gravatar INTERFACE "$<INSTALL_INTERFACE:${KDE_INSTALL_INCLUDEDIR}/KPim6/Gravatar/>")

target_include_directories(KPim6Gravatar PUBLIC "$<BUILD_INTERFACE:${gravatar_SOURCE_DIR}/src>")

set_target_properties(
    KPim6Gravatar
    PROPERTIES
        VERSION
            ${GRAVATAR_VERSION}
        SOVERSION
            ${GRAVATAR_SOVERSION}
        EXPORT_NAME
            Gravatar
)

install(TARGETS KPim6Gravatar EXPORT KPim6GravatarTargets ${KDE_INSTALL_TARGETS_DEFAULT_ARGS})

ecm_generate_headers(Gravatar_Camelcase_job_HEADERS
  HEADER_NAMES
  GravatarResolvUrlJob
  REQUIRED_HEADERS Gravatar_job_HEADERS
  PREFIX Gravatar
  RELATIVE job
)

ecm_generate_headers(Gravatar_Camelcase_misc_HEADERS
  HEADER_NAMES
  GravatarCache
  REQUIRED_HEADERS Gravatar_misc_HEADERS
  PREFIX Gravatar
  RELATIVE misc
)

ecm_generate_headers(Gravatar_Camelcase_widgets_HEADERS
  HEADER_NAMES
  GravatarConfigureSettingsDialog
  GravatarDownloadPixmapWidget
  GravatarDownloadPixmapDialog
  GravatarConfigureSettingsWidget
  REQUIRED_HEADERS Gravatar_widgets_HEADERS
  PREFIX Gravatar
  RELATIVE widgets
)

install(
    FILES
        ${Gravatar_Camelcase_widgets_HEADERS}
        ${Gravatar_Camelcase_job_HEADERS}
        ${Gravatar_Camelcase_misc_HEADERS}
    DESTINATION ${KDE_INSTALL_INCLUDEDIR}/KPim6/Gravatar/Gravatar
    COMPONENT Devel
)

set(GRAVATAR_FILES
    ${Gravatar_widgets_HEADERS}
    ${Gravatar_job_HEADERS}
    ${Gravatar_misc_HEADERS}
)

install(
    FILES
        ${GRAVATAR_FILES}
        ${CMAKE_CURRENT_BINARY_DIR}/gravatar_export.h
        ${CMAKE_CURRENT_BINARY_DIR}/gravatarsettings.h
    DESTINATION ${KDE_INSTALL_INCLUDEDIR}/KPim6/Gravatar/gravatar
    COMPONENT Devel
)

ecm_qt_install_logging_categories(EXPORT GRAVATAR FILE libgravatar.categories DESTINATION ${KDE_INSTALL_LOGGINGCATEGORIESDIR})

ecm_generate_qdoc(KPim6Gravatar gravatar.qdocconf
    HEADERS
        ${GRAVATAR_FILES}
        gravatar_qdocmoduleheader.h
)

ecm_add_installed_library_check(KPim6Gravatar
    PACKAGE_NAME "KPim6Gravatar"
    PACKAGE_VERSION ${GRAVATAR_VERSION}
    PACKAGE_TARGET_NAMESPACE "KPim6::"
)

ecm_installed_library_check_include_strings(KPim6Gravatar
    HEADERS
    ${GRAVATAR_FILES}
    PREFIX gravatar
)

ecm_installed_library_check_include_strings(KPim6Gravatar
    HEADERS
    ${Gravatar_Camelcase_widgets_HEADERS}
    ${Gravatar_Camelcase_job_HEADERS}
    ${Gravatar_Camelcase_misc_HEADERS}
    PREFIX Gravatar
)
