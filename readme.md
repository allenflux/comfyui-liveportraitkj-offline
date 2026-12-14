# LivePortraitKJ

用驱动素材中的表情和头部运动制作动态人像。先检测并裁剪人脸，再调整动作映射，最后把生成的人脸合成回原画面。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/059-liveportrait-keypoints.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["准备人像和驱动视频"] --> B["检测并裁剪人脸"] --> C["将驱动表情映射到人像"] --> D["合成回原始画面"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.1.5**　·　**9** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-liveportraitkj-offline@1.1.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **(Down)Load LivePortraitModels**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [(Down)Load LivePortraitModels](docs-cn/ports-01.md#node-1) | `DownloadAndLoadLivePortraitModels` | 0 / 2 | `LIVEPORTRAITPIPE` |
| [LivePortrait Composite](docs-cn/ports-01.md#node-2) | `LivePortraitComposite` | 3 / 1 | `IMAGE` · `MASK` |
| [LivePortrait Cropper](docs-cn/ports-01.md#node-3) | `LivePortraitCropper` | 10 / 0 | `IMAGE` · `CROPINFO` |
| [LivePortrait KeypointsToImage](docs-cn/ports-01.md#node-4) | `KeypointsToImage` | 2 / 0 | `IMAGE` |
| [LivePortrait Load FaceAlignmentCropper](docs-cn/ports-01.md#node-5) | `LivePortraitLoadFaceAlignmentCropper` | 5 / 0 | `LPCROPPER` |
| [LivePortrait Load InsightFaceCropper](docs-cn/ports-01.md#node-6) | `LivePortraitLoadCropper` | 2 / 1 | `LPCROPPER` |
| [LivePortrait Load MediaPipeCropper](docs-cn/ports-01.md#node-7) | `LivePortraitLoadMediaPipeCropper` | 2 / 0 | `LPCROPPER` |
| [LivePortrait Process](docs-cn/ports-01.md#node-8) | `LivePortraitProcess` | 11 / 3 | `IMAGE` · `LP_OUT` |
| [LivePortrait Retargeting](docs-cn/ports-01.md#node-9) | `LivePortraitRetargeting` | 5 / 0 | `RETARGETINGINFO` |

<a name="original"></a>

## 原版说明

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
