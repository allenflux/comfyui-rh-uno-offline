<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="RH UNO · 将参考图中的主体放入文字描述的新场景"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

用 UNO 将一张或多张参考图中的主体放入文字描述的新场景。先加载模型、文本编码器和 VAE，再通过采样器控制画幅与引导强度。

## 使用示例

![加载模型与编码组件 → 接入主体参考图 → 描述新场景并指定画幅 → 采样生成主体图像](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-rh-uno-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **RunningHub UNO Loadmodel**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [RunningHub UNO Loadmodel](#node-1) | `RunningHub_UNO_Loadmodel` | 1 / 0 | `UNO_MODEL` · `UNO_CLIP` · `UNO_VAE` |
| [RunningHub UNO Sampler](#node-2) | `RunningHub_UNO_Sampler` | 10 / 1 | `IMAGE` |

<a name="node-1"></a>

### RunningHub UNO Loadmodel

工作流标识 `RunningHub_UNO_Loadmodel`　·　菜单 `Runninghub/UNO`

![RunningHub UNO Loadmodel · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_type` | `COMBO` | 下拉选项 |
| 输出 1 | `uno_model` | `UNO_MODEL` | — |
| 输出 2 | `uno_clip` | `UNO_CLIP` | — |
| 输出 3 | `uno_vae` | `UNO_VAE` | — |

<a name="node-2"></a>

### RunningHub UNO Sampler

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
