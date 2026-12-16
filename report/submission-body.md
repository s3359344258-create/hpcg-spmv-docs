# HPCG SpMV/SYMGS 优化 — 学习通答题框粘贴版（Markdown）

> 用法：本文件全文按顺序粘贴到答题框；【一】【二】两块表格直接粘；正文六节与课程模板一致；
> 图按文末清单把 png 依次贴到对应图注处（文件在 docs/report/figures/）。排版 PDF 为选交附件（课程模板生成）。
> 截止日期：2027-01-02 23:59。贡献由教师侧 AI 按三仓远端 commit/PR 历史校定，本框不填贡献。

【一】队员信息（最多 3 人）

| 角色 | 姓名 | 学号 |
|---|---|---|
| 组长 | 吴吉栋 | 2024141530135 |
| 组员1 | 无 | 无 |
| 组员2 | 无 | 无 |

【二】仓库信息（全部 public）

| 仓库 | URL |
|---|---|
| 课程指定上游仓库 | https://github.com/hpcg-benchmark/hpcg |
| 小组代码仓库（core） | https://github.com/s3359344258-create/hpcg-spmv |
| 小组资料仓库（docs） | https://github.com/s3359344258-create/hpcg-spmv-docs |
| 上游 PR（选填，不加分） | https://github.com/hpcg-benchmark/hpcg/pull/86 |

## 一、背景与选题

HPCG 度量访存受限稀疏迭代求解器的真实表现：共轭梯度（CG）外循环加多重网格（MG）预条件子，核心内核为稀疏矩阵向量乘（SpMV）与对称 Gauss-Seidel 平滑（SYMGS）。与 HPL 的计算受限画像不同，HPCG 的成绩由内存带宽与访存延迟决定，对应结构力学刚度阵、CFD 非结构网格、图矩阵等真实负载。

选题理由：题目卡 SpMV/CSR 直接考察 CSR 布局、向量化、多线程与带宽/Roofline 建模，与课程模型对照紧密；单台 24 线程笔记本即可完成测量、归因、复现的完整链条；上游 HPCG 3.1 为 BSD 许可，允许 fork 与向上游提交 PR。基线为上游默认实现（指针式行存储、串行 SYMGS、参考 SpMV），Windows/MSVC 构建，主测例 104³、24 线程。

范围界定：基础版 = 上游构建与基线复现、连续存储布局、SYMGS z 向 slab 并行、统一测法与数据出处登记；进阶版 = stencil 模式验证定制 SpMV 与显式 AVX2、块边界带快照、slab×规模二维扫描与厚度启发式、9 矩阵跨稀疏度与实测带宽 roofline 闭环、行对齐消融、线程扩展重测、上游 fork 与 PR。两版均全部完成（E1–E24）。

## 二、方法与系统结构

基线运行：scripts/build_hpcg.bat base|opt 生成 xhpcg_base.exe / xhpcg_opt.exe；hpcg.dat 给定规模与运行秒数；运行开关 HPCG_SYMGS、HPCG_SLABS、HPCG_SPMV、HPCG_SNAPSHOT、HPCG_MG_TIME 支持消融与 A/B（口径见第三节）。

优化 1 连续存储：把逐行独立分配合并为单一连续 CSR 块，消除每行 3 次指针表加载。优化 2 SYMGS 并行：z 向连续 slab，块内严格顺序、块间 block-Jacobi 耦合，每块只快照邻块 ±1 plane 边界带（拷贝量 −55…86%）。被否决方案：8 色奇偶着色（预条件子退化、INVALID）、两种波前并行（27 点同层依赖、访存打散更慢），记录保留于实验日志。

优化 3 SpMV 快路径：setup 期一次性验证内部行 27 点索引模式与非对角 −1；通过后内部行只读 x 的 3×3×3 邻域与活对角值（兼容 TestCG 临时放大对角 1e6 的窗口），矩阵流量每行 324 B 降为 8 B；验证失败自动退回连续布局通用路径，保证任意矩阵正确。优化 4 显式 AVX2：/Qvec-report:2 显示 MSVC 对热循环零自动向量化（E21），故内层手写 4 行/iter、27 个非对齐加载，活对角以 4 次标量加载 gather。

正确性与测量基础设施：微基准全部模式过串行参考门（相对误差 < 1e-8，E22 首版列偏移即被该门拦下）；端到端以 HPCG TestCG 的 VALID 判定为准；ab_run.ps1 多配置交错运行并在配置间清除环境变量防开关泄漏。

图 1 优化版系统结构与数据流（F10）← 贴 f10_structure.png

## 三、实验设置

软硬件环境：Intel Core i7-14650HX（8P+16E、24 线程）；单条 16 GB DDR5-5600（单通道，E19 经 Win32_PhysicalMemory 核实）；无独立加速卡；Windows 11 家庭中文版；MSVC 19.44.35207，base 编译 /O2 /openmp /EHsc /DNDEBUG /DHPCG_NO_MPI，opt 附加 /arch:AVX2 /DHPCG_CONTIGUOUS_ARRAYS。

