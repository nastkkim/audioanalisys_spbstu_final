
cmake_minimum_required(VERSION 3.21)

cmake_policy(SET CMP0091 NEW)

project(Course_Kondri LANGUAGES C CXX)

set(CMAKE_MSVC_RUNTIME_LIBRARY
    "MultiThreaded$<$<CONFIG:Debug>:Debug>"
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/external/imgui")
set(MINIAUDIO_DIR "${CMAKE_CURRENT_SOURCE_DIR}/external/miniaudio")

set(IMGUI_SOURCES
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/backends/imgui_impl_win32.cpp
    ${IMGUI_DIR}/backends/imgui_impl_dx11.cpp
 "src/ui/AppWindow.h" "src/ui/AppWindow.cpp" "src/app/AudioProcessor.h" "src/app/AudioProcessor.cpp")

set(MINIAUDIO_SOURCES
    ${MINIAUDIO_DIR}/miniaudio.c
 "src/ui/AppWindow.h" "src/ui/AppWindow.cpp" "src/app/AudioProcessor.h" "src/app/AudioProcessor.cpp")

add_executable(Course_Kondri
    src/main.cpp

    src/audio/AudioData.cpp
    src/audio/IAudioLoader.h
    src/audio/MiniAudioLoader.cpp

    src/models/AudioFrame.cpp
    src/models/NoteInfo.h
    src/models/NoteEvent.h

    src/analysis/AudioFramer.cpp
    src/analysis/FrameAnalyzer.cpp
    src/analysis/PitchDetector.cpp
    src/analysis/NoteConverter.cpp
    src/analysis/MelodyBuilder.cpp

    src/ui/StaffView.cpp

    ${IMGUI_SOURCES}
    ${MINIAUDIO_SOURCES}
 "src/ui/AppWindow.h" "src/ui/AppWindow.cpp" "src/app/AudioProcessor.h" "src/app/AudioProcessor.cpp")

target_include_directories(Course_Kondri PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
    ${MINIAUDIO_DIR}
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
)

target_link_libraries(Course_Kondri PRIVATE
    d3d11
    dxgi
    d3dcompiler
)

if(MSVC)
    target_compile_options(Course_Kondri PRIVATE
        /W4
        /permissive-
        /utf-8
    )
endif()
