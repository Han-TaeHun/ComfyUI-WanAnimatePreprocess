# ComfyUI-WanAnimatePreprocess Project Context

This document is a compact working map for future agents and maintainers. Read it before editing the project so common context does not need to be rediscovered from scratch.

## Purpose

`ComfyUI-WanAnimatePreprocess` provides ComfyUI custom nodes for WanAnimate preprocessing. It loads YOLO and ViTPose ONNX models, detects a main person, converts ViTPose wholebody keypoints into project pose metadata, draws pose images, extracts face crops/bounding boxes, and supports pose retargeting/alignment for WanAnimate and One-to-All Animation workflows.

Models are expected under ComfyUI's `models/detection` folder:
- YOLO detector, for example `yolov10m.onnx`.
- ViTPose wholebody ONNX, either a single ONNX file or the split huge model files in the same directory.

Runtime dependencies are declared in `pyproject.toml` and `requirements.txt`: `onnx`, `onnxruntime-gpu`, and `opencv-python`.

## Public ComfyUI Nodes

The node entrypoint is `__init__.py`, which exports mappings from `nodes.py`.

Registered nodes:
- `OnnxDetectionModelLoader` / display name `ONNX Detection Model Loader`
  - Inputs: `vitpose_model`, `yolo_model`, `onnx_device`.
  - Output: `POSEMODEL`.
  - Loads `ViTPose` and `Yolo` from `models/onnx_models.py`.
- `PoseAndFaceDetection` / display name `Pose and Face Detection`
  - Inputs: `POSEMODEL`, `IMAGE`, target `width`, target `height`, optional `retarget_image`.
  - Outputs: `POSEDATA`, face crop `IMAGE`, key-frame body prompt `STRING`, `BBOX`, face `BBOX`.
  - Main detection path for WanAnimate preprocessing.
- `DrawViTPose` / display name `Draw ViT Pose`
  - Inputs: `POSEDATA`, target size, stick widths, head drawing controls, retarget padding.
  - Output: rendered pose `IMAGE`.
- `PoseRetargetPromptHelper` / display name `Pose Retarget Prompt Helper`
  - Input: `POSEDATA`.
  - Outputs: basic prompt and retarget prompt strings based on visible body parts.
- `PoseDetectionOneToAllAnimation` / display name `Pose Detection OneToAll Animation`
  - Inputs: `POSEMODEL`, `IMAGE`, target size, `align_to` mode (`ref`, `pose`, `none`), face/head drawing options, optional `ref_image`.
  - Outputs: pose images, reference pose image, reference image, reference mask.
  - Uses `onetoall.infer_function` and `onetoall.utils`.

When changing node signatures, update both `RETURN_TYPES` and `RETURN_NAMES`, and check downstream example workflows under `example_workflows/`.

## Core Data Shapes

ComfyUI images enter as tensors shaped like `(B, H, W, C)` with values in ComfyUI image convention. Code generally converts to NumPy for OpenCV/ONNX work and back to tensors for node outputs.

The central pose representation is `AAPoseMeta` in `pose_utils/pose2d_utils.py`.

Important `AAPoseMeta` fields:
- `width`, `height`
- `kps_body`, `kps_lhand`, `kps_rhand`, `kps_face`: pixel-space keypoint arrays.
- `kps_body_p`, `kps_lhand_p`, `kps_rhand_p`, `kps_face_p`: confidence arrays.

The project also passes dictionary metadata with keys such as:
- `width`, `height`
- `keypoints_body`
- `keypoints_left_hand`
- `keypoints_right_hand`
- `keypoints_face`

Coordinate convention is easy to mix up:
- `AAPoseMeta` usually stores pixel-space coordinates.
- HumanAPI-like dict metadata often stores normalized coordinates for body/hand/face arrays, then converts back to pixels when loaded.
- `aaposemeta_to_dwpose` and related One-to-All helpers use DWPose-like normalized `candidate`, `score`, `hands`, and `faces` structures.

