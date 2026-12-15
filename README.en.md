# LivePortraitKJ

[简体中文](readme.md) · English

## About

Animate a portrait with expressions and head movements from a driving clip, then blend the animated face back into the source frame.

**Features**

- Select a face by sort order and index in group shots
- Tune relative motion, movement amplitude, and motion smoothing
- Retrieve full frames and the compositing mask together

<details>
<summary>Supported options for common parameters</summary>

- [LivePortrait Process](docs-en/ports-01.md#node-8) · `mismatch_method`  
  `constant` · `cycle` · `mirror` · `cut`
- [LivePortrait Process](docs-en/ports-01.md#node-8) · `relative_motion_mode`  
  `relative` · `source_video_smoothed` · `relative_rotation_only` · `single_frame` · `off`

</details>

<a name="catalog"></a>

[Browse all 9 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Animate a portrait from a driving clip</summary>

1. Choose a portrait and driving clip.
2. Detect and crop the face.
3. Transfer expressions to the portrait.
4. Composite into the original frame.

Nodes · [LivePortrait Load InsightFaceCropper](docs-en/ports-01.md#node-6) · [LivePortrait Cropper](docs-en/ports-01.md#node-3) · [LivePortrait Process](docs-en/ports-01.md#node-8) · [LivePortrait Composite](docs-en/ports-01.md#node-2)

![Animate a portrait from a driving clip (Chinese diagram)](docs-cn/art/workflow.svg)

![LivePortrait Load InsightFaceCropper wiring diagram](docs-cn/art/node-006.svg)

</details>

<details>
<summary>Plot individual landmarks</summary>

Plot three landmarks in the crop with `draw_lines` set to `false`.

Example node · [LivePortrait KeypointsToImage](docs-en/ports-01.md#node-4)

![Plot individual landmarks](docs-cn/art/node-004.svg)

</details>

## ComfyUI workflow

[Plot individual landmarks · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/059-liveportrait-keypoints.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-liveportraitkj-offline@1.1.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `LivePortrait Process`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](readme.md#original)
