cmake_minimum_required(VERSION 3.25)

project(gcli C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

add_executable(gcli)

target_sources(
        gcli PRIVATE

        src/main.c
)

target_include_directories(
        gcli PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)


add_custom_command(
        TARGET gcli POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
        ${CMAKE_CURRENT_SOURCE_DIR}/data
        $<TARGET_FILE_DIR:gcli>/data
)