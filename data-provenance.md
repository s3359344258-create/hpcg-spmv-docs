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
| 内存 | 单条 16 GB DDR5-5600（Controller0-ChannelA-DIMM0，**单通道**；E19 核实） |
| 向量化报告 | opt 口径 + `/Qvec-report:2`，日志存档 `results/vec_report.log`（E21） |

## 测量数据

`results/*.csv` 由 `core/scripts/bench.ps1`（单配置）、`core/scripts/ab_run.ps1`（交错多配置，
E23）、`core/scripts/spmv_bench.cpp` 与 `core/scripts/bw_bench.cpp`（微基准）生成，
字段含义见各脚本头部。每条记录包含时间戳、二进制、问题规模、线程数、块数、迭代数与各阶段耗时。

## SuiteSparse 矩阵集（2026-12-16 下载）

来源：SuiteSparse Matrix Collection，`https://sparse.tamu.edu/MM/<Group>/<name>.tar.gz`。
本地快照：`data/upstream/suitesparse/<name>.tar.gz`（解压后 `<name>/<name>.mtx`）。
复现下载/校验：`core/scripts/fetch_matrices.py`（SHA-256 与下表一致，校验不过不解压）。
许可说明：集合按研究用途分发；HB 组源自 Harwell-Boeing 公开测试集，SNAP 组源自
Stanford SNAP 项目，Pothen/Norris 组为作者收集并授权研究使用；各矩阵原始出处见其矩阵页。

| Group/name | 行数 | nnz | nnz/行 | 结构类型 | tarball SHA-256 |
|---|---|---|---|---|---|
| HB/bcsstk14 | 1806 | 63454 | 35.1 | 结构力学刚度阵（带状块） | c991b4801adde149520d18969cf57dc2ed4c1ded7b147f6631f6c9edb2ec84ba |
| HB/bcsstk16 | 4884 | 290378 | 59.5 | 结构力学刚度阵 | 576aa9aabde8d766824bc21524284884b2110bd3a384d8f5a95df06a6c60cd3a |
| HB/bcsstk17 | 10974 | 428650 | 39.1 | 结构力学刚度阵 | 70657d5cab62f2947e861842013aff43e380bd37205701978016e30412d054e6 |
| HB/bcsstk18 | 11948 | 149090 | 12.5 | 结构力学刚度阵（稀疏） | ebd14190b838f623f7a3ab9c73ff88badc9f9c084b8f12862891929a7bbb8fc8 |
| HB/lock1074 | 1074 | 51588 | 48.0 | 结构力学（Lockheed） | 0ffb182cd8e6aea7401583f5e895fee871e20358076fbe64b698759e9e30f79f |
| Pothen/barth5 | 15606 | 107362 | 6.9 | CFD 非结构网格 | 298a14c5f310fcf6cbcb85eed49701257e9f7d46d4a89e24a4650e9c5a9726a3 |
| SNAP/ca-CondMat | 23133 | 186936 | 8.1 | 科研合作网络（幂律） | 58069f38f95f7fefbc8948342be144cdc0eb018fb2acf585fe96832b56a16d61 |
| SNAP/web-Stanford | 281903 | 2312497 | 8.2 | Web 超链图（幂律、极不规则） | 82558eb3a63146f7c2625e7858ad3bc860e112e77bbad728cd104e7e9bd06815 |
| Norris/torso1 | 116158 | 8516500 | 73.3 | 边界元躯干模型（近稠密） | 983dd757ab32cd67928bf4c603c0836fd2ab5eda87c9762c19885561cf50157b |

对称矩阵按完整矩阵展开（镜像非对角元）；pattern 类型取值 1.0。

## 微基准字节/FLOP 模型

`core/scripts/spmv_bench.cpp`：FLOP = 2×nnz；字节模型 ref/contig = nnz×(8B 值 + 4B 索引)
+ n×16B（x 读 + y 写，假设向量缓存驻留）；stencil 路径不读矩阵数组，模型为 n×24B
（x + y + 每行一个对角值）。计时为 2 次预热 + 7 次取 min/median，正确性对照串行参考。
工作集小于 L3（24 MB）时"有效带宽"可超过 DRAM 峰值——那是缓存带宽，roofline 图中已注明。
contig64（E20）字节模型仍用逻辑字节保证与 contig 可比，填充开销由 stderr 单独报告。
带宽天花板自 E19 起用实测：`bw_bench.cpp` STREAM triad 24 线程 best 33.0 GB/s
（单通道解析 44.8 GB/s 作参照；此前双通道解析 89.6 GB/s 已退役）。

## 引用

- J. Dongarra, M. A. Heroux, P. Luszczek. *HPCG Benchmark: A New Metric for Ranking
  High Performance Computing Systems*. 2015.
- HPCG 3.1 用户指南（仓库内 `README`、`TUNING`）。
