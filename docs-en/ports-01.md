# LivePortraitKJ · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `DownloadAndLoadLivePortraitModels` · Menu `LivePortrait`

![(Down)Load LivePortraitModels · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `precision` | `COMBO` | `fp16` / `fp32` / `auto` |
| Optional | `mode` | `COMBO` | `human` / `animal` |
| Output 1 | `live_portrait_pipe` | `LIVEPORTRAITPIPE` | — |

<a name="node-2"></a>

### LivePortrait Composite

Workflow ID `LivePortraitComposite` · Menu `LivePortrait`

![LivePortrait Composite · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `source_image` | `IMAGE` | Image batch |
| Required | `cropped_image` | `IMAGE` | Image batch |
| Required | `liveportrait_out` | `LP_OUT` | — |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `full_images` | `IMAGE` | Image batch |
| Output 2 | `mask` | `MASK` | Mask |

<a name="node-3"></a>

### LivePortrait Cropper

Workflow ID `LivePortraitCropper` · Menu `LivePortrait`

![LivePortrait Cropper · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipeline` | `LIVEPORTRAITPIPE` | — |
| Required | `cropper` | `LPCROPPER` | — |
| Required | `source_image` | `IMAGE` | Image batch |
| Required | `dsize` | `INT` | 64 to 2048 |
| Required | `scale` | `FLOAT` | 1.0 to 4.0 |
| Required | `vx_ratio` | `FLOAT` | -1.0 to 1.0 |
| Required | `vy_ratio` | `FLOAT` | -1.0 to 1.0 |
| Required | `face_index` | `INT` | 0 to 100 |
| Required | `face_index_order` | `COMBO` | Dropdown |
| Required | `rotate` | `BOOLEAN` | Boolean |
| Output 1 | `cropped_image` | `IMAGE` | Image batch |
| Output 2 | `crop_info` | `CROPINFO` | — |

<a name="node-4"></a>

### LivePortrait KeypointsToImage

Workflow ID `KeypointsToImage` · Menu `LivePortrait`

![LivePortrait KeypointsToImage · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `crop_info` | `CROPINFO` | — |
| Required | `draw_lines` | `BOOLEAN` | Boolean |
| Output 1 | `keypoints_image` | `IMAGE` | Image batch |

<a name="node-5"></a>

### LivePortrait Load FaceAlignmentCropper

Workflow ID `LivePortraitLoadFaceAlignmentCropper` · Menu `LivePortrait`

![LivePortrait Load FaceAlignmentCropper · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `face_detector` | `COMBO` | Dropdown |
| Required | `landmarkrunner_device` | `COMBO` | Dropdown |
| Required | `face_detector_device` | `COMBO` | Dropdown |
| Required | `face_detector_dtype` | `COMBO` | Dropdown |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Output 1 | `cropper` | `LPCROPPER` | — |

<a name="node-6"></a>

### LivePortrait Load InsightFaceCropper

Workflow ID `LivePortraitLoadCropper` · Menu `LivePortrait`

![LivePortrait Load InsightFaceCropper · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `onnx_device` | `COMBO` | Dropdown |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Optional | `detection_threshold` | `FLOAT` | 0.05 to 1.0 |
| Output 1 | `cropper` | `LPCROPPER` | — |

<a name="node-7"></a>

### LivePortrait Load MediaPipeCropper

Workflow ID `LivePortraitLoadMediaPipeCropper` · Menu `LivePortrait`

![LivePortrait Load MediaPipeCropper · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `landmarkrunner_onnx_device` | `COMBO` | Dropdown |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Output 1 | `cropper` | `LPCROPPER` | — |

<a name="node-8"></a>

### LivePortrait Process

Workflow ID `LivePortraitProcess` · Menu `LivePortrait`

![LivePortrait Process · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipeline` | `LIVEPORTRAITPIPE` | — |
| Required | `crop_info` | `CROPINFO` | — |
| Required | `source_image` | `IMAGE` | Image batch |
| Required | `driving_images` | `IMAGE` | Image batch |
| Required | `lip_zero` | `BOOLEAN` | Boolean |
| Required | `lip_zero_threshold` | `FLOAT` | 0.001 to 4.0 |
| Required | `stitching` | `BOOLEAN` | Boolean |
| Required | `delta_multiplier` | `FLOAT` | -100.0 to 100.0 |
| Required | `mismatch_method` | `COMBO` | Dropdown |
| Required | `relative_motion_mode` | `COMBO` | Dropdown |
| Required | `driving_smooth_observation_variance` | `FLOAT` | 1e-11 to 0.01 |
| Optional | `opt_retargeting_info` | `RETARGETINGINFO` | — |
| Optional | `expression_friendly` | `BOOLEAN` | Boolean |
| Optional | `expression_friendly_multiplier` | `FLOAT` | 0.01 to 100.0 |
| Output 1 | `cropped_image` | `IMAGE` | Image batch |
| Output 2 | `output` | `LP_OUT` | — |

<a name="node-9"></a>

### LivePortrait Retargeting

Workflow ID `LivePortraitRetargeting` · Menu `LivePortrait`

![LivePortrait Retargeting · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `driving_crop_info` | `CROPINFO` | — |
| Required | `eye_retargeting` | `BOOLEAN` | Boolean |
| Required | `eyes_retargeting_multiplier` | `FLOAT` | 0.01 to 10.0 |
| Required | `lip_retargeting` | `BOOLEAN` | Boolean |
| Required | `lip_retargeting_multiplier` | `FLOAT` | 0.01 to 10.0 |
| Output 1 | `retargeting_info` | `RETARGETINGINFO` | — |

[Node index](nodes.md)
