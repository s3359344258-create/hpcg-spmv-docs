# 最终提交答题框填写稿

对应教师《课程项目最终提交》（截止 2027-01-02 23:59）：答题框按模板逐段填写，
另交用课程模板排版的 PDF。本文件提供【一】【二】两块与报告正文第 6 节、
基础/进阶界定的可直接粘贴文本；正文六节重组与模板排版待模板套件到位后一次完成。

## 【一、队员信息】

题目编号与名称：#5 SpMV/CSR（HPCG SpMV/SYMGS 内核优化）（编号以课程题目清单为准）
组长：吴吉栋（2024141530135）
组员 1：无
组员 2：无
（单人队；贡献份额由教师侧 AI 按三仓库 commit/PR 历史校定，不自报。）

## 【二、仓库信息】（三仓库一律 public，已核实均为 public）

上游原始仓库（fork 来源）：https://github.com/hpcg-benchmark/hpcg
核心仓库（代码 + commit 历史）：https://github.com/s3359344258-create/hpcg-spmv
资料仓库（文档 / 资料 / 日志）：https://github.com/s3359344258-create/hpcg-spmv-docs
向上游 PR：https://github.com/hpcg-benchmark/hpcg/pull/86

说明：核心仓含上游导入 commit 与全部优化 commit；fork 分支 spmv-symgs-opt 以
format-patch/am 迁移并保留原始作者信息，现含 14 个优化提交（HEAD c0fd089，已推送）；
PR 为课程提交物，不期望合并（+10% 合并加分放弃）。

## 报告正文第 6 节「AI 使用说明」（可直接粘贴）

本项目在以下环节使用了 AI 助手，全部产出均经人工与自动化双重验证：

1. 代码：优化内核（z 向 slab 并行 GS、stencil 模式验证快路径、显式 AVX2 内层）与
   测量/复现脚本（bench.ps1、ab_run.ps1、spmv_bench.cpp、bw_bench.cpp、
   fetch_matrices.py）由 AI 辅助起草。验证方式：每个 commit 人工 review；
   微基准全部模式过串行参考正确性门（相对误差 < 1e-8，E22 首版列偏移即被该门拦下）；
   HPCG 端到端以 TestCG 的 VALID 判定为准；收益一律以交错 A/B + min/median-of-N
   实测确认，不采信未测量的推断。被否决方案（8 色着色、两种波前）保留 INVALID/FAILED 记录。
2. 资料与数据：SuiteSparse 矩阵由脚本按固定 URL 下载并 SHA-256 校验（与
   data-provenance.md 一致）；带宽天花板为本机 STREAM 式实测（E19），不引用厂商标称；
   上游代码版本、tarball SHA-256、BSD 3-Clause 许可均登记在册。
3. 文档：报告与答辩 PPT 初稿由 AI 生成，全部数字与口径经人工核对，可追溯到
   results/*.csv 与实验日志 E 编号；负结果与证伪（E20 行对齐假设、E16 负结果的
   伪影归因纠正）如实写入，不掩盖。
4. 调试：AI 辅助定位 TestCG 临时放大对角 1e6 导致验证失败、AVX2 基址列偏移、
   PowerShell 变量与参数同名冲突等问题；修复后均以重测确认。

边界：AI 不代替测量与判定；任何收益声明必须有对应 CSV 与 VALID 记录支撑。

## 基础版 / 进阶版范围界定（供正文第 1、5 节）

- 基础版：上游 Windows/MSVC 构建与基线复现（104³、24 线程、VALID）；连续存储布局；
  SYMGS z 向 slab 并行；统一测法（交错 + min/median + 按调用归一化）与数据出处登记。
- 进阶版：stencil 模式验证定制 SpMV 与显式 AVX2；块边界带快照；slab×规模二维扫描与
  厚度启发式；9 矩阵跨稀疏度 + 实测带宽 roofline 闭环；行对齐消融与证伪；
  线程扩展 per-call 重测；上游 fork 与 PR。
- 完成情况：基础与进阶全部完成（E1–E24）。未达成/放弃项：上游 PR 合并（+10%，
  不期望合并）；硬件性能计数器（Windows 需额外驱动，未用）；锁频（笔记本限制，
  以交错 + min-of-N 控制噪声）。

## 对照教师要求的当前状态

| 要求 | 状态 |
|---|---|
| 三仓库 public | 已核实均 public |
| commit 历史保留 | 本地完整；core/docs 各有未推送 commit，推送后远端才完整 |
| 上游 PR 链接 | PR #86（14 个优化提交，已推送） |
| 报告模板套件 | **缺**：课程资料「项目报告模板套件.zip」需下载放入 jizulab |
| 排版 PDF | 待模板 + 本人确认 Word 后生成 |
| 正文六节（含 AI 使用说明、结构图） | AI 说明与基础/进阶界定见本文件；结构图 F10 已绘；六节重组待模板 |
| 内容口径 | 报告需补 E19–E24（实测带宽、对齐证伪、AVX2、线程扩展） |
| PPT | 最终提交不要求（无答辩）；11 页成品留作备份 |