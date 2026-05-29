# Alignment_Station_XY_Export 复用性优化 / Reuse Optimization

## 1. 当前问题 / Current Limits

当前 `Alignment_Station_XY_Export.dyn` 已经可以作为最小演示，但复用性还比较弱。

The current `Alignment_Station_XY_Export.dyn` works as a minimum demo, but it is not reusable enough yet.

主要问题：

- 现在用的是 `Select Object`，一次只能手动选择一条路线。
- 不能自动提示当前 DWG 里有哪些路线。
- 不能一次选择多条路线进行导出。
- 输出表没有 `AlignmentName` 字段，多条路线合并导出后很难检查来源。
- Excel 路径里还保留旧的个人绝对路径，换项目后容易失效。
- Sheet 名当前是 `Shee1t`，建议改成 `Sheet1` 或 `AlignmentPoints`。
- 还没有处理空选择、步长错误、桩号范围异常等情况。

Main issues:

- It uses `Select Object`, so only one alignment can be picked manually.
- It does not show all alignments in the current DWG.
- It cannot export several selected alignments in one run.
- The output table does not include `AlignmentName`, so rows from different alignments are hard to check.
- The Excel path still contains an old personal absolute path.
- The sheet name is currently `Shee1t`; use `Sheet1` or `AlignmentPoints` instead.
- There is no validation for empty selection, invalid step, or station range issues.

## 2. 推荐目标 / Target Workflow

建议把图改成这个逻辑：

Recommended workflow:

```text
读取当前 DWG 里的全部路线
Read all alignments in the current DWG

-> 显示路线名称
-> show alignment names

-> 选择要导出的路线
-> choose which alignments to export

-> 对选中的路线生成桩号点
-> generate station points for selected alignments

-> 导出一张干净的表
-> export one clean table
```

推荐输出字段：

Recommended output columns:

```text
AlignmentName, Station, X, Y, Offset
```

## 3. 最推荐先做的 V1 / Recommended V1

不要一开始做复杂界面。先做最小可复用版本：

Do not start with a complex UI. Build the smallest reusable version first:

```text
全部路线
All alignments

-> 路线名称列表
-> alignment name list

-> Watch 显示
-> show in Watch

-> Code Block 输入要导出的路线名
-> selected names from Code Block

-> 过滤路线
-> filter alignments

-> 导出
-> export
```

Code Block 示例：

Code Block example:

```text
selectedNames = ["MainRoad", "BranchRoad"];
```

这个版本已经能解决你的真实需求：先知道图里有哪些路线，再选择导出哪些路线。

This version already solves the real need: see available alignments first, then choose which ones to export.

## 4. Dynamo 节点改造思路 / Dynamo Node Plan

### 4.1 读取全部路线 / Read All Alignments

先检查你的 Civil 3D Dynamo 版本里有没有类似节点：

First check whether your Civil 3D Dynamo version has a built-in node similar to:

```text
CivilDocument.Alignments
Document.Alignments
Alignment.ByName
```

如果没有稳定的现成节点，再用 Python 节点读取 Civil 3D API。

If there is no stable built-in node, use a Python node with the Civil 3D API.

### 4.2 显示路线名称 / Show Alignment Names

对 Alignment 列表取名称，然后接到 `Watch`。

Map each Alignment to its name and connect the name list to `Watch`.

预期结果：

Expected result:

```text
["MainRoad", "Ramp-A", "RiverCenterline"]
```

### 4.3 选择路线 / Select Alignments

V1 先用 Code Block：

For V1, use a Code Block:

```text
["MainRoad", "Ramp-A"];
```

然后用列表筛选，只保留名称在这个列表里的 Alignment。

Then filter the alignment list and keep only alignments whose names are in this selected list.

V2 可以用 Data-Shapes 做复选框：

For V2, use Data-Shapes for a checkbox UI:

```text
UI.MultipleInputForm++ with checkbox list
```

这样以后用 Dynamo Player 跑的时候，就可以直接勾选路线。

This gives a Dynamo Player style workflow: run the graph, tick alignments, export.

### 4.4 按路线生成桩号点 / Generate Points Per Alignment

