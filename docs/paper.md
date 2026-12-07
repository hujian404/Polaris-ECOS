# 配套论文

题目：**基于开源 ECOS 工具链的开源脑启发处理器全流程设计与验证**。

作者：胡健，中国科学院计算技术研究所；课程指导老师：沈海华，中国科学院大学计算机科学与技术学院。

课程背景：本工作是中国科学院大学计算机技术专业硕士专业研讨课《集成电路设计与验证》（2026 年秋季，沈海华老师）的课程大作业。课程得到 ECOS 开源 EDA 研究团队支持，谨致谢意。英文说明为 *UCAS MEng Computer Technology seminar course materials: Integrated Circuit Design and Verification*。完整课程标识及支持关系见 [仓库首页](../README.md#课程背景与致谢)。

论文围绕综合控制语义与高扇出驱动、密度/拥塞与物理可布线性、两缓冲器ECO和十三角时序复查展开，并分别讨论未闭合SRAM扩展。本文仓库提供对应源码、流程配置和结果数据，两个处理器上游必须同时引用：

1. https://github.com/ByeBeihai/Polaris
2. https://gitee.com/OpenBPU/OpenBPU2

main冻结通过范围，sram-ip记录尚未闭合的存储与CTS工作。课程 LaTeX 源工程保存在本地备份；最终 PDF 已随仓库归档。本页及公开结果摘要可用于理解论文与代码的对应关系。

最终文稿已归档：[课程实验报告（PDF）](../report/课程实验报告.pdf)。第三方参考图作为带出处的报告引用材料保留，不另行分发独立素材，也不重新许可。SRAM 最终阶段记录以 `sram-ip` 分支的流程完成记录为准，包含已完成的 CTS 与合法化。
