cmake_minimum_required(VERSION 3.25)
project(JosephsOddBuilder_Zstd
    VERSION 0.1
    DESCRIPTION "Zstandard compression Lib for Joseph's Odd Builder"
    LANGUAGES CXX
)

set(JOBZSTD_HEADERS
    job_zstd_options.h
    job_zstd_io.h
    job_zstd_dir_guard.h
    job_zstd_entry.h
    job_zstd_wire.h
    job_zstd_compressor.h
    job_zstd_decompressor.h
    # start crypto
    job_zstd_encrypting_transport.h
    job_zstd_decrypting_transport.h
    job_zstd_compressor_crypto.h
    job_zstd_decompressor_crypto.h
    job_zstd_sign.h
    job_zstd.h
)

set(JOBZSTD_SOURCES
    job_zstd_options.cpp
    job_zstd_io.cpp
    job_zstd_wire.cpp
    job_zstd_compressor.cpp
    job_zstd_decompressor.cpp
    # start crypto
    job_zstd_encrypting_transport.cpp
    job_zstd_decrypting_transport.cpp
    job_zstd_compressor_crypto.cpp
    job_zstd_decompressor_crypto.cpp
    job_zstd_sign.cpp
    job_zstd.cpp
)

set(JOBZSTD_COMPILE_THIS
    ${JOBZSTD_HEADERS}
    ${JOBZSTD_SOURCES}
)

set(JOBZSTD_EXPORT ${CMAKE_CURRENT_BINARY_DIR}/jobzstd_export.h)

if(BUILD_SHARED_LIBS)
    add_library(JosephsOddBuilder_Zstd SHARED ${JOBZSTD_COMPILE_THIS})
else()
    add_library(JosephsOddBuilder_Zstd STATIC ${JOBZSTD_COMPILE_THIS})
    target_compile_definitions(JosephsOddBuilder_Zstd PUBLIC JOBZSTD_STATIC_DEFINE)
endif()
add_library(Job::Zstd ALIAS JosephsOddBuilder_Zstd)

generate_export_header(JosephsOddBuilder_Zstd
    BASE_NAME JOBZSTD
    EXPORT_FILE_NAME "${JOBZSTD_EXPORT}"
)

target_compile_options(JosephsOddBuilder_Zstd PRIVATE
    -freflection
    -fcontracts
)

target_link_options(JosephsOddBuilder_Zstd PRIVATE
    -fcontracts
)

set_target_properties(JosephsOddBuilder_Zstd PROPERTIES
    EXPORT_NAME Zstd
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    OUTPUT_NAME "JobZstd"
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON
)

target_include_directories(JosephsOddBuilder_Zstd PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_zstd>

    ## export file
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
)

target_link_libraries(JosephsOddBuilder_Zstd PUBLIC
    Threads::Threads
    atomic
    PkgConfig::LibSodium
    PkgConfig::LibZstd
    Job::Core
    Job::Crypto
)

install(TARGETS JosephsOddBuilder_Zstd
    EXPORT JobZstdTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_zstd
)

install(FILES ${JOBZSTD_EXPORT}  DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_zstd)
install(FILES ${JOBZSTD_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_zstd)

# [pkgconfig]
set(JOBZSTD_PC_CFLAGS "")
if(NOT BUILD_SHARED_LIBS)
    set(JOBZSTD_PC_CFLAGS "-DJOBZSTD_STATIC_DEFINE")
endif()

set(PKGCONFIG_INSTALL_DIR "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
set(PKGCONFIG_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobZstd.pc")
configure_file("${CMAKE_CURRENT_SOURCE_DIR}/JobZstd.pc.in" "${PKGCONFIG_FILE}" @ONLY)
install(FILES "${PKGCONFIG_FILE}" DESTINATION "${PKGCONFIG_INSTALL_DIR}")

# [Cmake packaging]
set(JOBZSTD_CMAKE_INSTALL ${CMAKE_INSTALL_LIBDIR}/cmake/JobZstd)

install(EXPORT JobZstdTargets
    FILE JobZstdTargets.cmake
    NAMESPACE Job::
    DESTINATION "${JOBZSTD_CMAKE_INSTALL}"
)

set(JOBZSTD_VERSION_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobZstdConfigVersion.cmake")
write_basic_package_version_file(
    "${JOBZSTD_VERSION_FILE}"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)
install(FILES ${JOBZSTD_VERSION_FILE} DESTINATION ${JOBZSTD_CMAKE_INSTALL})

set(JOBZSTD_CONFIG_FILE ${CMAKE_CURRENT_BINARY_DIR}/JobZstdConfig.cmake)
configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/JobZstdConfig.cmake.in"
    "${JOBZSTD_CONFIG_FILE}"
    INSTALL_DESTINATION "${JOBZSTD_CMAKE_INSTALL}"
)
install(FILES ${JOBZSTD_CONFIG_FILE} DESTINATION ${JOBZSTD_CMAKE_INSTALL})