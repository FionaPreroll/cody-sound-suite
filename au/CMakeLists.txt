# The Audio Units (AUv2) of the plugins, for macOS: clap-wrapper (https://github.com/free-audio/clap-wrapper)
# wraps each CLAP bundle that `cargo xtask bundle` wrote to target/bundled, e.g. CodyKick.clap, in
# an Audio Unit, CodyKick.component, which carries the CLAP bundle in Contents/PlugIns and loads
# it from there. nice-plug can't make Audio Units itself. `make bundle-au` builds them, see
# Building in docs/DEVELOPMENT.md.
cmake_minimum_required(VERSION 3.21)

# 10.15 is the first macOS with std::filesystem, which clap-wrapper needs; it downloads a
# replacement for older ones.
set(CMAKE_OSX_DEPLOYMENT_TARGET 10.15 CACHE STRING "The oldest macOS the Audio Units run on")

project(cody-sound-suite-au LANGUAGES C CXX OBJC OBJCXX)

if(NOT APPLE)
    message(FATAL_ERROR "Audio Units exist on macOS only.")
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Where the CLAP bundles are, and where the Audio Units go.
set(BUNDLE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../target/bundled" CACHE PATH
    "The CLAP bundles to wrap, and where the Audio Units go")

# The version of the suite, from Cargo.toml: hosts scan an Audio Unit again when it changes.
file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/../Cargo.toml" version_line
    REGEX "^version = \"[^\"]+\"" LIMIT_COUNT 1)
string(REGEX REPLACE "^version = \"([0-9]+\\.[0-9]+\\.[0-9]+).*\"$" "\\1" VERSION "${version_line}")
if(NOT VERSION MATCHES "^[0-9]+\\.[0-9]+\\.[0-9]+$")
    message(FATAL_ERROR "No version in Cargo.toml: ${version_line}")
endif()

# The sources of clap-wrapper, the CLAP SDK and Apple's AudioUnitSDK, each pinned to the commit of
# a release. Dependabot doesn't update them: bump deliberately, the CLAP SDK and the AudioUnitSDK
# to the versions that clap-wrapper's cmake/base_sdks.cmake names.
include(FetchContent)
# clap-wrapper 0.18.0
FetchContent_Declare(clap_wrapper
    GIT_REPOSITORY https://github.com/free-audio/clap-wrapper.git
    GIT_TAG c3a2531a5e66572b4246fc64271e2103d0de37bb)
# CLAP 1.2.10, only downloaded: clap-wrapper adds it.
FetchContent_Declare(clap_sdk
    GIT_REPOSITORY https://github.com/free-audio/clap.git
    GIT_TAG 195b42a004144fab0b3cf95e9c067187d15365b7
    SOURCE_SUBDIR none)
# AudioUnitSDK 1.1.0, only downloaded: clap-wrapper builds it.
FetchContent_Declare(audio_unit_sdk
    GIT_REPOSITORY https://github.com/apple/AudioUnitSDK.git
    GIT_TAG 53a9a2008aae7fb1b0a9f093dd523b9b12f6c0d9
    SOURCE_SUBDIR none)
FetchContent_MakeAvailable(clap_sdk audio_unit_sdk)
set(CLAP_SDK_ROOT "${clap_sdk_SOURCE_DIR}")
set(AUDIOUNIT_SDK_ROOT "${audio_unit_sdk_SOURCE_DIR}")
set(CLAP_WRAPPER_DOWNLOAD_DEPENDENCIES OFF)
FetchContent_MakeAvailable(clap_wrapper)

# The four-character codes by which hosts find the Audio Units and save them in projects: like
# CLAP_ID and VST3_CLASS_ID, they never change. Apple keeps the manufacturer codes in lower case
# for itself.
set(MANUFACTURER_NAME "FionaPreroll")
set(MANUFACTURER_CODE "FPrl")

# Each plugin, its fields separated by |: the name of its bundles (bundler.toml), its bundle
# identifier, its type, an instrument (aumu), an effect (aufx) or an effect that takes MIDI notes
# (aumf), and its subtype.
set(PLUGINS
    "CodyReverb|io.github.fionapreroll.cody-reverb|aufx|Rvrb"
    "CodyCut|io.github.fionapreroll.cody-cut|aumf|Cutr"
    "CodyKick|io.github.fionapreroll.cody-kick|aumu|Kick")

foreach(plugin IN LISTS PLUGINS)
    string(REPLACE "|" ";" plugin "${plugin}")
    list(GET plugin 0 name)
    list(GET plugin 1 identifier)
    list(GET plugin 2 type)
    list(GET plugin 3 subtype)

    set(clap "${BUNDLE_DIR}/${name}.clap")
    if(NOT EXISTS "${clap}/Contents/Info.plist")
        message(FATAL_ERROR "${clap} is missing: bundle the plugins first, e.g. with make bundle.")
    endif()

    add_library(${name}_auv2 MODULE)
    set_target_properties(${name}_auv2 PROPERTIES LIBRARY_OUTPUT_DIRECTORY "${BUNDLE_DIR}")
    target_add_auv2_wrapper(
        TARGET ${name}_auv2
        OUTPUT_NAME "${name}"
        BUNDLE_IDENTIFIER "${identifier}.au"
        BUNDLE_VERSION "${VERSION}"
        MANUFACTURER_NAME "${MANUFACTURER_NAME}"
        MANUFACTURER_CODE "${MANUFACTURER_CODE}"
        INSTRUMENT_TYPE "${type}"
        SUBTYPE_CODE "${subtype}"
        # Reads the plugin's name, description and features from the CLAP bundle, which goes
        # into Contents/PlugIns.
        MACOS_EMBEDDED_CLAP_LOCATION "${clap}")
endforeach()
