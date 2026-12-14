# Derfuu\_ComfyUI\_ModdedNodes · 接线图册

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

```mermaid
flowchart LR
    N["Tangent"]
    A["value · FLOAT<br/>type_ · COMBO<br/>arcTan · COMBO"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 必填 | `type_` | `COMBO` | 下拉选项 |
| 必填 | `arcTan` | `COMBO` | 下拉选项 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-22"></a>

### Conditioning area scale by ratio

工作流标识 `DF_Conditioning_area_scale_by_ratio`　·　菜单 `Derfuu_Nodes/Modded nodes/Conditions`

```mermaid
flowchart LR
    N["Conditioning area scale by ratio"]
    A["conditioning · CONDITIONING<br/>modifier · FLOAT<br/>strength_modifier · FLOAT"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `modifier` | `FLOAT` | 浮点数 |
| 必填 | `strength_modifier` | `FLOAT` | 浮点数 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-23"></a>

### Image scale by ratio

工作流标识 `DF_Image_scale_by_ratio`　·　菜单 `Derfuu_Nodes/Modded nodes/Image`

```mermaid
flowchart LR
    N["Image scale by ratio"]
    A["image · IMAGE<br/>upscale_by · FLOAT<br/>upscale_method · COMBO<br/>crop · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Image scale to side"]
    A["image · IMAGE<br/>side_length · INT<br/>side · COMBO<br/>upscale_method · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Latent Scale by ratio"]
    A["latent · LATENT<br/>modifier · FLOAT<br/>scale_method · COMBO<br/>crop · COMBO"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Latent Scale to side"]
    A["latent · LATENT<br/>side_length · INT<br/>side · COMBO<br/>scale_method · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["DynamicPrompts Text Box"]
    A["Text · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-28"></a>

### Float

工作流标识 `DF_Float`　·　菜单 `Derfuu_Nodes/Variables`

```mermaid
flowchart LR
    N["Float"]
    A["Value · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-29"></a>

### Integer

工作流标识 `DF_Integer`　·　菜单 `Derfuu_Nodes/Variables`

```mermaid
flowchart LR
    N["Integer"]
    A["Value · FLOAT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Value` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-30"></a>

### Text

工作流标识 `DF_Text`　·　菜单 `Derfuu_Nodes/Variables`

```mermaid
flowchart LR
    N["Text"]
    A["Text · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
