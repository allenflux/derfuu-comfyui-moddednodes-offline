# Derfuu ModdedNodes · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [Derfuu_Nodes/Debug](#group-1) (1)
- [Derfuu_Nodes/Functions](#group-2) (4)
- [Derfuu_Nodes/Functions/Converters](#group-3) (4)
- [Derfuu_Nodes/Functions/String Operations](#group-4) (3)
- [Derfuu_Nodes/Math](#group-5) (6)
- [Derfuu_Nodes/Math/Trigonometry](#group-6) (3)
- [Derfuu_Nodes/Modded nodes/Conditions](#group-7) (1)
- [Derfuu_Nodes/Modded nodes/Image](#group-8) (2)
- [Derfuu_Nodes/Modded nodes/Latent](#group-9) (2)
- [Derfuu_Nodes/Variables](#group-10) (5)

</details>

<a name="group-1"></a>

### Derfuu_Nodes/Debug

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [To text (Debug)](ports-01.md#node-1) | `DF_To_text_(Debug)` | 1 / 0 | `*` · `STRING` |

<a name="group-2"></a>

### Derfuu_Nodes/Functions

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Get image size](ports-01.md#node-2) | `DF_Get_image_size` | 1 / 0 | `INT` |
| [Get latent size](ports-01.md#node-3) | `DF_Get_latent_size` | 2 / 0 | `INT` |
| [Logic node](ports-01.md#node-4) | `DF_Logic_node` | 2 / 3 | `*` |
| [Random](ports-01.md#node-5) | `DF_Random` | 3 / 0 | `FLOAT` |

<a name="group-3"></a>

### Derfuu_Nodes/Functions/Converters

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Absolute value](ports-01.md#node-6) | `DF_Absolute_value` | 2 / 0 | `FLOAT` |
| [Ceil](ports-01.md#node-7) | `DF_Ceil` | 1 / 0 | `INT` |
| [Floor](ports-01.md#node-8) | `DF_Floor` | 1 / 0 | `INT` |
| [Int to Float](ports-01.md#node-9) | `DF_Int_to_Float` | 1 / 0 | `FLOAT` |

<a name="group-4"></a>

### Derfuu_Nodes/Functions/String Operations

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Search In Text](ports-01.md#node-10) | `DF_Search_In_Text` | 4 / 0 | `BOOLEAN` · `INT` |
| [String Concatenate](ports-02.md#node-11) | `DF_String_Concatenate` | 3 / 0 | `STRING` |
| [String Replace](ports-02.md#node-12) | `DF_String_Replace` | 4 / 0 | `STRING` |

<a name="group-5"></a>

### Derfuu_Nodes/Math

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Divide](ports-02.md#node-13) | `DF_Divide` | 2 / 0 | `FLOAT` |
| [Multiply](ports-02.md#node-14) | `DF_Multiply` | 2 / 0 | `FLOAT` |
| [Power](ports-02.md#node-15) | `DF_Power` | 2 / 0 | `FLOAT` |
| [Square root](ports-02.md#node-16) | `DF_Square_root` | 1 / 0 | `FLOAT` |
| [Subtract](ports-02.md#node-17) | `DF_Subtract` | 2 / 0 | `FLOAT` |
| [Sum](ports-02.md#node-18) | `DF_Sum` | 2 / 0 | `FLOAT` |

<a name="group-6"></a>

### Derfuu_Nodes/Math/Trigonometry

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Cosines](ports-02.md#node-19) | `DF_Cosines` | 3 / 0 | `FLOAT` |
| [Sinus](ports-02.md#node-20) | `DF_Sinus` | 3 / 0 | `FLOAT` |
| [Tangent](ports-03.md#node-21) | `DF_Tangent` | 3 / 0 | `FLOAT` |

<a name="group-7"></a>

### Derfuu_Nodes/Modded nodes/Conditions

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Conditioning area scale by ratio](ports-03.md#node-22) | `DF_Conditioning_area_scale_by_ratio` | 3 / 0 | `CONDITIONING` |

<a name="group-8"></a>

### Derfuu_Nodes/Modded nodes/Image

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Image scale by ratio](ports-03.md#node-23) | `DF_Image_scale_by_ratio` | 4 / 0 | `IMAGE` |
| [Image scale to side](ports-03.md#node-24) | `DF_Image_scale_to_side` | 5 / 0 | `IMAGE` |

<a name="group-9"></a>

### Derfuu_Nodes/Modded nodes/Latent

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Latent Scale by ratio](ports-03.md#node-25) | `DF_Latent_Scale_by_ratio` | 4 / 0 | `LATENT` |
| [Latent Scale to side](ports-03.md#node-26) | `DF_Latent_Scale_to_side` | 5 / 0 | `LATENT` |

<a name="group-10"></a>

### Derfuu_Nodes/Variables

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [DynamicPrompts Text Box](ports-03.md#node-27) | `DF_DynamicPrompts_Text_Box` | 1 / 0 | `STRING` |
| [Float](ports-03.md#node-28) | `DF_Float` | 1 / 0 | `FLOAT` |
| [Integer](ports-03.md#node-29) | `DF_Integer` | 1 / 0 | `INT` |
| [Text](ports-03.md#node-30) | `DF_Text` | 1 / 0 | `STRING` |
| [Text Box](ports-04.md#node-31) | `DF_Text_Box` | 1 / 0 | `STRING` |