当前逻辑是：

Current logic:

```text
start..end..step;
```

这个逻辑可以保留，但要应用到每条被选中的路线：

Keep this logic, but apply it to each selected alignment:

```text
alignment -> StartStation / EndStation -> station list
station list -> CoordinateSystemByStationOffset(offset = 0)
CoordinateSystem -> Origin -> X/Y
```

关键是保留每一行属于哪条路线。

The key is to preserve which alignment each row belongs to.

### 4.5 导出表格 / Export Table

在 `Data.ExportToExcel` 前，整理成二维表：

Before `Data.ExportToExcel`, build a rectangular table:

```text
[
  ["AlignmentName", "Station", "X", "Y", "Offset"],
  ["MainRoad", 0, 345678.123, 2789123.456, 0],
  ["MainRoad", 20, 345696.847, 2789130.215, 0],
  ["Ramp-A", 0, 345700.000, 2789200.000, 0]
]
```

作品集样例里，建议先导出到一个合并 Sheet，比每条路线一个 Sheet 更容易检查。

For a portfolio sample, one combined sheet is better than one sheet per alignment because it is easier to inspect.

## 5. 版本路线 / Version Path

### V1：实用复用版 / Practical Reusable Version

- 列出所有路线名称。
- 用 Code Block 选择目标路线名。
- 导出选中的路线。
- 输出表增加 `AlignmentName`。

English:

- List all alignment names.
- Select target names from a Code Block.
- Export selected alignments.
- Add `AlignmentName` to the output table.

### V2：更好的交互版 / Better Interaction Version

- 使用 Data-Shapes 做路线复选框。
- 用 Dynamo Player 输入 `step`、`offset` 和输出文件。

English:

- Use Data-Shapes for checkbox selection.
- Use Dynamo Player inputs for `step`, `offset`, and output file.

### V3：生产级版本 / Production Version

- 支持按图层、名称关键词或场地筛选。
- 支持每条路线单独覆盖起终点桩号。
- 支持 CSV 和 Excel 两种输出。
- 增加错误记录，说明哪些路线被跳过或失败。
- 自动生成文件名，例如 `alignment_points_yyyyMMdd_HHmm.xlsx`。

English:

- Filter by layer, name keyword, or site.
- Allow per-alignment station range override.
- Export both CSV and Excel.
- Add error rows for skipped or failed alignments.
- Auto-generate file names such as `alignment_points_yyyyMMdd_HHmm.xlsx`.

## 6. 下一步小产出 / Next Small Output

下一步只做这一件事：

Only do this next:

```text
让 Dynamo 列出当前 DWG 里的全部 Alignment 名称，并显示到 Watch。
Make Dynamo list all Alignment names in the current DWG and display them in Watch.
```

完成这个以后，再做“按名称过滤并导出”。

After this is verified, add selection by name and export.

## 7. 已确认节点 / Confirmed Node

你已经找到了关键节点：

You have found the key node:

```text
Alignments
```

它的输入是：

Input:

```text
document
```

它的输出是：

Output:

```text
Alignment[]
```

这说明当前 Dynamo 环境已经可以直接从 Civil 3D 文档读取全部路线，不需要先写 Python。

This means the current Dynamo environment can directly read all alignments from the Civil 3D document. Python is not needed for V1.

下一步节点链建议：

Recommended next node chain:

```text
Document.Current
-> Alignments
-> Alignment.Name
-> Watch
```

如果没有 `Alignment.Name` 节点，就尝试搜索：

If `Alignment.Name` is not available, try searching:

```text
Name
Object.Name
CivilObject.Name
```

目标不是马上导出，而是先在 `Watch` 里看到类似这样的列表：

The goal is not export yet. First, confirm a name list in `Watch`:

```text
["路线-1", "路线-2", "道路中心线A"]
```

看到这个列表后，再进入下一步：

After this list is visible, move to the next step:

```text
selectedNames = ["路线-1", "道路中心线A"];
```

然后按名称过滤路线，再接回现有的桩号坐标导出逻辑。

Then filter alignments by name and connect the filtered alignments back to the existing station-coordinate export logic.
