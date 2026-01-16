# Installation Guide

RAD is designed as a **header-only** C++ library. This means you do not need to compile a shared library (`.so`) or link against it manually. You simply tell ROOT where the header files are, and ROOT's Cling interpreter compiles the code on the fly at runtime (JIT compilation).

## Prerequisites

* **ROOT v6.24 or later:** (v6.36+ recommended for best RDataFrame performance).
* **C++17 Support:** Your compiler (gcc/clang) must support C++17.

---

## Method 1: Environment Variable (Recommended)

This is the fastest way to get started. You simply clone the repository and add the `rad/include` directory to your `ROOT_INCLUDE_PATH`.

### 1. Clone the Repository
```bash
git clone [https://github.com/dglazier/rad.git](https://github.com/dglazier/rad.git)
cd rad