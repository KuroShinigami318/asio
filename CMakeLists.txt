cmake_minimum_required (VERSION 3.28.3)

file(READ ${CMAKE_CURRENT_SOURCE_DIR}/Project This_Project)
project(${This_Project})
set(CMAKE_CXX_STANDARD 20)
include(get_libs_dep.cmake)
include(make_library.cmake)

set(libs_path ${CMAKE_SOURCE_DIR}/libs)
set(config_path ${CMAKE_CURRENT_SOURCE_DIR}/libs_dep.json)
get_libs_dep(${libs_path} ${config_path} ${PROJECT_NAME}_TARGETS_LINK_PRJ)
make_library()

target_compile_definitions(${PROJECT_NAME} INTERFACE ASIO_HEADER_ONLY)

foreach(TARGET_LINK_LIB ${${PROJECT_NAME}_TARGETS_LINK_PRJ})
target_link_libraries(${PROJECT_NAME} INTERFACE ${TARGET_LINK_LIB})
endforeach()