# Modern C++ Template

A modern C++ project template based on CMake with the following features:

## Features

* Modern **CMake** configuration and project structure
* **Clang-Format** and **Clang-Tidy** integration for code formatting and static analysis
* **Unit testing** support with GoogleTest
* **Code coverage** support
* **Package manager** support (Conan, Vcpkg)
* **CI/CD** workflows for Windows, Linux and MacOS
* **Doxygen** documentation support
* Cross-platform support

## Getting Started

### Prerequisites

* **CMake v3.15+**
* **C++ Compiler** with C++17 support (MSVC, GCC, Clang)

### Building

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --target install
```

### Testing

```bash
cd build
ctest -C Release
```

## Project Structure

```
├── cmake/              # CMake modules and configuration
├── include/            # Public header files
├── src/                # Source files
├── test/               # Unit tests
├── CMakeLists.txt      # Main CMake configuration
├── .clang-format       # Code formatting configuration
├── .clang-tidy         # Static analysis configuration
└── .gitignore          # Git ignore patterns
```

## License

This project is licensed under the Unlicense.