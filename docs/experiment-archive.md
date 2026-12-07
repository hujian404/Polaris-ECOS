# 实验归档与服务器释放

课程实验已完成归档，计算服务器上的 ECOS 专用工程、运行中间产物、专用工具及临时文件不再保留。此次整理不重新运行实验。

- `main` 与 `v1.0.0-cacheless` 对应无 SRAM 主实验；原冻结标签不变。实现脚本、RTL、验证用例、流程配置和结果摘要保存在仓库。
- `sram-ip` 保存 SRAM IP 扩展的工程配置、修复与最终阶段记录：CTS、合法化完成；布线因外部时间限制停止，没有该配置的最终布线 GDS。详见该分支 `docs/sram-flow-completion.md`。
- [最终课程实验报告](../report/课程实验报告.pdf) 已随仓库归档。
- [PR #319](https://github.com/openecos-projects/ecc-tools/pull/319) 与 [PR #320](https://github.com/openecos-projects/ecc-tools/pull/320) 均已合并；技术内容见报告和相应分支的诊断文档。

大体积版图、寄生文件、完整阶段检查点和原始诊断记录保存在本地课程工程备份；商业/第三方 PDK、SRAM 库视图及工具安装包不随代码仓库重新分发。以下摘要用于核对已保留的关键本地产物：

| 产物 | 字节数 | SHA-256 |
|---|---:|---|
| `课程实验报告.pdf` | 6219697 | `52046bbcb866ff6f6c1dc06c27e117d72904265e848eba99f7422b98fea5a716` |
| `openbpu-setup-eco_Harden.gds` | 1847965596 | `b134cd278581d41b7029a6d89e191043277ac9aa0b8f44bc556b23828c4cb728` |
| `sram-physical-finish.tar` | 1163458560 | `b4ff6fedfadf0b675f15100bcdc7cce9759d03aa63f78b3f3498999dbfbcfd84` |

SRAM 最终阶段目录中的 50 个清单文件已逐一核对大小与 SHA-256。服务器清理不会改变已归档的实验结论。
