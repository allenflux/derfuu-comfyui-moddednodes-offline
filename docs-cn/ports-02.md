# Derfuu\_ComfyUI\_ModdedNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `DF_String_Concatenate`　·　菜单 `Derfuu_Nodes/Functions/String Operations`

```mermaid
flowchart LR
    N["String Concatenate"]
    A["Prepend · STRING<br/>Append · STRING<br/>Delimiter · STRING"] -->|必填| N
    N -->|输出| Z["TEXT · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Prepend` | `STRING` | 文本 |
| 必填 | `Append` | `STRING` | 文本 |
| 必填 | `Delimiter` | `STRING` | 文本 |
| 输出 1 | `TEXT` | `STRING` | 文本 |

<a name="node-12"></a>

### String Replace

工作流标识 `DF_String_Replace`　·　菜单 `Derfuu_Nodes/Functions/String Operations`

```mermaid
flowchart LR
    N["String Replace"]
    A["Text · STRING<br/>Pattern · STRING<br/>Replace_With · STRING<br/>Mode · COMBO"] -->|必填| N
    N -->|输出| Z["TEXT · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Text` | `STRING` | 文本 |
| 必填 | `Pattern` | `STRING` | 文本 |
| 必填 | `Replace_With` | `STRING` | 文本 |
| 必填 | `Mode` | `COMBO` | `Strict` / `RegEx` |
| 输出 1 | `TEXT` | `STRING` | 文本 |

<a name="node-13"></a>

### Divide

工作流标识 `DF_Divide`　·　菜单 `Derfuu_Nodes/Math`

```mermaid
flowchart LR
    N["Divide"]
    A["Numerator · FLOAT<br/>Denominator · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Numerator` | `FLOAT` | 浮点数 |
| 必填 | `Denominator` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-14"></a>

### Multiply

工作流标识 `DF_Multiply`　·　菜单 `Derfuu_Nodes/Math`

```mermaid
flowchart LR
    N["Multiply"]
    A["Value_A · FLOAT<br/>Value_B · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value_A` | `FLOAT` | 浮点数 |
| 必填 | `Value_B` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-15"></a>

### Power

工作流标识 `DF_Power`　·　菜单 `Derfuu_Nodes/Math`

```mermaid
flowchart LR
    N["Power"]
    A["Value · FLOAT<br/>Exponent · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `FLOAT` | 浮点数 |
| 必填 | `Exponent` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-16"></a>

### Square root

工作流标识 `DF_Square_root`　·　菜单 `Derfuu_Nodes/Math`

```mermaid
flowchart LR
    N["Square root"]
    A["Value · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-17"></a>

### Subtract

工作流标识 `DF_Subtract`　·　菜单 `Derfuu_Nodes/Math`

```mermaid
flowchart LR
    N["Subtract"]
    A["Value_A · FLOAT<br/>Value_B · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value_A` | `FLOAT` | 浮点数 |
| 必填 | `Value_B` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-18"></a>

### Sum

工作流标识 `DF_Sum`　·　菜单 `Derfuu_Nodes/Math`

```mermaid
flowchart LR
    N["Sum"]
    A["Value_A · FLOAT<br/>Value_B · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value_A` | `FLOAT` | 浮点数 |
| 必填 | `Value_B` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-19"></a>

### Cosines

工作流标识 `DF_Cosines`　·　菜单 `Derfuu_Nodes/Math/Trigonometry`

```mermaid
flowchart LR
    N["Cosines"]
    A["value · FLOAT<br/>type_ · COMBO<br/>arcCos · COMBO"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 必填 | `type_` | `COMBO` | 下拉选项 |
| 必填 | `arcCos` | `COMBO` | 下拉选项 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-20"></a>

### Sinus

工作流标识 `DF_Sinus`　·　菜单 `Derfuu_Nodes/Math/Trigonometry`

```mermaid
flowchart LR
    N["Sinus"]
    A["value · FLOAT<br/>type_ · COMBO<br/>arcSin · COMBO"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 必填 | `type_` | `COMBO` | 下拉选项 |
| 必填 | `arcSin` | `COMBO` | 下拉选项 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
