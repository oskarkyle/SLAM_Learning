cmake_minimum_required(VERSION 3.0)
project(useSophus)

# 指定 Sophus 的构建目录(本地已编译但未安装到系统的情况)
set(Sophus_DIR ${PROJECT_SOURCE_DIR}/../3rdparty/Sophus/build)

# 为使用 sophus，需要使用find_package命令找到它
find_package(Sophus REQUIRED)

# Eigen
include_directories("/usr/include/eigen3")
add_executable(useSophus useSophus.cpp)
target_link_libraries(useSophus Sophus::Sophus) # 使用别人的库

add_subdirectory(example)
