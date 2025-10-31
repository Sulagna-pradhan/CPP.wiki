# DSA in C++

Welcome to **Advanced DSA in C++**! This repository is a comprehensive collection of implementations and explanations for advanced Data Structures and Algorithms (DSA) using modern C++. It's designed for developers, students, and enthusiasts looking to deepen their understanding of complex topics like graph algorithms, dynamic programming, and advanced tree structures.

Whether you're preparing for technical interviews, building efficient systems, or just exploring algorithmic thinking, this repo provides clean, well-documented code with examples and visualizations where applicable.

## Table of Contents

- [Introduction](#introduction)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Building and Running](#building-and-running)
- [Topics Covered](#topics-covered)
- [Contributing](#contributing)
- [License](#license)
- [References](#references)

## Introduction

This repository focuses on **advanced DSA topics** beyond the basics (e.g., arrays, linked lists). We emphasize:
- **Efficiency**: Optimized implementations with time/space complexity analysis.
- **Modern C++**: Use of C++11/14/17 features like smart pointers, lambdas, and templates.
- **Modularity**: Reusable code snippets that can be integrated into larger projects.
- **Testing**: Unit tests using Google Test for reliability.

The goal is to make advanced concepts accessible through practical, production-ready code.

## Repository Structure

The repo is organized by DSA category for easy navigation:

```
advanced-dsa-cpp/
├── include/          # Header files for data structures and algorithms
├── src/              # Source files with implementations
├── examples/         # Standalone example programs
├── tests/            # Unit tests
├── docs/             # Additional documentation (diagrams, complexity tables)
├── CMakeLists.txt    # Build configuration
├── README.md         # Quick start guide
└── .gitignore        # Standard ignores for C++ projects
```

- **include/**: Templates and declarations (e.g., `Graph.h`, `SegmentTree.h`).
- **src/**: Full implementations (e.g., `Dijkstra.cpp`, `FenwickTree.cpp`).
- **examples/**: Runnable demos (e.g., `graph_shortest_path.cpp`).
- **tests/**: Automated tests to verify correctness.

## Prerequisites

To get started, ensure you have:
- **C++ Compiler**: GCC 7+ or Clang 5+ (with C++17 support).
- **Build Tool**: CMake 3.10+.
- **Testing Framework**: Google Test (included as a submodule or fetched via CMake).
- **IDE/Editor**: VS Code, CLion, or any with C++ support (e.g., with clangd for LSP).

Install dependencies on Ubuntu/Debian:
```bash
sudo apt update
sudo apt install build-essential cmake libgtest-dev
```

On macOS (with Homebrew):
```bash
brew install cmake googletest
```

On Windows: Use vcpkg or MSVC with CMake.

## Building and Running

### Quick Build with CMake

1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/advanced-dsa-cpp.git
   cd advanced-dsa-cpp
   git submodule update --init --recursive  # If using submodules for GTest
   ```

2. Create build directory:
   ```bash
   mkdir build && cd build
   ```

3. Configure and build:
   ```bash
   cmake ..
   make -j$(nproc)  # Or cmake --build . --parallel
   ```

4. Run tests:
   ```bash
   ctest -V  # Verbose output
   ```

5. Run an example:
   ```bash
   ./examples/graph_shortest_path  # Outputs shortest path in a sample graph
   ```

For custom builds (e.g., debug mode):
```bash
cmake .. -DCMAKE_BUILD_TYPE=Debug
```

### Manual Compilation (for single files)

Compile an example directly:
```bash
g++ -std=c++17 -O2 examples/graph_shortest_path.cpp -o graph_shortest_path
./graph_shortest_path
```

## Topics Covered

We cover advanced topics with implementations, complexity analysis, and use cases. Each folder in `src/` has a dedicated README with proofs and edge cases.

| Category          | Topics                                      | Key Algorithms/Structures                  | Time Complexity Example |
|-------------------|---------------------------------------------|--------------------------------------------|-------------------------|
| **Graphs**        | Shortest paths, MST, Flows                  | Dijkstra, Kruskal, Ford-Fulkerson          | O(E log V)             |
| **Trees**         | Balanced trees, Segment trees               | AVL, Red-Black, Fenwick Tree               | O(log N)               |
| **DP**            | Advanced DP, Optimization                   | Knapsack variants, LIS with trees          | O(N^2) or better       |
| **Strings**       | Advanced string matching                    | Suffix Array, KMP with hashing             | O(N log N)             |
| **Math/Geometry** | Computational geometry, Number theory       | Convex Hull, FFT                           | O(N log N)             |
| **Misc**          | Heaps, Union-Find with path compression     | Priority Queue, Disjoint Set Union         | O(α(N)) nearly constant|

Check individual topic READMEs for code snippets, e.g., [Graph Algorithms](https://github.com/yourusername/advanced-dsa-cpp/wiki/Graph-Algorithms).

## Contributing

Contributions are welcome! Help us improve by adding new implementations, fixing bugs, or enhancing docs.

### Guidelines
1. Fork the repo and create a feature branch: `git checkout -b feature/amazing-new-algo`.
2. Commit changes: `git commit -m "Add: Amazing New Algo with tests"`.
3. Run tests: Ensure `ctest` passes.
4. Push and open a PR: Reference any issues.
5. Follow style: Use clang-format (`.clang-format` provided) and Google C++ Style Guide.

For major changes, open an issue first to discuss.

### Code of Conduct
We follow the [Contributor Covenant](https://www.contributor-covenant.org/version/2/0/code_of_conduct/).

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/yourusername/advanced-dsa-cpp/blob/main/LICENSE) file for details.

## References

- "Introduction to Algorithms" by Cormen et al. (CLRS)
- "Competitive Programming" by Steven Halim
- C++ Reference: [cppreference.com](https://en.cppreference.com/w/)
- LeetCode/HackerRank for practice problems

Feel free to star the repo, open issues, or contribute. Happy coding! 🚀

---

*Last updated: October 31, 2025*  
*Built from scratch for advanced DSA mastery.*