# 测法说明

## 环境

- CPU：Intel Core i7-14650HX（8 P-core + 8 E-core，24 线程）
- 内存：双通道 DDR5
- 系统：Windows 11，MSVC 19.44（VS2022），`/O2 /arch:AVX2 /openmp`
- 编译定义：`HPCG_NO_MPI`；优化版另加 `HPCG_CONTIGUOUS_ARRAYS`
- 问题：104³（1,124,864 未知数，29,791,000 非零元），默认 27 点模板

## 三个测量陷阱

### 1. 热漂移（最大 2×）

同一二进制、同一参数，连续压测两小时后可从未降频的 11.3s 漂到 22.8s。
两次测量各自"稳定"（±2%），但相差 2 倍。**单次测量或连续测同一配置都会得到错误结论。**

处理：A/B 交错执行 + 每组 5 次取最小值；跑分之间强制冷却 5s；记录全部样本而不是只报一个数。

### 2. HPCG 的轮数跳变

HPCG 会重复若干轮 CG 填满 `rt` 秒。`rt` 稍变或机器变快，轮数就可能从 1 跳到 2，
MG 时间直接翻倍。**不同配置的墙钟时间不可直接比较。**

处理：从报告里读 `Total number of optimized iterations`，用
`MG 时间 / 总迭代数` 归一化，得到"每次 CG 迭代的 MG 时间"。

### 3. rating 会奖励"做更多无用功"

`rating = 总浮点运算 / 总时间`。迭代数增加会抬高 rating（同一时间做了更多运算），
所以 rating 高不等于快。

处理：只把 rating 当参考，主指标是归一化时间；报告里同时给出迭代数。

## 标准流程

```powershell
# 1. 交替跑 A（基线）和 D（优化），各 5 次
#    A: HPCG_SYMGS=ref
#    D: HPCG_SYMGS=slab, HPCG_SLABS=24
# 2. 取 min 与 median
# 3. 归一化：MG / Total number of optimized iterations
```

`scripts/bench.ps1` 实现了单配置的重复测量与 CSV 输出；交错对照由 `scripts/ab_run.ps1`
固化（E23）：配置文件为 JSON 数组 `{"tag", "env"}`，每 rep 按 round-robin 跑全部配置，
配置间清除 `HPCG_*` 环境变量防开关泄漏，汇总 min/median 与相对首配置 speedup，
`-SummaryOnly -Since <timestamp>` 可对已有 CSV 复核汇总。

## 已记录的数据

| 文件 | 内容 |
|---|---|
| `results/min5.csv` | rt=8，A/D 各 5 次交错 |
| `results/ab2x2.csv` | rt=12，2×2 对照，3 轮 |
| `results/bench.csv` | 早期单配置重复测量 |
| `results/bw_stream.csv` | E19 STREAM 四核实测带宽（1/24 线程） |
| `results/align_ab.csv` | E20 contig64 对齐消融（24 线程 + 单线程复核） |
| `results/simd_ab.csv` | E22 stencil vs stencil_avx 孤立微基准 |
| `results/simd_hpcg_ab.csv` | E23 HPCG 内 stencil vs stencil_avx 三轮交错 |
| `results/thread_percall.csv` | E24 线程扩展 per-call 口径（rt=2 固定，六档交错） |

## 微基准口径（E19–E24 增补）

- `bw_bench.cpp`：STREAM copy/scale/add/triad，每数组 256 MB ≫ L3；2 预热 + 10 reps，
  报 best（STREAM 惯例）与 median；checksum 打印防编译器消除循环
- `spmv_bench.cpp` 模式 ref/contig/contig64/stencil/stencil_avx；contig64 字节模型仍用
  逻辑字节保证可比，填充开销单独报 stderr；**所有模式过串行参考正确性门**
  （maxerr < 1e-8），E22 首版列偏移即被该门拦下
- 缓存驻留小矩阵（单次 < 0.1 ms）在 24 线程下被 OpenMP 并行区开销主导，
  布局类结论必须单线程复核（E20 教训）
- 矩阵复现：`scripts/fetch_matrices.py` 按 data-provenance.md 的 URL + SHA-256
  下载/校验/解压，校验不过不解压；`--verify-only` 用于核对本地快照

## 局限

- 笔记本无法锁定频率，只能靠 min-of-5 降低噪声。
- E-core 与 P-core 混合调度会引入额外方差；已在报告中注明，未做亲和性绑定。
- 未使用硬件性能计数器（Windows 下需额外驱动）；带宽自 E19 起为 STREAM 式实测
  （triad 33.0 GB/s），解析值仅作参照。
