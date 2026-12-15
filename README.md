# RH UNO

简体中文 · [English](README.en.md)

## 简介

用 UNO 将一张或多张参考图中的主体放入文字描述的新场景。

**主要功能**

- 支持一张或多张主体参考图
- 画布宽高、引导强度和采样步数可分别调整
- 同时提供生成模型、文本编码器和 VAE 输出

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>将参考主体置入新场景</summary>

相关节点　[RunningHub UNO Loadmodel](#node-1) · [RunningHub UNO Sampler](#node-2)

![将参考主体置入新场景](docs-cn/art/workflow.svg)

![RunningHub UNO Loadmodel 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [RunningHub UNO Loadmodel](#node-1)。

先加载生成模型、文本编码器和编解码器，再接入一张或多张主体参考图。用文字描述新环境，在采样器中设置画幅和引导强度。

[将手办和水晶球合成到同一场景 · JSON](examples/uno_example_v2.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-rh-uno-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `RunningHub UNO Sampler`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>RunningHub UNO Loadmodel</summary>

工作流标识 `RunningHub_UNO_Loadmodel`　·　菜单 `Runninghub/UNO`

![RunningHub UNO Loadmodel · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_type` | `COMBO` | 下拉选项 |
| 输出 1 | `uno_model` | `UNO_MODEL` | — |
| 输出 2 | `uno_clip` | `UNO_CLIP` | — |
| 输出 3 | `uno_vae` | `UNO_VAE` | — |

</details>

<a name="node-2"></a>

<details>
<summary>RunningHub UNO Sampler</summary>

工作流标识 `RunningHub_UNO_Sampler`　·　菜单 `examples`

![RunningHub UNO Sampler · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `uno_model` | `UNO_MODEL` | — |
| 必填 | `uno_clip` | `UNO_CLIP` | — |
| 必填 | `uno_vae` | `UNO_VAE` | — |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 256 ～ 2048 |
| 必填 | `height` | `INT` | 256 ～ 2048 |
| 必填 | `guidance` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `num_steps` | `INT` | 1 ～ 100 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `pe` | `COMBO` | 下拉选项 |
| 可选 | `ref_images` | `IMAGE` | 图像批次 |
| 输出 1 | `image_out` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-rh-uno-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_RH_UNO](https://github.com/HM-RunningHub/ComfyUI_RH_UNO) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `12` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `1` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
