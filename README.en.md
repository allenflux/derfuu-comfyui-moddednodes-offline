# Derfuu ModdedNodes

[简体中文](README.md) · English

## About

Read and scale image, latent, and conditioning dimensions directly in the graph. Reuse the calculated values across multiple nodes.

**Features**

- Image and latent dimension lookup
- Resizing by scale factor or target side length
- Local scaling within a selected region

<details>
<summary>Supported options for common parameters</summary>

- [Image scale by ratio](docs-en/ports-03.md#node-23) · `upscale_method`  
  `nearest-exact` · `bilinear` · `bicubic` · `bislerp` · `area` · `lanczos`
- [Image scale by ratio](docs-en/ports-03.md#node-23) · `crop`  
  `disabled` · `center`

</details>

<a name="catalog"></a>

[Browse all 31 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Scale an image and read its dimensions</summary>

1. Read the original image dimensions.
2. Set a scale factor.
3. Resize the image proportionally.
4. Pass the new dimensions downstream.

Nodes · [Get image size](docs-en/ports-01.md#node-2) · [Image scale by ratio](docs-en/ports-03.md#node-23)

![Scale an image and read its dimensions (Chinese diagram)](docs-cn/art/workflow.svg)

![Get image size wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Enlarge without cropping</summary>

Bilinear interpolation enlarges a `96 × 64` image by a factor of `1.5` with cropping disabled.

Example node · [Image scale by ratio](docs-en/ports-03.md#node-23)

![Enlarge without cropping](docs-cn/art/node-023.svg)

</details>

## ComfyUI workflow

[Enlarge without cropping · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/171-df-image-scale.json)

The preview should measure `144 × 96` pixels.

[Compare literal and regex replacements · JSON](nodes_info_workflows/string_functions_info.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install derfuu-comfyui-moddednodes-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Image scale by ratio`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
