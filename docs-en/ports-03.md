# Derfuu ModdedNodes · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `DF_Tangent` · Menu `Derfuu_Nodes/Math/Trigonometry`

![Tangent · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `FLOAT` | Float |
| Required | `type_` | `COMBO` | Dropdown |
| Required | `arcTan` | `COMBO` | Dropdown |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-22"></a>

### Conditioning area scale by ratio

Workflow ID `DF_Conditioning_area_scale_by_ratio` · Menu `Derfuu_Nodes/Modded nodes/Conditions`

![Conditioning area scale by ratio · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `modifier` | `FLOAT` | Float |
| Required | `strength_modifier` | `FLOAT` | Float |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-23"></a>

### Image scale by ratio

Workflow ID `DF_Image_scale_by_ratio` · Menu `Derfuu_Nodes/Modded nodes/Image`

![Image scale by ratio · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `upscale_by` | `FLOAT` | Float |
| Required | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `bicubic` / `bislerp` / `area` / `lanczos` |
| Required | `crop` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-24"></a>

### Image scale to side

Workflow ID `DF_Image_scale_to_side` · Menu `Derfuu_Nodes/Modded nodes/Image`

![Image scale to side · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `side_length` | `INT` | Integer |
| Required | `side` | `COMBO` | Dropdown |
| Required | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `bicubic` / `bislerp` / `area` / `lanczos` |
| Required | `crop` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-25"></a>

### Latent Scale by ratio

Workflow ID `DF_Latent_Scale_by_ratio` · Menu `Derfuu_Nodes/Modded nodes/Latent`

![Latent Scale by ratio · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `modifier` | `FLOAT` | Float |
| Required | `scale_method` | `COMBO` | Dropdown |
| Required | `crop` | `COMBO` | Dropdown |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-26"></a>

### Latent Scale to side

Workflow ID `DF_Latent_Scale_to_side` · Menu `Derfuu_Nodes/Modded nodes/Latent`

![Latent Scale to side · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `side_length` | `INT` | Integer |
| Required | `side` | `COMBO` | Dropdown |
| Required | `scale_method` | `COMBO` | Dropdown |
| Required | `crop` | `COMBO` | Dropdown |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-27"></a>

### DynamicPrompts Text Box

Workflow ID `DF_DynamicPrompts_Text_Box` · Menu `Derfuu_Nodes/Variables`

![DynamicPrompts Text Box · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Text` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-28"></a>

### Float

Workflow ID `DF_Float` · Menu `Derfuu_Nodes/Variables`

![Float · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-29"></a>

### Integer

Workflow ID `DF_Integer` · Menu `Derfuu_Nodes/Variables`

![Integer · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Value` | `FLOAT` | Float |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-30"></a>

### Text

Workflow ID `DF_Text` · Menu `Derfuu_Nodes/Variables`

![Text · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Text` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
