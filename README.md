# Nexus-Parallel

<p align="center">
  <strong>High-Performance Parallel Compute & Shading Pipeline Built with C++ and CMake</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C++17_/_20-18181B?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Build_System-CMake_/_Ninja-18181B?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/Subsystem-Direct3D_Compute-18181B?style=for-the-badge&logo=windows&logoColor=white" alt="Direct3D" />
  <img src="https://img.shields.io/badge/License-MIT-18181B?style=for-the-badge" alt="License" />
</p>

---

## Overview

**Nexus-Parallel** is a low-latency parallel computing architecture designed to exploit multi-threaded CPU SIMD execution and hardware-accelerated GPU compute shaders. Built with native C++, CMake, and Ninja, it is targeted at workloads demanding fine-grained concurrency, high memory bandwidth, and deterministic execution profiles.

---

## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/C++17_/_C++20-18181B?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/CMake-18181B?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/Ninja-18181B?style=for-the-badge&logo=ninja&logoColor=white" alt="Ninja" />
  <img src="https://img.shields.io/badge/GCC_/_MinGW-18181B?style=for-the-badge&logo=gnu&logoColor=white" alt="MinGW" />
  <img src="https://img.shields.io/badge/Direct3D_HLSL-18181B?style=for-the-badge&logo=windows&logoColor=white" alt="Direct3D" />
</p>

---

## Key Technical Highlights

- **Multi-Core Work Distribution**: Dispatches parallel compute tasks across CPU worker threads with minimal synchronization contention.
- **Hardware Shader Acceleration**: Integrates with Direct3D shader compilation runtimes (`D3Dcompiler_47.dll`) for GPGPU computational dispatch.
- **Modern Build Pipeline**: Managed via CMake and Ninja for ultra-fast incremental rebuilds and cross-platform toolchain compatibility.
- **Low-Overhead Native Execution**: Employs RAII, cache-conscious data structures, and zero-allocation memory pooling in hot execution loops.

---

## Repository Structure

```
Nexus-Parallel/
├── CMakeCache.txt           # Cached build toolchain configurations
├── build.ninja              # Ninja build execution manifests
├── cmake_install.cmake      # Target installation rules
├── D3Dcompiler_47.dll       # Direct3D shader compiler runtime
├── libgcc_s_seh-1.dll       # GCC runtime exception handling library
└── README.md
```

---

## Building and Compiling

### Prerequisites
* CMake 3.20+
* Ninja build system
* MinGW-w64 or MSVC (C++17/C++20 compliant compiler)

### Build Instructions
```bash
# Clone the repository
git clone https://github.com/prannesshkva/Nexus-Parallel.git
cd Nexus-Parallel

# Configure build using Ninja generator
cmake -B build -G "Ninja" -DCMAKE_BUILD_TYPE=Release

# Compile all targets
ninja -C build
```

---

## Author

* **Author**: [Prannessh KVA](https://github.com/prannesshkva)
* **Focus**: High-Performance Systems, Parallel Computing, and Native Runtime Optimization

---

## License

This project is licensed under the MIT License.
