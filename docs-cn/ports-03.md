# Derfuu ModdedNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Tangent](#node-21) | `DF_Tangent` | 3 / 0 | `FLOAT` |
| [Conditioning area scale by ratio](#node-22) | `DF_Conditioning_area_scale_by_ratio` | 3 / 0 | `CONDITIONING` |
| [Image scale by ratio](#node-23) | `DF_Image_scale_by_ratio` | 4 / 0 | `IMAGE` |
| [Image scale to side](#node-24) | `DF_Image_scale_to_side` | 5 / 0 | `IMAGE` |
| [Latent Scale by ratio](#node-25) | `DF_Latent_Scale_by_ratio` | 4 / 0 | `LATENT` |
| [Latent Scale to side](#node-26) | `DF_Latent_Scale_to_side` | 5 / 0 | `LATENT` |
| [DynamicPrompts Text Box](#node-27) | `DF_DynamicPrompts_Text_Box` | 1 / 0 | `STRING` |
| [Float](#node-28) | `DF_Float` | 1 / 0 | `FLOAT` |
| [Integer](#node-29) | `DF_Integer` | 1 / 0 | `INT` |
| [Text](#node-30) | `DF_Text` | 1 / 0 | `STRING` |

<a name="node-21"></a>

### Tangent

工作流标识 `DF_Tangent`　·　菜单 `Derfuu_Nodes/Math/Trigonometry`

![Tangent · 接线图](art/node-021.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 必填 | `type_` | `COMBO` | 下拉选项 |
| 必填 | `arcTan` | `COMBO` | 下拉选项 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-22"></a>

### Conditioning area scale by ratio

工作流标识 `DF_Conditioning_area_scale_by_ratio`　·　菜单 `Derfuu_Nodes/Modded nodes/Conditions`

![Conditioning area scale by ratio · 接线图](art/node-022.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `modifier` | `FLOAT` | 浮点数 |
| 必填 | `strength_modifier` | `FLOAT` | 浮点数 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-23"></a>

### Image scale by ratio

工作流标识 `DF_Image_scale_by_ratio`　·　菜单 `Derfuu_Nodes/Modded nodes/Image`

![Image scale by ratio · 接线图](art/node-023.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `upscale_by` | `FLOAT` | 浮点数 |
| 必填 | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `bicubic` / `bislerp` / `area` / `lanczos` |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-24"></a>

### Image scale to side

工作流标识 `DF_Image_scale_to_side`　·　菜单 `Derfuu_Nodes/Modded nodes/Image`

![Image scale to side · 接线图](art/node-024.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `side_length` | `INT` | 整数 |
| 必填 | `side` | `COMBO` | 下拉选项 |
| 必填 | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `bicubic` / `bislerp` / `area` / `lanczos` |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-25"></a>

### Latent Scale by ratio

工作流标识 `DF_Latent_Scale_by_ratio`　·　菜单 `Derfuu_Nodes/Modded nodes/Latent`

![Latent Scale by ratio · 接线图](art/node-025.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `modifier` | `FLOAT` | 浮点数 |
| 必填 | `scale_method` | `COMBO` | 下拉选项 |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-26"></a>

### Latent Scale to side

工作流标识 `DF_Latent_Scale_to_side`　·　菜单 `Derfuu_Nodes/Modded nodes/Latent`

![Latent Scale to side · 接线图](art/node-026.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `side_length` | `INT` | 整数 |
| 必填 | `side` | `COMBO` | 下拉选项 |
| 必填 | `scale_method` | `COMBO` | 下拉选项 |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-27"></a>

### DynamicPrompts Text Box

工作流标识 `DF_DynamicPrompts_Text_Box`　·　菜单 `Derfuu_Nodes/Variables`

![DynamicPrompts Text Box · 接线图](art/node-027.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-28"></a>

### Float

工作流标识 `DF_Float`　·　菜单 `Derfuu_Nodes/Variables`

![Float · 接线图](art/node-028.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-29"></a>

### Integer

工作流标识 `DF_Integer`　·　菜单 `Derfuu_Nodes/Variables`

![Integer · 接线图](art/node-029.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-30"></a>

### Text

工作流标识 `DF_Text`　·　菜单 `Derfuu_Nodes/Variables`

![Text · 接线图](art/node-030.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
