# Installation Guide

RAD is designed as a **header-only** C++ library. This means you do not need to compile a shared library (`.so`) or link against it manually. You simply tell ROOT where the header files are, and ROOT's Cling interpreter compiles the code on the fly at runtime (JIT compilation).

## Prerequisites

* **ROOT v6.24 or later:** (v6.28+ recommended for best RDataFrame performance).
* **C++17 Support:** Your compiler (gcc/clang) must support C++17.

---

## Method 1: Environment Variable (Recommended)

This is the fastest way to get started. You simply clone the repository and add the `rad/include` directory to your `ROOT_INCLUDE_PATH`.

### 1. Clone the Repository

    git clone [https://github.com/dglazier/rad.git](https://github.com/dglazier/rad.git)
    cd rad

### 2. Set the Environment Variable
You need to add the full path of the `include` directory to `ROOT_INCLUDE_PATH`.

**Bash (Linux/macOS):**

    export ROOT_INCLUDE_PATH=$ROOT_INCLUDE_PATH:$(pwd)/include

**Csh/Tcsh:**

    setenv ROOT_INCLUDE_PATH ${ROOT_INCLUDE_PATH}:`pwd`/include

### 3. Verify Installation
Start a ROOT session and try to include a RAD header. If no errors appear, you are ready!

    root [0] #include "KinematicsProcessor.h"
    // If this returns without error, installation is successful.

### 4. Make it Persistent
To avoid running the export command every time, add the line from Step 2 to your shell configuration file (e.g., `~/.bashrc`, `~/.zshrc`, or `~/.profile`).

---

## Method 2: CMake (For Developers)

If you are integrating RAD into a larger CMake-based project, or if you want to run the unit tests, you can use the provided CMake configuration.

### 1. Build and Install

    mkdir build && cd build
    cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install
    make install

### 2. Usage in External Project
In your `CMakeLists.txt`:

    find_package(RAD REQUIRED)
    add_executable(MyAnalysis Analysis.C)
    target_link_libraries(MyAnalysis PRIVATE rad::rad)

---

## Troubleshooting

**"file not found" errors:**
* Ensure the path in `ROOT_INCLUDE_PATH` ends in `/include` (not just the root of the repo).
* Check `echo $ROOT_INCLUDE_PATH` to ensure the path is correct and accessible.

**"syntax error" or "namespace rad not defined":**
* Ensure you are using a ROOT version that supports C++17. You can check this in ROOT:

    root [0] __cplusplus
    // Should return 201703L or greater