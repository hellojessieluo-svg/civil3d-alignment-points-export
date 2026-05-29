# Civil 3D Automation Sample 001: Alignment Station XY Export

使用 Dynamo for Civil 3D 构建路线桩号坐标导出流程，支持路线选择、桩号间距输入、中心线坐标提取与 CSV 输出。

Built a Dynamo for Civil 3D workflow to select an alignment, generate station points, extract XY coordinates, and export the result to CSV.

## Project Purpose

这个样例面向水利、市政、河道整治、道路及其他线性工程场景。典型需求是从 Civil 3D 路线对象中按固定桩号间距提取中心线坐标，用于校核、提资、后续建模或数据交付。

The goal is to reduce repetitive manual coordinate extraction from Civil 3D alignments and produce a clean tabular output for checking, handoff, or downstream modeling.

## Current Version

当前可运行版本：

```text
dyn/Alignment_Station_XY_Export-1.2.dyn
```

当前版本已实现：

- 自动读取当前 DWG 中的全部 `Alignment`。
- 弹出对话框，下拉选择一条导出路线。
- 在同一对话框中输入桩号间距。
- 自动生成桩号列表。
- 使用 Civil 3D/Dynamo 原生节点提取中心线点 `X/Y` 坐标。
- 使用 Python 整理二维表格数据。
- 弹出保存对话框，将结果导出为 `CSV`。

## Workflow

```text
Document.Current
-> Alignments
-> Python dialog: select alignment + input station interval
-> Dictionary outputs: alignment / stations / alignmentName
-> Alignment.CoordinateSystemByStationOffset
-> CoordinateSystem.Origin
-> Point.X / Point.Y
-> Python: build export table
-> Python: save CSV
```

界面分为 4 个区域：

1. `01_Select Alignment / 选择路线及间距`
2. `02_处理词典`
3. `03_Get XY Coordinates / 提取坐标`
4. `04_整理数据及输出CSV`

## Output

CSV 输出字段：

```text
Alignment, Station, X, Y, Offset
```

示例：

```text
Alignment,Station,X,Y,Offset
Z1,0,482661,4309403,0
Z1,50,482711,4309403,0
Z1,100,482761,4309402,0
```

## Files

```text
001-civil3d-alignment-points-excel/
|-- README.md
|-- dyn/
|   |-- Alignment_Station_XY_Export.dyn
|   |-- Alignment_Station_XY_Export-1.1.dyn
|   |-- Alignment_Station_XY_Export-1.2.dyn
|   |-- optimization.md
|   `-- VERSION_NOTES.md
|-- EXPORT/
|-- images/
|-- sample-data/
|   `-- alignment_points.csv
`-- 素材.dwg
```

关键文件：

- `dyn/Alignment_Station_XY_Export-1.2.dyn`：当前可运行 Dynamo 图。
- `dyn/VERSION_NOTES.md`：版本记录。
- `dyn/optimization.md`：复用性优化过程说明。
- `sample-data/alignment_points.csv`：示例输出数据。
- `素材.dwg`：当前测试用 DWG 文件。

## Verification Status

已确认：

- 已能读取当前 DWG 中的路线列表。
- 已能通过弹窗选择路线。
- 已能输入桩号间距并生成桩号列表。
- 已能提取路线中心点 `X/Y` 坐标。
- 已能导出 CSV，并用 Excel 打开检查结果。
- Dynamo 运行状态显示 `Run completed`。

仍需注意：

- 当前版本一次导出一条路线。
- 坐标系、单位和工程基准仍以当前 Civil 3D 图纸设置为准。
- 未扩展到多路线批量导出。
- 未加入复杂异常处理，例如无路线、错误间距、超范围桩号等。

## Portfolio Description

中文：

> 使用 Dynamo for Civil 3D 构建路线桩号坐标导出流程，支持从当前图纸读取路线、弹窗选择目标路线、输入桩号间距、提取中心线坐标，并将结果导出为 CSV。

English:

> Built a Dynamo for Civil 3D workflow to select an alignment from the active drawing, generate station points by interval, extract centerline XY coordinates, and export the results to CSV.

## Suggested Screenshots

建议补充 3 张截图到 `images/` 文件夹：

1. Dynamo 全流程截图。
2. 路线选择与桩号间距输入弹窗截图。
3. CSV 输出结果截图。

## Next Small Improvement

下一步不要扩成大工具。推荐只做一个小改进：

> 将当前版本另存为 `Alignment_Station_XY_Export-1.3.dyn`，并把 3 张截图放入 `images/`，完成作品集展示闭环。
