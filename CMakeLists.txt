cmake_minimum_required(VERSION 3.15)
project(zsp_utils VERSION 0.1.1)
set(CMAKE_CXX_STANDARD 17)

juce_add_modules(
  ${PROJECT_SOURCE_DIR}/zsp_params
)

