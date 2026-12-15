# Derfuu ModdedNodes · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [String Concatenate](#node-11) | `DF_String_Concatenate` | 3 / 0 | `STRING` |
| [String Replace](#node-12) | `DF_String_Replace` | 4 / 0 | `STRING` |
| [Divide](#node-13) | `DF_Divide` | 2 / 0 | `FLOAT` |
| [Multiply](#node-14) | `DF_Multiply` | 2 / 0 | `FLOAT` |
| [Power](#node-15) | `DF_Power` | 2 / 0 | `FLOAT` |
| [Square root](#node-16) | `DF_Square_root` | 1 / 0 | `FLOAT` |
| [Subtract](#node-17) | `DF_Subtract` | 2 / 0 | `FLOAT` |
| [Sum](#node-18) | `DF_Sum` | 2 / 0 | `FLOAT` |
| [Cosines](#node-19) | `DF_Cosines` | 3 / 0 | `FLOAT` |
| [Sinus](#node-20) | `DF_Sinus` | 3 / 0 | `FLOAT` |

<a name="node-11"></a>

### String Concatenate

Workflow ID `DF_String_Concatenate` · Menu `Derfuu_Nodes/Functions/String Operations`

![String Concatenate · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Prepend` | `STRING` | Text |
| Required | `Append` | `STRING` | Text |
| Required | `Delimiter` | `STRING` | Text |
| Output 1 | `TEXT` | `STRING` | Text |

<a name="node-12"></a>

### String Replace

Workflow ID `DF_String_Replace` · Menu `Derfuu_Nodes/Functions/String Operations`

![String Replace · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Text` | `STRING` | Text |
| Required | `Pattern` | `STRING` | Text |
| Required | `Replace_With` | `STRING` | Text |
| Required | `Mode` | `COMBO` | `Strict` / `RegEx` |
| Output 1 | `TEXT` | `STRING` | Text |

<a name="node-13"></a>

### Divide

Workflow ID `DF_Divide` · Menu `Derfuu_Nodes/Math`

![Divide · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Numerator` | `FLOAT` | Float |
| Required | `Denominator` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-14"></a>

### Multiply

Workflow ID `DF_Multiply` · Menu `Derfuu_Nodes/Math`

![Multiply · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value_A` | `FLOAT` | Float |
| Required | `Value_B` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-15"></a>

### Power

Workflow ID `DF_Power` · Menu `Derfuu_Nodes/Math`

![Power · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value` | `FLOAT` | Float |
| Required | `Exponent` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-16"></a>

### Square root

Workflow ID `DF_Square_root` · Menu `Derfuu_Nodes/Math`

![Square root · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |
| Output 2 | `FLOAT` | `FLOAT` | Float |

<a name="node-17"></a>

### Subtract

Workflow ID `DF_Subtract` · Menu `Derfuu_Nodes/Math`

![Subtract · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value_A` | `FLOAT` | Float |
| Required | `Value_B` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-18"></a>

### Sum

Workflow ID `DF_Sum` · Menu `Derfuu_Nodes/Math`

![Sum · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value_A` | `FLOAT` | Float |
| Required | `Value_B` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-19"></a>

### Cosines

Workflow ID `DF_Cosines` · Menu `Derfuu_Nodes/Math/Trigonometry`

![Cosines · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `FLOAT` | Float |
| Required | `type_` | `COMBO` | Dropdown |
| Required | `arcCos` | `COMBO` | Dropdown |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-20"></a>

### Sinus

Workflow ID `DF_Sinus` · Menu `Derfuu_Nodes/Math/Trigonometry`

![Sinus · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `FLOAT` | Float |
| Required | `type_` | `COMBO` | Dropdown |
| Required | `arcSin` | `COMBO` | Dropdown |
| Output 1 | `FLOAT` | `FLOAT` | Float |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
