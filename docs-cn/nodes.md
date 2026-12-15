# LivePortraitKJ · 节点索引

[返回项目首页](../readme.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### LivePortrait

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [(Down)Load LivePortraitModels](ports-01.md#node-1) | `DownloadAndLoadLivePortraitModels` | 0 / 2 | `LIVEPORTRAITPIPE` |
| [LivePortrait Composite](ports-01.md#node-2) | `LivePortraitComposite` | 3 / 1 | `IMAGE` · `MASK` |
| [LivePortrait Cropper](ports-01.md#node-3) | `LivePortraitCropper` | 10 / 0 | `IMAGE` · `CROPINFO` |
| [LivePortrait KeypointsToImage](ports-01.md#node-4) | `KeypointsToImage` | 2 / 0 | `IMAGE` |
| [LivePortrait Load FaceAlignmentCropper](ports-01.md#node-5) | `LivePortraitLoadFaceAlignmentCropper` | 5 / 0 | `LPCROPPER` |
| [LivePortrait Load InsightFaceCropper](ports-01.md#node-6) | `LivePortraitLoadCropper` | 2 / 1 | `LPCROPPER` |
| [LivePortrait Load MediaPipeCropper](ports-01.md#node-7) | `LivePortraitLoadMediaPipeCropper` | 2 / 0 | `LPCROPPER` |
| [LivePortrait Process](ports-01.md#node-8) | `LivePortraitProcess` | 11 / 3 | `IMAGE` · `LP_OUT` |
| [LivePortrait Retargeting](ports-01.md#node-9) | `LivePortraitRetargeting` | 5 / 0 | `RETARGETINGINFO` |
