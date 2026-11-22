# 数据与代码出处

## 上游代码

| 项目 | 值 |
|---|---|
| 软件 | HPCG（High Performance Conjugate Gradients）3.1，2019-03-28 |
| 仓库 | https://github.com/hpcg-benchmark/hpcg |
| 获取方式 | `https://codeload.github.com/hpcg-benchmark/hpcg/tar.gz/refs/heads/master` |
| 获取日期 | 2026-11-22 |
| 本地快照 | `core` 仓库 commit `b50d457` |
| 许可证 | BSD 3-Clause（`core/COPYING`，Copyright 2013–2019） |
| tarball SHA-256 | `cc1c113a645a84256f2aaf79de48dd5b2b93374c09aa1764177215397c11572c`（6,540,958 字节） |

## 构建环境

| 项目 | 值 |
|---|---|
| 编译器 | MSVC 19.44.35207（Visual Studio 2022 Community） |
| 编译选项 | `/O2 /openmp /EHsc /DNDEBUG /DHPCG_NO_MPI` |
| 优化版附加 | `/arch:AVX2 /DHPCG_CONTIGUOUS_ARRAYS` |
| 操作系统 | Windows 11 |
| CPU | Intel Core i7-14650HX（24 线程） |

## 测量数据

`results/*.csv` 全部由 `core/scripts/bench.ps1` 生成，字段含义见该脚本头部。
每条记录包含时间戳、二进制、问题规模、线程数、块数、迭代数与各阶段耗时。

## 待补：SuiteSparse 矩阵集

计划从 https://sparse.tamu.edu/ 选取 8–10 个不同稀疏结构的矩阵，
每个矩阵需记录：所属组（Group）、名称、规模、非零元数、许可证。
该部分尚未开始，选型确定后补充到本文件。

## 引用

- J. Dongarra, M. A. Heroux, P. Luszczek. *HPCG Benchmark: A New Metric for Ranking
  High Performance Computing Systems*. 2015.
- HPCG 3.1 用户指南（仓库内 `README`、`TUNING`）。
