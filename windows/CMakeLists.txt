cmake_minimum_required(VERSION 3.15)
set(PROJECT_NAME "flutter_webrtc")
project(${PROJECT_NAME} LANGUAGES CXX)

if (CMAKE_VERSION VERSION_GREATER_EQUAL "3.24.0")
  cmake_policy(SET CMP0135 NEW)
endif()

set(FLUTTER_WEBRTC_LIBWEBRTC_ROOT "" CACHE PATH
  "Optional matched Windows libwebrtc bundle root (include/ and lib/)")
if(FLUTTER_WEBRTC_LIBWEBRTC_ROOT)
  set(flutter_webrtc_include_dir "${FLUTTER_WEBRTC_LIBWEBRTC_ROOT}/include")
  set(flutter_webrtc_library_dir "${FLUTTER_WEBRTC_LIBWEBRTC_ROOT}/lib")
  foreach(required_file
      "${flutter_webrtc_include_dir}/libwebrtc.h"
      "${flutter_webrtc_library_dir}/libwebrtc.dll.lib"
      "${flutter_webrtc_library_dir}/libwebrtc.dll")
    if(NOT EXISTS "${required_file}")
      message(FATAL_ERROR "Incomplete FLUTTER_WEBRTC_LIBWEBRTC_ROOT: ${required_file}")
    endif()
  endforeach()
else()
  include("${CMAKE_CURRENT_SOURCE_DIR}/../third_party/CMakeLists.txt")
  set(flutter_webrtc_include_dir "${CMAKE_CURRENT_SOURCE_DIR}/../third_party/libwebrtc/include")
  set(flutter_webrtc_library_dir "${CMAKE_CURRENT_SOURCE_DIR}/../third_party/libwebrtc/lib/win64")
endif()

# This value is used when generating builds using this plugin, so it must
# not be changed
set(PLUGIN_NAME "flutter_webrtc_plugin")

add_definitions(-DLIB_WEBRTC_API_DLL)
add_definitions(-DRTC_DESKTOP_DEVICE)

add_library(${PLUGIN_NAME} SHARED
  "../common/cpp/src/flutter_common.cc"
  "../common/cpp/src/flutter_data_channel.cc"
  "../common/cpp/src/flutter_data_packet_cryptor.cc"
  "../common/cpp/src/flutter_frame_cryptor.cc"
  "../common/cpp/src/flutter_media_stream.cc"
  "../common/cpp/src/flutter_peerconnection.cc"
  "../common/cpp/src/flutter_frame_capturer.cc"
  "../common/cpp/src/flutter_video_renderer.cc"
  "../common/cpp/src/flutter_screen_capture.cc"
  "../common/cpp/src/flutter_webrtc.cc"
  "../common/cpp/src/flutter_webrtc_base.cc"
  "flutter_webrtc_plugin.cc"
  "task_runner_windows.cc"
)

include_directories(
  "${CMAKE_CURRENT_SOURCE_DIR}"
  "${CMAKE_CURRENT_SOURCE_DIR}/../common/cpp/include"
  "${CMAKE_CURRENT_SOURCE_DIR}/../third_party/svpng"
  "${flutter_webrtc_include_dir}"
)

apply_standard_settings(${PLUGIN_NAME})
set_target_properties(${PLUGIN_NAME} PROPERTIES
  CXX_VISIBILITY_PRESET hidden)
target_compile_definitions(${PLUGIN_NAME} PRIVATE FLUTTER_PLUGIN_IMPL)
target_include_directories(${PLUGIN_NAME} INTERFACE
  "${CMAKE_CURRENT_SOURCE_DIR}"
  "${CMAKE_CURRENT_SOURCE_DIR}/../common/cpp/include"
  "${flutter_webrtc_include_dir}"
)
target_link_libraries(${PLUGIN_NAME} PRIVATE 
  flutter
  flutter_wrapper_plugin
  "${flutter_webrtc_library_dir}/libwebrtc.dll.lib"
)

# List of absolute paths to libraries that should be bundled with the plugin
set(flutter_webrtc_bundled_libraries
  "${flutter_webrtc_library_dir}/libwebrtc.dll"
  PARENT_SCOPE
)
