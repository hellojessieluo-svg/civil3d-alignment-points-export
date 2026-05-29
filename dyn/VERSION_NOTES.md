# Dynamo Version Notes

## Alignment_Station_XY_Export-1.1.dyn

保存时间：2026-05-30

这一版先固定为可复用 V1.1，不继续扩功能。

已完成：

- 使用 `Document.Current -> Alignments` 读取当前 DWG 中的全部路线。
- 使用 `CivilObject.Name` 提取路线名称。
- 使用 `Watch` 显示当前图纸中的路线名称列表。
- 使用字符串输入路线名，例如 `"Z1"`。
- 使用 `==` 生成布尔筛选列表。
- 使用 `List.FilterByBoolMask` 筛选目标路线对象。
- 将筛选后的路线接回原有桩号坐标计算流程。
- 增加 Python 节点，将嵌套数据整理为 Excel 可写入的二维表。
- 输出字段包含 `AlignmentName / Station / X / Y / Offset`。
- `Data.ExportToExcel` 可写入指定 Excel 文件。

当前验证结果：

- 已成功导出 `Z1` 路线的桩号坐标到 Excel。
- Excel 中可见字段和数据行，说明核心流程已经跑通。

当前限制：

- 目前是单路线名称筛选，例如 `"Z1"`。
- 多路线选择还未做。
- 如果本次导出行数少于上次，旧 Excel 中多余行可能残留。
- 还没有把路线选择做成 Dynamo Player 复选框 UI。

下一步小目标：

> 把单路线输入 `"Z1"` 升级为多路线输入，例如 `["Z1", "辅助路线 - (5)"]`，并让 Python 节点支持多路线合并导出。

## V1.3 建议方向：CSV 输出

Excel 节点在当前阶段不是最稳选择：

- `Data.ExportToExcel` 输入多，画布容易臃肿。
- Excel 文件打开时可能写入失败。
- `overWrite = true` 可能不会清空旧的多余行。

因此 V1.3 建议改为：

```text
整理二维表
-> Python Write CSV
-> EXPORT/alignment_points.csv
```

优点：

- 每次直接覆盖原 CSV 文件。
- 不依赖 Excel 进程。
- Excel 可以直接打开 CSV。
- 对作品集和工程数据交付都足够清楚。

CSV 写入建议使用 `utf-8-sig` 编码，避免中文在 Excel 中乱码。