输入与数据来源：主测例为 HPCG 生成 27 点 stencil（104³，1,124,864 行、29,791,000 nnz）；跨稀疏度用 9 个 SuiteSparse 矩阵（表 2），由 fetch_matrices.py 按固定 URL 下载并 SHA-256 校验后解压。上游 HPCG 3.1（2019-03-28，BSD 3-Clause，tarball SHA-256 登记在册）；SuiteSparse 按研究用途分发，各矩阵原始出处见其矩阵页；完整登记见资料仓 data-provenance.md。

表 2 SuiteSparse 矩阵集（SHA-256 与许可见 data-provenance.md）

| 矩阵 | 行数 | nnz | nnz/行 | 结构类型 |
|---|---|---|---|---|
| bcsstk14 | 1806 | 63454 | 35.1 | 结构力学刚度阵（带状块） |
| bcsstk16 | 4884 | 290378 | 59.5 | 结构力学刚度阵 |
| bcsstk17 | 10974 | 428650 | 39.1 | 结构力学刚度阵 |
| bcsstk18 | 11948 | 149090 | 12.5 | 结构力学刚度阵（稀疏） |
| lock1074 | 1074 | 51588 | 48.0 | 结构力学（Lockheed） |
| barth5 | 15606 | 107362 | 6.9 | CFD 非结构网格 |
| ca-CondMat | 23133 | 186936 | 8.1 | 科研合作网络（幂律） |
| web-Stanford | 281903 | 2312497 | 8.2 | Web 超链图（幂律、极不规则） |
| torso1 | 116158 | 8516500 | 73.3 | 边界元躯干模型（近稠密） |

测法与口径：笔记本同配置热漂移最大 2 倍，故一律交错 A/B + min/median-of-N（3–15 reps、冷却 5 s）；HPCG 墙钟随重复轮数跳变，主指标取 MGPROF 内核总时间/调用次数（与轮数无关），SYMGS 每次 CG 迭代 = 该值 × 8；微基准 2 次预热；线程扫描固定 rt=2。无法锁频、未用硬件性能计数器（Windows 需额外驱动）；带宽天花板为 STREAM 式实测（bw_bench，256 MB/数组、10 reps 取 best），不引用厂商标称。

## 四、结果与分析

以下对比均为交错测量中位数；加速比相对对应基线，口径见备注。先给数据表，再给图，最后分析原因。

表 1 结果数据表（104³、24 线程、交错中位数；加速比口径见备注）

| 配置 | 吞吐·延迟·耗时 | 相对基线加速比 | 备注 |
|---|---|---|---|
| 基线（未优化） | SYMGS 30.6 ms/调用；SpMV 4.35 ms/调用；rating 1.775 | 1.0× | 上游默认；rt=15 交错 |
| 优化 1 连续存储 + slab 并行 GS | SYMGS 8.4 ms/调用 | 3.6×（SYMGS） | 迭代 50→56/轮，按迭代归一化呈现 |
| 优化 2 + stencil SpMV 快路径 | SpMV 1.82 ms/调用；rating 4.64 | 2.4×（SpMV）；2.6×（rating） | E15；模式验证失败自动回退 |
| 优化 3 + 块边界带快照 | 拷贝量 −55…86%；8 块 SYMGS 约快 1–2% | 约 1.01–1.02× | 24 块端到端在热噪声内（E17） |
| 优化 4 + 显式 AVX2 | SpMV 1.58 ms/调用；rating 5.14（rt=2 中位 5.20） | 1.09×（SpMV，相对优化 2） | 三轮全正、全 VALID（E23/E24） |

表 3 跨稀疏度：连续布局相对参考内核（24 线程、7 reps 中位，roofline2.csv）

| 矩阵 | nnz/行 | contig/ref（24 线程中位） | 复核与归因 |
|---|---|---|---|
| bcsstk14 | 35.1 | 1.06× | — |
| bcsstk16 | 59.5 | 1.34× | — |
| bcsstk17 | 39.1 | 0.52× | 单线程 1.23×；24 线程为并行开销伪影（E20） |
| bcsstk18 | 12.5 | 1.41× | — |
| lock1074 | 48.0 | 1.25× | — |
| barth5 | 6.9 | 0.87× | 缓存驻留 + 不规则 |
| ca-CondMat | 8.1 | 1.26× | 单线程持平（E20） |
| web-Stanford | 8.2 | 1.56× | DRAM 驻留、极不规则 |
| torso1 | 73.3 | 1.12× | 近稠密 |

