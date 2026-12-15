# LivePortraitKJ

简体中文 · [English](README.en.md)

## 简介

用驱动素材中的表情和头部运动制作动态人像。

**主要功能**

- 多人画面可按排序和索引选择人脸
- 可调整相对运动模式、动作幅度和驱动平滑度
- 合成节点同时返回完整画面与遮罩

<details>
<summary>常用参数的可选值</summary>

- [LivePortrait Process](docs-cn/ports-01.md#node-8) · `mismatch_method`  
  `constant` · `cycle` · `mirror` · `cut`
- [LivePortrait Process](docs-cn/ports-01.md#node-8) · `relative_motion_mode`  
  `relative` · `source_video_smoothed` · `relative_rotation_only` · `single_frame` · `off`

</details>

<a name="catalog"></a>

[查看全部 9 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>用视频驱动人像表情</summary>

用一段视频驱动静态人像的表情和头部动作。先确认检测框覆盖整张脸，再调整动作映射，最后将生成的人脸合成回原画面。

相关节点　[LivePortrait Load InsightFaceCropper](docs-cn/ports-01.md#node-6) · [LivePortrait Cropper](docs-cn/ports-01.md#node-3) · [LivePortrait Process](docs-cn/ports-01.md#node-8) · [LivePortrait Composite](docs-cn/ports-01.md#node-2)

![用视频驱动人像表情](docs-cn/art/workflow.svg)

![LivePortrait Load InsightFaceCropper 接线图](docs-cn/art/node-006.svg)

</details>

<details>
<summary>绘制独立的人脸关键点</summary>

在裁剪区域标出三个关键点，将 `draw_lines` 设为 `false` 以隐藏连线。

示例节点　[LivePortrait KeypointsToImage](docs-cn/ports-01.md#node-4)

![绘制独立的人脸关键点](docs-cn/art/node-004.svg)

</details>

## ComfyUI 工作流

[绘制独立的人脸关键点 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/059-liveportrait-keypoints.json)

预览图尺寸应为 `64 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-liveportraitkj-offline@1.1.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `LivePortrait Process`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-liveportraitkj-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-LivePortraitKJ](https://github.com/kijai/ComfyUI-LivePortraitKJ) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`8` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `2` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
