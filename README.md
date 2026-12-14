# Derfuu ComfyUI ModdedNodes

把图像、潜空间和区域条件的尺寸计算放到画布上。可读取宽高、按比例缩放并转换数值类型，让多个节点共用同一组尺寸参数。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/171-df-image-scale.json)　·　[打包说明](PACKAGING.md)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["读取原始图像宽高"] --> B["设定缩放比例"] --> C["按比例调整图像"] --> D["读取新尺寸供后续使用"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**31** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install derfuu-comfyui-moddednodes-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **To text (Debug)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [To text (Debug)](docs-cn/ports-01.md#node-1) | `DF_To_text_(Debug)` | 1 / 0 | `*` · `STRING` |
| [Get image size](docs-cn/ports-01.md#node-2) | `DF_Get_image_size` | 1 / 0 | `INT` |
| [Get latent size](docs-cn/ports-01.md#node-3) | `DF_Get_latent_size` | 2 / 0 | `INT` |
| [Logic node](docs-cn/ports-01.md#node-4) | `DF_Logic_node` | 2 / 3 | `*` |
| [Random](docs-cn/ports-01.md#node-5) | `DF_Random` | 3 / 0 | `FLOAT` |
| [Absolute value](docs-cn/ports-01.md#node-6) | `DF_Absolute_value` | 2 / 0 | `FLOAT` |
| [Ceil](docs-cn/ports-01.md#node-7) | `DF_Ceil` | 1 / 0 | `INT` |
| [Floor](docs-cn/ports-01.md#node-8) | `DF_Floor` | 1 / 0 | `INT` |
| [Int to Float](docs-cn/ports-01.md#node-9) | `DF_Int_to_Float` | 1 / 0 | `FLOAT` |
| [Search In Text](docs-cn/ports-01.md#node-10) | `DF_Search_In_Text` | 4 / 0 | `BOOLEAN` · `INT` |
| [String Concatenate](docs-cn/ports-02.md#node-11) | `DF_String_Concatenate` | 3 / 0 | `STRING` |
| [String Replace](docs-cn/ports-02.md#node-12) | `DF_String_Replace` | 4 / 0 | `STRING` |
| [Divide](docs-cn/ports-02.md#node-13) | `DF_Divide` | 2 / 0 | `FLOAT` |
| [Multiply](docs-cn/ports-02.md#node-14) | `DF_Multiply` | 2 / 0 | `FLOAT` |
| [Power](docs-cn/ports-02.md#node-15) | `DF_Power` | 2 / 0 | `FLOAT` |
| [Square root](docs-cn/ports-02.md#node-16) | `DF_Square_root` | 1 / 0 | `FLOAT` |
| [Subtract](docs-cn/ports-02.md#node-17) | `DF_Subtract` | 2 / 0 | `FLOAT` |
| [Sum](docs-cn/ports-02.md#node-18) | `DF_Sum` | 2 / 0 | `FLOAT` |
| [Cosines](docs-cn/ports-02.md#node-19) | `DF_Cosines` | 3 / 0 | `FLOAT` |
| [Sinus](docs-cn/ports-02.md#node-20) | `DF_Sinus` | 3 / 0 | `FLOAT` |
| [Tangent](docs-cn/ports-03.md#node-21) | `DF_Tangent` | 3 / 0 | `FLOAT` |
| [Conditioning area scale by ratio](docs-cn/ports-03.md#node-22) | `DF_Conditioning_area_scale_by_ratio` | 3 / 0 | `CONDITIONING` |
| [Image scale by ratio](docs-cn/ports-03.md#node-23) | `DF_Image_scale_by_ratio` | 4 / 0 | `IMAGE` |
| [Image scale to side](docs-cn/ports-03.md#node-24) | `DF_Image_scale_to_side` | 5 / 0 | `IMAGE` |
| [Latent Scale by ratio](docs-cn/ports-03.md#node-25) | `DF_Latent_Scale_by_ratio` | 4 / 0 | `LATENT` |
| [Latent Scale to side](docs-cn/ports-03.md#node-26) | `DF_Latent_Scale_to_side` | 5 / 0 | `LATENT` |
| [DynamicPrompts Text Box](docs-cn/ports-03.md#node-27) | `DF_DynamicPrompts_Text_Box` | 1 / 0 | `STRING` |
| [Float](docs-cn/ports-03.md#node-28) | `DF_Float` | 1 / 0 | `FLOAT` |
| [Integer](docs-cn/ports-03.md#node-29) | `DF_Integer` | 1 / 0 | `INT` |
| [Text](docs-cn/ports-03.md#node-30) | `DF_Text` | 1 / 0 | `STRING` |
| [Text Box](docs-cn/ports-04.md#node-31) | `DF_Text_Box` | 1 / 0 | `STRING` |

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# derfuu-comfyui-moddednodes-offline

Offline-ready, memory-guarded repackaging of [Derfuu_ComfyUI_ModdedNodes](https://github.com/Derfuu/Derfuu_ComfyUI_ModdedNodes) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`4` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
