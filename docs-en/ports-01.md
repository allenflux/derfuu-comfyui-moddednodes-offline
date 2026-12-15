# Derfuu ModdedNodes · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `DF_To_text_(Debug)` · Menu `Derfuu_Nodes/Debug`

![To text (Debug) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ANY` | `*` | Wildcard |
| Output 1 | `SAME AS INPUT` | `*` | Wildcard |
| Output 2 | `STRING` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-2"></a>

### Get image size

Workflow ID `DF_Get_image_size` · Menu `Derfuu_Nodes/Functions`

![Get image size · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `WIDTH` | `INT` | Integer |
| Output 2 | `HEIGHT` | `INT` | Integer |

<a name="node-3"></a>

### Get latent size

Workflow ID `DF_Get_latent_size` · Menu `Derfuu_Nodes/Functions`

![Get latent size · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `original` | `COMBO` | Dropdown |
| Output 1 | `WIDTH` | `INT` | Integer |
| Output 2 | `HEIGHT` | `INT` | Integer |

<a name="node-4"></a>

### Logic node

Workflow ID `DF_Logic_node` · Menu `Derfuu_Nodes/Functions`

![Logic node · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Operation` | `COMBO` | Dropdown |
| Required | `CompareValue_A` | `*` | Wildcard |
| Optional | `CompareValue_B` | `*` | Wildcard |
| Optional | `OnTrue` | `*` | Wildcard |
| Optional | `OnFalse` | `*` | Wildcard |
| Output 1 | `*` | `*` | Wildcard |

<a name="node-5"></a>

### Random

Workflow ID `DF_Random` · Menu `Derfuu_Nodes/Functions`

![Random · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value_A` | `FLOAT` | Float |
| Required | `Value_B` | `FLOAT` | Float |
| Required | `seed` | `INT` | Integer |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-6"></a>

### Absolute value

Workflow ID `DF_Absolute_value` · Menu `Derfuu_Nodes/Functions/Converters`

![Absolute value · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value` | `FLOAT` | Float |
| Required | `negative_out` | `COMBO` | Dropdown |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-7"></a>

### Ceil

Workflow ID `DF_Ceil` · Menu `Derfuu_Nodes/Functions/Converters`

![Ceil · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value` | `FLOAT` | Float |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-8"></a>

### Floor

Workflow ID `DF_Floor` · Menu `Derfuu_Nodes/Functions/Converters`

![Floor · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value` | `FLOAT` | Float |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-9"></a>

### Int to Float

Workflow ID `DF_Int_to_Float` · Menu `Derfuu_Nodes/Functions/Converters`

![Int to Float · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value` | `INT` | Integer |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-10"></a>

### Search In Text

Workflow ID `DF_Search_In_Text` · Menu `Derfuu_Nodes/Functions/String Operations`

![Search In Text · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Text` | `STRING` | Text |
| Required | `Pattern` | `STRING` | Text |
| Required | `ConsiderRegister` | `BOOLEAN` | Boolean |
| Required | `Mode` | `COMBO` | `Strict` / `RegEx` |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |
| Output 2 | `OCCURRENCES` | `INT` | Integer |

[Node index](nodes.md) · [Next](ports-02.md)
