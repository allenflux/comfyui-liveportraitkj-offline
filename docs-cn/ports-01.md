# ComfyUI-LivePortraitKJ · 接线图册

[返回节点索引](../readme.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [(Down)Load LivePortraitModels](#node-1) | `DownloadAndLoadLivePortraitModels` | 0 / 2 | `LIVEPORTRAITPIPE` |
| [LivePortrait Composite](#node-2) | `LivePortraitComposite` | 3 / 1 | `IMAGE` · `MASK` |
| [LivePortrait Cropper](#node-3) | `LivePortraitCropper` | 10 / 0 | `IMAGE` · `CROPINFO` |
| [LivePortrait KeypointsToImage](#node-4) | `KeypointsToImage` | 2 / 0 | `IMAGE` |
| [LivePortrait Load FaceAlignmentCropper](#node-5) | `LivePortraitLoadFaceAlignmentCropper` | 5 / 0 | `LPCROPPER` |
| [LivePortrait Load InsightFaceCropper](#node-6) | `LivePortraitLoadCropper` | 2 / 1 | `LPCROPPER` |
| [LivePortrait Load MediaPipeCropper](#node-7) | `LivePortraitLoadMediaPipeCropper` | 2 / 0 | `LPCROPPER` |
| [LivePortrait Process](#node-8) | `LivePortraitProcess` | 11 / 3 | `IMAGE` · `LP_OUT` |
| [LivePortrait Retargeting](#node-9) | `LivePortraitRetargeting` | 5 / 0 | `RETARGETINGINFO` |

<a name="node-1"></a>

### (Down)Load LivePortraitModels

工作流标识 `DownloadAndLoadLivePortraitModels`　·　菜单 `LivePortrait`

```mermaid
flowchart LR
    N["(Down)Load LivePortraitModels"]
    B["precision · COMBO<br/>mode · COMBO"] -->|可选| N
    N -->|输出| Z["live_portrait_pipe · LIVEPORTRAITPIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `precision` | `COMBO` | `fp16` / `fp32` / `auto` |
| 可选 | `mode` | `COMBO` | `human` / `animal` |
| 输出 1 | `live_portrait_pipe` | `LIVEPORTRAITPIPE` | — |

<a name="node-2"></a>

### LivePortrait Composite

工作流标识 `LivePortraitComposite`　·　菜单 `LivePortrait`

```mermaid
flowchart LR
    N["LivePortrait Composite"]
    A["source_image · IMAGE<br/>cropped_image · IMAGE<br/>liveportrait_out · LP_OUT"] -->|必填| N
    B["mask · MASK"] -->|可选| N
    N -->|输出| Z["full_images · IMAGE<br/>mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source_image` | `IMAGE` | 图像批次 |
| 必填 | `cropped_image` | `IMAGE` | 图像批次 |
| 必填 | `liveportrait_out` | `LP_OUT` | — |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `full_images` | `IMAGE` | 图像批次 |
| 输出 2 | `mask` | `MASK` | 遮罩 |

<a name="node-3"></a>

### LivePortrait Cropper

工作流标识 `LivePortraitCropper`　·　菜单 `LivePortrait`

```mermaid
flowchart LR
    N["LivePortrait Cropper"]
    A["pipeline · LIVEPORTRAITPIPE<br/>cropper · LPCROPPER<br/>source_image · IMAGE<br/>dsize · INT<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["cropped_image · IMAGE<br/>crop_info · CROPINFO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipeline` | `LIVEPORTRAITPIPE` | — |
| 必填 | `cropper` | `LPCROPPER` | — |
| 必填 | `source_image` | `IMAGE` | 图像批次 |
| 必填 | `dsize` | `INT` | 64 ～ 2048 |
| 必填 | `scale` | `FLOAT` | 1.0 ～ 4.0 |
| 必填 | `vx_ratio` | `FLOAT` | -1.0 ～ 1.0 |
| 必填 | `vy_ratio` | `FLOAT` | -1.0 ～ 1.0 |
| 必填 | `face_index` | `INT` | 0 ～ 100 |
| 必填 | `face_index_order` | `COMBO` | 下拉选项 |
| 必填 | `rotate` | `BOOLEAN` | 布尔值 |
| 输出 1 | `cropped_image` | `IMAGE` | 图像批次 |
| 输出 2 | `crop_info` | `CROPINFO` | — |

<a name="node-4"></a>

### LivePortrait KeypointsToImage

工作流标识 `KeypointsToImage`　·　菜单 `LivePortrait`

```mermaid
flowchart LR
    N["LivePortrait KeypointsToImage"]
    A["crop_info · CROPINFO<br/>draw_lines · BOOLEAN"] -->|必填| N
    N -->|输出| Z["keypoints_image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `crop_info` | `CROPINFO` | — |
| 必填 | `draw_lines` | `BOOLEAN` | 布尔值 |
| 输出 1 | `keypoints_image` | `IMAGE` | 图像批次 |

<a name="node-5"></a>

### LivePortrait Load FaceAlignmentCropper

工作流标识 `LivePortraitLoadFaceAlignmentCropper`　·　菜单 `LivePortrait`

```mermaid
flowchart LR
    N["LivePortrait Load FaceAlignmentCropper"]
    A["face_detector · COMBO<br/>landmarkrunner_device · COMBO<br/>face_detector_device · COMBO<br/>face_detector_dtype · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["cropper · LPCROPPER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `face_detector` | `COMBO` | 下拉选项 |
| 必填 | `landmarkrunner_device` | `COMBO` | 下拉选项 |
| 必填 | `face_detector_device` | `COMBO` | 下拉选项 |
| 必填 | `face_detector_dtype` | `COMBO` | 下拉选项 |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 输出 1 | `cropper` | `LPCROPPER` | — |

<a name="node-6"></a>

### LivePortrait Load InsightFaceCropper

工作流标识 `LivePortraitLoadCropper`　·　菜单 `LivePortrait`

```mermaid
flowchart LR
    N["LivePortrait Load InsightFaceCropper"]
    A["onnx_device · COMBO<br/>keep_model_loaded · BOOLEAN"] -->|必填| N
    B["detection_threshold · FLOAT"] -->|可选| N
    N -->|输出| Z["cropper · LPCROPPER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `onnx_device` | `COMBO` | 下拉选项 |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 可选 | `detection_threshold` | `FLOAT` | 0.05 ～ 1.0 |
| 输出 1 | `cropper` | `LPCROPPER` | — |

<a name="node-7"></a>

### LivePortrait Load MediaPipeCropper

工作流标识 `LivePortraitLoadMediaPipeCropper`　·　菜单 `LivePortrait`

```mermaid
flowchart LR
    N["LivePortrait Load MediaPipeCropper"]
    A["landmarkrunner_onnx_device · COMBO<br/>keep_model_loaded · BOOLEAN"] -->|必填| N
    N -->|输出| Z["cropper · LPCROPPER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `landmarkrunner_onnx_device` | `COMBO` | 下拉选项 |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 输出 1 | `cropper` | `LPCROPPER` | — |

<a name="node-8"></a>

### LivePortrait Process

工作流标识 `LivePortraitProcess`　·　菜单 `LivePortrait`

```mermaid
flowchart LR
    N["LivePortrait Process"]
    A["pipeline · LIVEPORTRAITPIPE<br/>crop_info · CROPINFO<br/>source_image · IMAGE<br/>driving_images · IMAGE<br/>另有 7 项"] -->|必填| N
    B["opt_retargeting_info · RETARGETINGINFO<br/>expression_friendly · BOOLEAN<br/>expression_friendly_multiplier · FLOAT"] -->|可选| N
    N -->|输出| Z["cropped_image · IMAGE<br/>output · LP_OUT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipeline` | `LIVEPORTRAITPIPE` | — |
| 必填 | `crop_info` | `CROPINFO` | — |
| 必填 | `source_image` | `IMAGE` | 图像批次 |
| 必填 | `driving_images` | `IMAGE` | 图像批次 |
| 必填 | `lip_zero` | `BOOLEAN` | 布尔值 |
| 必填 | `lip_zero_threshold` | `FLOAT` | 0.001 ～ 4.0 |
| 必填 | `stitching` | `BOOLEAN` | 布尔值 |
| 必填 | `delta_multiplier` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `mismatch_method` | `COMBO` | 下拉选项 |
| 必填 | `relative_motion_mode` | `COMBO` | 下拉选项 |
| 必填 | `driving_smooth_observation_variance` | `FLOAT` | 1e-11 ～ 0.01 |
| 可选 | `opt_retargeting_info` | `RETARGETINGINFO` | — |
| 可选 | `expression_friendly` | `BOOLEAN` | 布尔值 |
| 可选 | `expression_friendly_multiplier` | `FLOAT` | 0.01 ～ 100.0 |
| 输出 1 | `cropped_image` | `IMAGE` | 图像批次 |
| 输出 2 | `output` | `LP_OUT` | — |

<a name="node-9"></a>

### LivePortrait Retargeting

工作流标识 `LivePortraitRetargeting`　·　菜单 `LivePortrait`

```mermaid
flowchart LR
    N["LivePortrait Retargeting"]
    A["driving_crop_info · CROPINFO<br/>eye_retargeting · BOOLEAN<br/>eyes_retargeting_multiplier · FLOAT<br/>lip_retargeting · BOOLEAN<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["retargeting_info · RETARGETINGINFO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `driving_crop_info` | `CROPINFO` | — |
| 必填 | `eye_retargeting` | `BOOLEAN` | 布尔值 |
| 必填 | `eyes_retargeting_multiplier` | `FLOAT` | 0.01 ～ 10.0 |
| 必填 | `lip_retargeting` | `BOOLEAN` | 布尔值 |
| 必填 | `lip_retargeting_multiplier` | `FLOAT` | 0.01 ～ 10.0 |
| 输出 1 | `retargeting_info` | `RETARGETINGINFO` | — |

[返回节点索引](../readme.md#catalog)
