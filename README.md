# HPCG SpMV 单机优化（计算机组成与体系结构 · 期末项目）

在单机上对 HPCG 的稀疏矩阵向量乘（SpMV）与对称 Gauss-Seidel（SYMGS）做访存与并行优化，
并用 roofline / 有效带宽模型解释收益来源。

上游：HPCG 3.1（`hpcg-benchmark/hpcg`），BSD 三条款。
核心仓库：`../core`（fork 上游 + 优化提交）。

## 当前状态

| 项目 | 状态 |
|---|---|
| 上游构建（Windows / MSVC） | 完成 |
| 基线复现（104³，24 线程） | 完成，VALID |
| 内核级优化（SYMGS 并行 + 连续存储） | 完成，单次 CG 迭代 3.2× |
| 测法与数据 | 完成，见 `measurement-protocol.md`、`results/` |
| SpMV 向量化优化 | 未开始 |
| roofline 模型 | 未开始 |
| 报告 / PPT | 未开始 |

## 关键结果（104³，24 线程，min-of-5 交错测量）

| 配置 | 每次 CG 迭代的 MG 时间 | 每轮迭代数 |
|---|---|---|
| 上游基线（指针存储 + 参考 SYMGS） | 229.6 ms | 50 |
| 连续存储 + slab 并行 GS | 71.5 ms | 56 |

单次迭代 3.2×；代价是预条件子略弱（迭代 +12%）。墙钟时间受 HPCG 轮数跳变影响，不能直接比，
详见 `measurement-protocol.md`。

## 目录

```
docs/
  experiment-log.md        实验与负结果记录（按时间）
  measurement-protocol.md  测法：热漂移、轮数跳变、归一化
  data-provenance.md       数据与代码出处、版本、许可
  results/                 测量数据 CSV
```

## 复现

```bat
cd ..\core
scripts\build_hpcg.bat base
scripts\build_hpcg.bat opt
powershell -ExecutionPolicy Bypass -File scripts\bench.ps1 -Exe build\xhpcg_opt.exe -Tag opt -Reps 5 -Rt 8 -EnvVars @{HPCG_SYMGS="slab"; HPCG_SLABS="24"}
```

运行开关：

- `HPCG_SYMGS=ref|slab`：参考 SYMGS / 分块并行（默认 slab）
- `HPCG_SLABS=<n>`：块数，默认 24（与线程数解耦，保证可复现）
- `HPCG_MG_TIME=1`：退出时打印 SYMGS/SpMV/限制/延拓的累计耗时
