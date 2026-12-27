# HPCG SpMV 优化资料仓库（计算机组成与体系结构课程项目 · 题目五 SpMV/CSR）

本仓库为课程项目资料仓库：实验日志、测法、数据出处、测量数据、报告与答辩 PPT。
代码仓库：`s3359344258-create/hpcg-spmv`（fork 上游 `hpcg-benchmark/hpcg` + 优化提交）。
上游 PR：hpcg-benchmark/hpcg#86（课程提交物，不期望合并）。

## 目录

```
experiment-log.md        实验与负结果记录（E1–E24，按时间）
measurement-protocol.md  测法：热漂移、轮数跳变、归一化、预热与重复次数
data-provenance.md       数据与代码出处、版本、SHA-256、许可
decisions.md             方案决策记录（D1–D10）
results/                 测量数据 CSV
report/                  报告 Word/PDF、答题框粘贴版、图（F4–F10）
ppt/                     答辩 PPT（pptx 导出件 + 在线稿链接）
```

## 关键结果（104³，24 线程，交错测量）

| 配置 | 单次 SYMGS 调用 | 单次 SpMV 调用 | rating |
|---|---|---|---|
| 上游基线 | 30.6 ms | 4.35 ms | 1.775 |
| 连续存储 + slab 并行 GS + stencil SpMV | 8.4 ms | 1.82 ms | 4.64 |
| 同上 + 显式 AVX2（rt=2 三轮交错） | 8.11 ms | 1.58 ms | 5.14 |

SYMGS 3.7×、SpMV 2.4×（AVX2 再 +1.09×），整机 rating 约 2.6×（rt=15 口径）/
rt=2 口径中位 5.20；代价是预条件子略弱（迭代 +12%）。
墙钟受 HPCG 轮数跳变影响不能直接比，主指标为内核总时间/调用次数，见 `measurement-protocol.md`。

## 当前状态

上游构建、基线复现、内核优化、测法与数据登记、roofline 闭环、边界带快照与二维扫描、
fork/PR、带宽实测、对齐消融、向量化闭环、复现脚本、线程扩展重测、报告（Word 与排版 PDF）
与答辩 PPT：全部完成。

## 复现

```bat
cd ..\core
scripts\build_hpcg.bat base
scripts\build_hpcg.bat opt
powershell -ExecutionPolicy Bypass -File scripts\bench.ps1 -Exe build\xhpcg_opt.exe -Tag opt -Reps 5 -Rt 8 -EnvVars @{HPCG_SYMGS="slab"; HPCG_SLABS="24"}
:: 交错多配置 A/B：
powershell -ExecutionPolicy Bypass -File scripts\ab_run.ps1 -ConfigFile scripts\ab_simd.json -Rt 2 -Reps 3 -OutCsv ..\data\results\simd_hpcg_ab.csv
:: 矩阵下载 / SHA-256 校验：
python scripts\fetch_matrices.py --verify-only
:: 带宽实测与微基准：
scripts\build_bench.bat
build\bw_bench.exe --threads 1,24 --csv ..\data\results\bw_stream.csv
```

运行开关：

- `HPCG_SYMGS=ref|slab`：参考 SYMGS / 分块并行（默认 slab）
- `HPCG_SLABS=<n>`：块数，默认 24（与线程数解耦）
- `HPCG_SPMV=ref|contig|stencil|stencil_avx`：参考 / 仅连续布局 / 标量 stencil / 显式 AVX2 stencil（AVX2 编译下默认 stencil_avx）
- `HPCG_SNAPSHOT=bands|full`：边界带快照 / 全向量快照
- `HPCG_MG_TIME=1`：退出时打印各内核累计耗时与调用数