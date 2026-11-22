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

`scripts/bench.ps1` 实现了单配置的重复测量与 CSV 输出；交错对照需在外部循环调用。

## 已记录的数据

| 文件 | 内容 |
|---|---|
| `results/min5.csv` | rt=8，A/D 各 5 次交错 |
| `results/ab2x2.csv` | rt=12，2×2 对照，3 轮 |
| `results/bench.csv` | 早期单配置重复测量 |

## 局限

- 笔记本无法锁定频率，只能靠 min-of-5 降低噪声。
- E-core 与 P-core 混合调度会引入额外方差；已在报告中注明，未做亲和性绑定。
- 未使用硬件性能计数器（Windows 下需额外驱动），带宽为解析计算而非实测。
