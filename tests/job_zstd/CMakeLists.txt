cmake_minimum_required(VERSION 3.25)

option(JOB_TEST_BENCHMARKS "Build and run benchmarks (Release only)" ON)

add_executable(test_job_zstd
    transient_test_filesystem.h
    transient_test_filesystem.cpp
    transient_test_corruption.h
    transient_test_corruption.cpp
    main.cpp
    test_job_zstd_options.cpp
    test_job_zstd_dir_guard.cpp
    test_job_zstd_wire.cpp
    test_job_zstd_entry.cpp
    test_job_zstd_io.cpp
    test_job_zstd_compressor.cpp
    test_job_zstd_decompressor.cpp
    test_job_zstd_encrypting_transport.cpp
    test_job_zstd_decrypting_transport.cpp
    test_job_zstd_compressor_crypto.cpp
    test_job_zstd_decompressor_crypto.cpp
    test_job_zstd_sign.cpp
    test_job_zstd.cpp
)

if(CMAKE_BUILD_TYPE STREQUAL "Release" AND JOB_TEST_BENCHMARKS)
    message(STATUS "Building benchmarks into tests")
    target_compile_definitions(test_job_zstd PRIVATE JOB_TEST_BENCHMARKS)
elseif(JOB_TEST_BENCHMARKS)
    message(STATUS "Benchmarks require a Release build")
else()
    message(STATUS "Benchmarks disabled")
endif()

target_compile_options(test_job_zstd PRIVATE
    -freflection
    -fcontracts
)

target_link_options(test_job_zstd PRIVATE
    -fcontracts
)

set_target_properties(test_job_zstd PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(test_job_zstd PRIVATE
    Catch2::Catch2WithMain
    Threads::Threads
    atomic
    PkgConfig::LibSodium
    PkgConfig::LibZstd
    Job::Core
    Job::Crypto
    Job::Zstd
)

add_test(NAME job_zstd COMMAND test_job_zstd)