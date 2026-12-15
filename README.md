# Derfuu ModdedNodes

简体中文 · [English](README.en.md)

## 简介

把图像、潜空间和区域条件的尺寸计算放到画布上。

**主要功能**

- 读取图像和潜变量的宽高
- 按缩放倍数或目标边长调整尺寸
- 可单独缩放选定区域

<details>
<summary>常用参数的可选值</summary>

- [Image scale by ratio](docs-cn/ports-03.md#node-23) · `upscale_method`  
  `nearest-exact` · `bilinear` · `bicubic` · `bislerp` · `area` · `lanczos`
- [Image scale by ratio](docs-cn/ports-03.md#node-23) · `crop`  
  `disabled` · `center`

</details>

<a name="catalog"></a>

[查看全部 31 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按比例缩放并读取新尺寸</summary>

读取图像的原始宽高，按比例缩放后把新尺寸传给其他节点。图像、潜空间与区域条件可共用一组缩放参数，方便同步调整画幅。

相关节点　[Get image size](docs-cn/ports-01.md#node-2) · [Image scale by ratio](docs-cn/ports-03.md#node-23)

![按比例缩放并读取新尺寸](docs-cn/art/workflow.svg)

![Get image size 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>等比例放大图像</summary>

用双线性插值将 `96 × 64` 图像放大到原来的 `1.5` 倍，并关闭裁剪。

示例节点　[Image scale by ratio](docs-cn/ports-03.md#node-23)

![等比例放大图像](docs-cn/art/node-023.svg)

</details>

## ComfyUI 工作流

[等比例放大图像 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/171-df-image-scale.json)

预览图尺寸应为 `144 × 96` 像素。

[对比精确匹配和正则替换 · JSON](nodes_info_workflows/string_functions_info.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install derfuu-comfyui-moddednodes-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Image scale by ratio`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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