ViTPose wholebody output is treated as 133 keypoints and split by `pose_utils.pose2d_utils`:
- body uses a project-specific 20-point mapping derived from wholebody indices.
- left hand: `kp2ds[91:112]`.
- right hand: `kp2ds[112:133]`.
- face: mostly `kp2ds[22:91]` or related face slices depending on function.

## Processing Flow

Standard WanAnimate flow:
1. `OnnxDetectionModelLoader.loadmodel` resolves model paths from `models/detection`.
2. `Yolo.forward` detects person boxes and keeps the selected main person.
3. `ViTPose.forward` predicts wholebody keypoints from the detected crop.
4. `load_pose_metas_from_kp2ds_seq` and `AAPoseMeta` convert keypoints into project pose metadata.
5. `PoseAndFaceDetection.process` builds `POSEDATA`, face crops, body points text, and bounding boxes.
6. `DrawViTPose.process` renders pose images with body/hand/head options.
7. Optional retargeting uses `retarget_pose.get_retarget_pose`.

One-to-All flow:
1. `PoseDetectionOneToAllAnimation.process` detects pose metadata for frames and optional reference image.
2. `aaposemeta_to_dwpose` converts project metadata to DWPose-like format.
3. `align_to_reference` performs retargeting plus rough face alignment when `align_to == "ref"`.
4. `align_to_pose` rescales and changes parts of poses when `align_to == "pose"`.
5. `warp_ref_to_pose` and `draw_pose_aligned` generate aligned reference/pose outputs and masks.

## Implementation Notes

ONNX behavior:
- `SimpleOnnxInference` creates an `onnxruntime.InferenceSession`.
- CUDA mode uses `[CUDAExecutionProvider, CPUExecutionProvider]`; CPU mode uses only the selected provider.
- `cleanup()` deletes the session and `reinit()` restores it.

Detection behavior:
- `Yolo` selects a single main person by max area or center preference, with thresholds for confidence, IoU, bbox shape ratio, and multi-person filtering.
- If detection fails, code may fall back to a full-image placeholder bbox with low confidence.

Retargeting behavior:
- `retarget_pose.py` has the highest risk of coordinate and mutability mistakes.
- `check_full_body` classifies poses as `full_body`, `three_quarter_body`, or `half_body`.
- `fix_lack_keypoints_use_sym` fills missing keypoints from symmetric limbs.
- `retarget_pose` mutates deep-copied skeleton-like dictionaries and converts between normalized and pixel coordinates.
- `get_retarget_pose` returns `AAPoseMeta` objects for retargeted template frames.

Rendering behavior:
- `pose_utils/human_visualization.py` draws standard pose images from `AAPoseMeta`.
- `onetoall/utils.py` draws aligned DWPose-style pose images, hands, faces, masks, and warped reference imagery.

## Common Risks

- Do not assume all keypoints exist. Many functions expect `None`, zero confidence, or negative sentinel coordinates to mean missing data.
- Be careful with normalized vs pixel coordinates, especially across `AAPoseMeta`, HumanAPI-like dicts, and DWPose-like dicts.
- Several helpers mutate arrays/dicts in place. Use `copy.deepcopy` where preserving source pose data matters.
- Preserve ComfyUI node type strings (`POSEMODEL`, `POSEDATA`, `IMAGE`, `BBOX`, `MASK`, `STRING`) unless intentionally changing workflow compatibility.
- Keep model files out of the repository. The README points users to download them into ComfyUI's `models/detection`.
- This repo may be checked out inside a larger ComfyUI worktree. Avoid touching files outside this custom node unless explicitly requested.

## Suggested Verification

For lightweight checks after edits:
- Import the package from the ComfyUI custom node environment if dependencies are available.
- Run syntax checks on changed Python files.
- Inspect `NODE_CLASS_MAPPINGS` and `NODE_DISPLAY_NAME_MAPPINGS` after node changes.
- For data-shape changes, exercise at least one synthetic `AAPoseMeta` or dict conversion path.
- For UI/workflow compatibility changes, open or inspect `example_workflows/WanAnimate_native_example_01.json`.

If adding new behavior, update this document with any new node interfaces, data formats, or coordinate conventions.
