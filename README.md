# C++ 高性能指南

这是一个 C++20 系统性能工程教学仓库。它把内存与缓存、SIMD、并发、NUMA、文件 I/O、CPU 微架构和 GEMM 优化做成能编译、能测试、能跑 benchmark 的示例，而不是只讲概念。

项目状态：**stable**。九个主题模块已经完成，后续只修正确性问题和文档。

## 内容

| 模块 | 主题 |
|------|------|
| `examples/01-cmake-modern/` | 现代 CMake、preset、项目结构 |
| `examples/02-memory-cache/` | AoS/SoA、false sharing、对齐、预取 |
| `examples/03-modern-cpp/` | 移动语义、`constexpr`、ranges、容器使用习惯 |
| `examples/04-simd-vectorization/` | 自动向量化、intrinsics、SSE/AVX/NEON |
| `examples/05-concurrency/` | 原子操作、无锁队列、OpenMP、线程亲和、NUMA |
| `examples/06-distributed-mpi/` | MPI 点对点、集合通信、域分解（可选） |
| `examples/07-io-performance/` | `read` / `pread` / `mmap` 与写缓冲 |
| `examples/08-cpu-microarch/` | 分支预测、依赖链、ILP、PMU 计数器 |
| `examples/09-matrix-multiply/` | GEMM 优化案例：naive → tiling → SIMD → OpenMP |

`include/hpc/` 是公共头文件库。示例代码只依赖这层公共头文件，不在各个 example 里重复造工具函数。

## 快速开始

```bash
git clone https://github.com/holtwood-systems/cpp-high-performance-guide.git
cd cpp-high-performance-guide

cmake --preset=release
cmake --build build/release
```

运行一个内存布局 benchmark：

```bash
./build/release/examples/02-memory-cache/aos_vs_soa_bench
```

## 测试和 sanitizer

```bash
cmake --preset=debug   && cmake --build build/debug   && ctest --preset=debug
cmake --preset=release && cmake --build build/release && ctest --preset=release

cmake --preset=asan    && cmake --build build/asan    && ctest --preset=asan
cmake --preset=tsan    && cmake --build build/tsan    && ctest --preset=tsan
cmake --preset=ubsan   && cmake --build build/ubsan   && ctest --preset=ubsan
```

benchmark 也会注册进 CTest，并带有 `benchmark` label；只想跑正确性测试时可以追加 `-LE benchmark`，例如 `ctest --preset=release -LE benchmark`。

## 文档

- 文档站：<https://holtwood-systems.github.io/cpp-high-performance-guide/>
- 中文文档源：`docs/zh/`
- 贡献说明：[`CONTRIBUTING.md`](CONTRIBUTING.md)

## 技术栈

- C++20、CMake 3.20+、Ninja
- Google Test、RapidCheck、Google Benchmark
- 可选依赖：MPI、oneTBB、libnuma
- 性能分析：perf、FlameGraph、PMU 计数器

## License

[MIT](LICENSE)
