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
| 内核级优化（SYMGS 并行 + 连续存储） | 完成，单次调用 3.7× |
| SpMV 定制内核（stencil 模式快路径） | 完成，单次调用 2.4×（E15） |
| 测法与数据 | 完成，见 `measurement-protocol.md`、`results/` |
| roofline 模型（含不同稀疏度） | 完成，E16 + F4 图（9 个 SuiteSparse 矩阵） |
| 边界带快照 + slab×规模调参 | 完成，E17 |
| fork + 上游 PR | 完成，hpcg-benchmark/hpcg#86（不期望合并） |
| 报告 / PPT | Word 稿待确认（确认后转 PDF）；PPT 11 页完成（在线稿 + ppt/ 导出件） |

## 关键结果（104³，24 线程，交错测量）

| 配置 | 单次 SYMGS 调用 | 单次 SpMV 调用 | rating |
|---|---|---|---|
| 上游基线 | 30.6 ms | 4.35 ms | 1.775 |
| 连续存储 + slab 并行 GS + stencil SpMV | 8.4 ms | 1.82 ms | 4.64 |

SYMGS 3.7×、SpMV 2.4×，整机 rating 约 2.6×；代价是预条件子略弱（迭代 +12%）。
墙钟时间受 HPCG 轮数跳变影响，不能直接比，详见 `measurement-protocol.md`。

## 目录

```
docs/
  experiment-log.md        实验与负结果记录（按时间）
  measurement-protocol.md  测法：热漂移、轮数跳变、归一化
  data-provenance.md       数据与代码出处、版本、许可
  decisions.md             方案决策记录（讨论记录）
  results/                 测量数据 CSV
  report/                  报告大纲与图（F4 roofline 等）
  ppt/                     答辩 PPT（在线稿链接 + pptx 导出件）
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
- `HPCG_SPMV=ref|contig|stencil`：参考 SpMV / 仅连续布局 / stencil 快路径（默认 stencil）
- `HPCG_MG_TIME=1`：退出时打印 SYMGS/SpMV/限制/延拓的累计耗时与调用数
