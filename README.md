# tducm_freertos_template
A template to quickly start firmware projects on the TD-UCM using FreeRTOS.

Setting up SEGGER’s SystemView

Download
https://www.segger.com/downloads/systemview/

In the src/CMakeLists.txt
target_include_directories(${ProjectName} PRIVATE
  ${CMAKE_SOURCE_DIR}/lib/SystemView/SEGGER
  ${CMAKE_SOURCE_DIR}/lib/SystemView/SYSVIEW
  ${CMAKE_SOURCE_DIR}/lib/SystemView/Config
)
target_sources(${ProjectName} PRIVATE
  ${CMAKE_SOURCE_DIR}/lib/SystemView/SYSVIEW/SEGGER_SYSVIEW.c
)
