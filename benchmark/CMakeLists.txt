find_package(benchmark CONFIG QUIET)
if(NOT TARGET benchmark::benchmark)
    message(WARNING "Google Benchmark not found — skipping benchmark build.")
    return()
endif()

message(STATUS "Google Benchmark found — building benchmarks")

macro(add_benchmark NAME)
    add_executable(${NAME} ${ARGN})
    target_link_libraries(${NAME} PRIVATE benchmark::benchmark)
    nexusforce_compiler_options(${NAME})
endmacro()