图 2 SYMGS 单次调用时间：上游 30.6 ms 对优化 8.4 ms（F5）← 贴 f5_per_call.png
图 3 SpMV 三模式单次调用时间（F8，E15 交错中位）← 贴 f8_spmv_ab.png
图 4 显式 AVX2 消融：孤立微基准 1.30×、HPCG 内 1.09×（F9，E22/E23）← 贴 f9_simd_ab.png
图 5 线程扩展 per-call 口径：SpMV 1→24 为 2.77×，8 线程后 plateau（F7，E24）← 贴 f7_threads.png
图 6 实测带宽天花板 roofline：triad 33.0 GB/s，单通道解析 44.8 GB/s 作参照（F4，E19）← 贴 f4_roofline.png

归因：优化 1 消除指针表与逐行分配开销，并把串行 GS 变为块间并行（代价是预条件子略弱、迭代 +12%，按迭代归一化诚实呈现）；优化 2 把矩阵流量降一个数量级，收益依赖 setup 期模式验证；优化 3 的流量削减结构确定但端到端收益小（≤2%），24 块在热噪声内不夸大；优化 4 收益来自指令吞吐——孤立上下文标量 stencil 仅 26.9 GB/s、未带宽饱和（实测天花板 33.0），AVX2 把有效带宽推到天花板后饱和。

上下文依赖：同一内核孤立微基准 stencil 15.4×、AVX2 1.30×，进入 HPCG 后仅 2.4× 与 1.09×——HPCG 内 x 刚被 SYMGS 写冷、且与 MG 其他内核争抢带宽。测量必须贴近真实调用上下文，孤立微基准数字不外推到端到端。

负结果与证伪：E16“缓存驻留矩阵 contig 更慢”在单线程不成立（bcsstk17 1.23×、ca-CondMat 持平），24 线程微秒级数字被 OpenMP 并行区开销主导（同配置复测符号翻转）；E20 的 64B 行对齐消融证伪行对齐假设——短行对齐后每行独占缓存线、浪费行容量（web-Stanford 慢 2.6×），故保留不填充 contig。两条纠正均写入实验日志与决策记录。

Roofline 对照：实测 triad 天花板 33.0 GB/s；优化后 SYMGS 有效带宽约为天花板三分之一（基线约一成），间接寻址延迟仍是主要瓶颈；SpMV 线程扩展 8 线程后 plateau（8→24 仅 1.12×），与带宽饱和互证。图中缓存驻留点位于带宽线上方系逻辑字节模型命中 L3 所致，已注明。

## 五、结论

结论：SYMGS 单次调用 3.7×、SpMV 2.4×、显式 AVX2 再 +1.09×；整机 rating 1.775 → 4.64（rt=15 口径），rt=2 三轮交错中位 5.20。全部收益可追溯到 results/*.csv 与实验日志 E 编号；负结果与证伪如实记录。

不足与下一步：无法锁频、未用硬件性能计数器；单通道带宽天花板限制 SpMV 进一步收益；预条件子弱化使迭代 +12%。下一步可试对角连续化、线程亲和性绑定；其余内核的显式 SIMD 预计受带宽限制收益有限。

未达成项与原因：上游 PR 合并（+10% 加分）放弃——PR 为课程提交物，上游评审周期不可控；硬件性能计数器需 Windows 额外驱动，未用。进阶版其余目标全部完成。

## 六、AI 使用说明

代码：优化内核（slab 并行 GS、stencil 验证快路径、显式 AVX2 内层）与测量/复现脚本（bench.ps1、ab_run.ps1、spmv_bench.cpp、bw_bench.cpp、fetch_matrices.py）由 AI 辅助起草。验证：每个 commit 人工 review；微基准全模式过串行参考正确性门（相对误差 < 1e-8）；端到端以 TestCG VALID 为准；收益一律以交错 A/B + min/median-of-N 实测确认。被否决方案保留 INVALID/FAILED 记录。

资料与数据：SuiteSparse 矩阵按固定 URL 下载并 SHA-256 校验（与 data-provenance.md 一致）；带宽天花板为本机 STREAM 式实测（E19），不引用厂商标称；上游版本、tarball SHA-256、BSD 3-Clause 许可均登记在册。

文档：报告与答辩 PPT 初稿由 AI 生成，全部数字与口径经人工核对，可追溯到 results/*.csv 与实验日志 E 编号；负结果与证伪（E20、E16 纠正）如实写入，不掩盖。

调试：AI 辅助定位 TestCG 临时放大对角 1e6 致验证失败、AVX2 基址列偏移、脚本变量与参数同名冲突等问题；修复后均以重测确认。

边界：AI 不代替测量与判定；任何收益声明必须有对应 CSV 与 VALID 记录支撑。

---

贴图清单（顺序）：f10_structure.png、f5_per_call.png、f8_spmv_ab.png、f9_simd_ab.png、f7_threads.png、f4_roofline.png（均在 docs/report/figures/）。