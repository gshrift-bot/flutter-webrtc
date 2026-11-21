include(ExternalProject)

# Ostrean: libwebrtc m144 with a larger WASAPI capture buffer (RDP clicks),
# built from gshrift-bot/libwebrtc-wrapper branch ostrean/m144-capture-buffer.
# Windows x64 only; headers are those of the v1.4.0 libwebrtc.zip.
set(ZIPFILE "${CMAKE_CURRENT_LIST_DIR}/downloads/libwebrtc-ostrean-capture-buffer-1.zip")
set(DOWNLOAD_URL "https://github.com/gshrift-bot/libwebrtc-wrapper/releases/download/ostrean-capture-buffer-1/libwebrtc.zip")
set(DOWNLOAD_SHA256 "65ab62043739f621d459130a25a1bfaa8f313a169e54d595b955cc0050b480be")

if(NOT EXISTS "${ZIPFILE}")
  message(NOTICE "download: ${DOWNLOAD_URL}")
    file(DOWNLOAD "${DOWNLOAD_URL}"
        ${ZIPFILE}
        EXPECTED_HASH SHA256=${DOWNLOAD_SHA256}
        STATUS download_status
        LOG download_log)

    if(NOT download_status EQUAL 0)
    message(FATAL_ERROR "Failed to download dependency: ${download_log}")
    endif()

    file(ARCHIVE_EXTRACT INPUT ${ZIPFILE} DESTINATION "${CMAKE_CURRENT_LIST_DIR}")
else()
  if(NOT EXISTS "${CMAKE_CURRENT_LIST_DIR}/libwebrtc")
    message(NOTICE "libwebrtc directory does not exist after extraction.")
    file(ARCHIVE_EXTRACT INPUT ${ZIPFILE} DESTINATION "${CMAKE_CURRENT_LIST_DIR}")
  endif()
  message(TRACE "libwebrtc already downloaded.")
endif()

