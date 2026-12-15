# RH UNO

[简体中文](README.md) · English

## About

Place subjects from one or more reference images into a new scene with UNO. Control framing and guidance strength in the sampler.

**Features**

- Condition on one or more subject references
- Set dimensions, guidance strength, and sampling steps independently
- Access the model, text encoder, and VAE through separate outputs

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Place a reference subject in a new setting</summary>

Nodes · [RunningHub UNO Loadmodel](#node-1) · [RunningHub UNO Sampler](#node-2)

![Place a reference subject in a new setting (Chinese diagram)](docs-cn/art/workflow.svg)

![RunningHub UNO Loadmodel wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [RunningHub UNO Loadmodel](#node-1).

1. Load the model and encoders.
2. Connect subject reference images.
3. Describe the scene and choose dimensions.
4. Sample the new subject image.

[Place a figurine inside a crystal ball · JSON](examples/uno_example_v2.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-rh-uno-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `RunningHub UNO Sampler`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>RunningHub UNO Loadmodel</summary>

Workflow ID `RunningHub_UNO_Loadmodel` · Menu `Runninghub/UNO`

![RunningHub UNO Loadmodel · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_type` | `COMBO` | Dropdown |
| Output 1 | `uno_model` | `UNO_MODEL` | — |
| Output 2 | `uno_clip` | `UNO_CLIP` | — |
| Output 3 | `uno_vae` | `UNO_VAE` | — |

</details>

<a name="node-2"></a>

<details>
<summary>RunningHub UNO Sampler</summary>

Workflow ID `RunningHub_UNO_Sampler` · Menu `examples`

![RunningHub UNO Sampler · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `uno_model` | `UNO_MODEL` | — |
| Required | `uno_clip` | `UNO_CLIP` | — |
| Required | `uno_vae` | `UNO_VAE` | — |
| Required | `prompt` | `STRING` | Text |
| Required | `width` | `INT` | 256 to 2048 |
| Required | `height` | `INT` | 256 to 2048 |
| Required | `guidance` | `FLOAT` | 0.0 to 10.0 |
| Required | `num_steps` | `INT` | 1 to 100 |
| Required | `seed` | `INT` | Integer |
| Required | `pe` | `COMBO` | Dropdown |
| Optional | `ref_images` | `IMAGE` | Image batch |
| Output 1 | `image_out` | `IMAGE` | Image batch |

This node can serve as a workflow output.

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
