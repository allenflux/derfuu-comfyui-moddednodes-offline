# Derfuu ModdedNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [To text (Debug)](#node-1) | `DF_To_text_(Debug)` | 1 / 0 | `*` · `STRING` |
| [Get image size](#node-2) | `DF_Get_image_size` | 1 / 0 | `INT` |
| [Get latent size](#node-3) | `DF_Get_latent_size` | 2 / 0 | `INT` |
| [Logic node](#node-4) | `DF_Logic_node` | 2 / 3 | `*` |
| [Random](#node-5) | `DF_Random` | 3 / 0 | `FLOAT` |
| [Absolute value](#node-6) | `DF_Absolute_value` | 2 / 0 | `FLOAT` |
| [Ceil](#node-7) | `DF_Ceil` | 1 / 0 | `INT` |
| [Floor](#node-8) | `DF_Floor` | 1 / 0 | `INT` |
| [Int to Float](#node-9) | `DF_Int_to_Float` | 1 / 0 | `FLOAT` |
| [Search In Text](#node-10) | `DF_Search_In_Text` | 4 / 0 | `BOOLEAN` · `INT` |

<a name="node-1"></a>

### To text (Debug)

工作流标识 `DF_To_text_(Debug)`　·　菜单 `Derfuu_Nodes/Debug`

![To text (Debug) · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ANY` | `*` | 通配类型 |
| 输出 1 | `SAME AS INPUT` | `*` | 通配类型 |
| 输出 2 | `STRING` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-2"></a>

### Get image size

工作流标识 `DF_Get_image_size`　·　菜单 `Derfuu_Nodes/Functions`

![Get image size · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `WIDTH` | `INT` | 整数 |
| 输出 2 | `HEIGHT` | `INT` | 整数 |

<a name="node-3"></a>

### Get latent size

工作流标识 `DF_Get_latent_size`　·　菜单 `Derfuu_Nodes/Functions`

![Get latent size · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `original` | `COMBO` | 下拉选项 |
| 输出 1 | `WIDTH` | `INT` | 整数 |
| 输出 2 | `HEIGHT` | `INT` | 整数 |

<a name="node-4"></a>

### Logic node

工作流标识 `DF_Logic_node`　·　菜单 `Derfuu_Nodes/Functions`

![Logic node · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Operation` | `COMBO` | 下拉选项 |
| 必填 | `CompareValue_A` | `*` | 通配类型 |
| 可选 | `CompareValue_B` | `*` | 通配类型 |
| 可选 | `OnTrue` | `*` | 通配类型 |
| 可选 | `OnFalse` | `*` | 通配类型 |
| 输出 1 | `*` | `*` | 通配类型 |

<a name="node-5"></a>

### Random

工作流标识 `DF_Random`　·　菜单 `Derfuu_Nodes/Functions`

![Random · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value_A` | `FLOAT` | 浮点数 |
| 必填 | `Value_B` | `FLOAT` | 浮点数 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-6"></a>

### Absolute value

工作流标识 `DF_Absolute_value`　·　菜单 `Derfuu_Nodes/Functions/Converters`

![Absolute value · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `FLOAT` | 浮点数 |
| 必填 | `negative_out` | `COMBO` | 下拉选项 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-7"></a>

### Ceil

工作流标识 `DF_Ceil`　·　菜单 `Derfuu_Nodes/Functions/Converters`

![Ceil · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-8"></a>

### Floor

工作流标识 `DF_Floor`　·　菜单 `Derfuu_Nodes/Functions/Converters`

![Floor · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-9"></a>

### Int to Float

工作流标识 `DF_Int_to_Float`　·　菜单 `Derfuu_Nodes/Functions/Converters`

![Int to Float · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `INT` | 整数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-10"></a>

### Search In Text

工作流标识 `DF_Search_In_Text`　·　菜单 `Derfuu_Nodes/Functions/String Operations`

![Search In Text · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Text` | `STRING` | 文本 |
| 必填 | `Pattern` | `STRING` | 文本 |
| 必填 | `ConsiderRegister` | `BOOLEAN` | 布尔值 |
| 必填 | `Mode` | `COMBO` | `Strict` / `RegEx` |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |
| 输出 2 | `OCCURRENCES` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
