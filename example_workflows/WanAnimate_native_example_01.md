# WanAnimate Native Example 01 Workflow Guide

이 문서는 `WanAnimate_native_example_01.json` 워크플로우가 어떤 기능을 하는지 사람이 빠르게 이해할 수 있도록 정리한 설명서입니다.

## 한 줄 요약

이 워크플로우는 입력 동영상 `raw.mp4`에서 사람의 움직임, 포즈, 얼굴, 마스크를 추출한 뒤, 참조 이미지 `refer.jpeg`의 인물을 Wan2.2 Animate 모델로 해당 움직임에 맞춰 애니메이션 영상으로 생성합니다.

## 전체 목적

`ComfyUI-WanAnimatePreprocess`의 전처리 노드를 사용해서 WanAnimate에 필요한 조건 영상을 만듭니다.

- 입력 비디오에서 사람 포즈를 ViTPose로 추출합니다.
- 얼굴 crop 시퀀스를 만듭니다.
- 사람 bounding box를 이용해 SAM2 캐릭터 마스크를 생성합니다.
- 참조 이미지, 얼굴 영상, 포즈 영상, 배경 영상, 캐릭터 마스크를 WanAnimate 모델에 전달합니다.
- 최종 결과를 16fps H.264 MP4 영상으로 저장합니다.

## 입력 파일

- `raw.mp4`
  - 움직임을 가져올 원본 동영상입니다.
  - `VHS_LoadVideo`에서 16fps로 불러옵니다.
- `refer.jpeg`
  - 애니메이션화할 대상 인물의 참조 이미지입니다.
  - `832 x 480` 크기로 리사이즈됩니다.

## 주요 설정

- 출력 크기: `832 x 480`
- 입력/출력 FPS: `16`
- 생성 길이: `77` frames
- Seed: `42`, fixed
- Sampler: `lcm`
- Scheduler: `simple`
- Sampling steps: `4`
- CFG: `1`
- 최종 저장 prefix: `Wanimate`
- 최종 저장 형식: `video/h264-mp4`

## 사이즈와 길이 제한

이 워크플로우는 기본적으로 `832 x 480` 해상도에 맞춰 구성되어 있습니다.

### 너비와 높이

워크플로우 안의 `INTConstant` 노드가 다음 값을 제공합니다.

- `Width`: `832`
- `Height`: `480`

이 값은 다음 노드들에 연결됩니다.

- `VHS_LoadVideo`
  - `custom_width`
  - `custom_height`
- `ImageResizeKJv2`
  - 참조 이미지 `refer.jpeg` 리사이즈
- `PoseAndFaceDetection`
  - 입력 비디오 크기 기준
- `DrawViTPose`
  - 포즈 이미지 렌더링 크기
- `WanAnimateToVideo`
  - 최종 생성 latent/video 크기

`VHS_LoadVideo` 위젯값에는 `custom_width: 960`, `custom_height: 544`가 남아 있지만, 실제 입력 소켓은 `Width = 832`, `Height = 480`에 연결되어 있습니다. ComfyUI에서는 연결된 입력값이 위젯값보다 우선하므로, 실제 로드/처리 크기는 `832 x 480`으로 보는 것이 맞습니다.

### 노드별 허용 범위

`ComfyUI-WanAnimatePreprocess` 노드 기준:

- `PoseAndFaceDetection`
  - width: `64 ~ 2048`
  - height: `64 ~ 2048`
  - step: `1`
- `DrawViTPose`
  - width: `64 ~ 2048`
  - height: `64 ~ 2048`
  - step: `1`

ComfyUI 기본 `WanAnimateToVideo` 노드 기준:

- width: minimum `16`, step `16`
- height: minimum `16`, step `16`
- length: minimum `1`, step `4`

따라서 최종 WanAnimate 생성까지 안정적으로 쓰려면 width/height는 `16`의 배수로 맞추는 것이 좋습니다. 현재 설정인 `832 x 480`은 둘 다 `16`의 배수라 안전한 값입니다.

### 입력 비디오 길이

`VHS_LoadVideo` 설정:

- `force_rate`: `16`
- `frame_load_cap`: `0`
- `skip_first_frames`: `0`
- `select_every_nth`: `1`

`frame_load_cap = 0`이므로 입력 비디오의 프레임 수를 제한하지 않고 전체를 로드합니다. 다만 `force_rate = 16`이므로 원본 FPS와 관계없이 16fps 기준으로 프레임이 드롭되거나 복제될 수 있습니다.

워크플로우의 `WanAnimateToVideo` 노드 위젯값에는 `length: 77`이 들어 있지만, 실제 `length` 입력은 `Get_frame_count`에 연결되어 있습니다. 그래서 실행 시에는 `77` 고정값이 아니라 `VHS_LoadVideo`가 로드한 프레임 수가 사용됩니다.

### 길이 권장값

`WanAnimateToVideo` 내부는 latent 길이를 다음 방식으로 계산합니다.

```text
latent_length = ((length - 1) // 4) + 1
```

이 구조 때문에 Wan 계열 비디오 모델에서는 보통 `4n + 1` 프레임 길이가 가장 안전합니다.

예시:

- `17`
- `33`
- `49`
- `65`
- `77`
- `81`

현재 워크플로우는 입력 비디오 전체 프레임 수를 그대로 `length`로 쓰기 때문에, `raw.mp4`를 바꾸면 프레임 수가 `4n + 1`이 아닐 수 있습니다. 실행 자체는 가능하게 구성되어 있지만, 프레임 정렬이나 trim 결과를 안정적으로 유지하려면 입력 비디오를 16fps 기준 `4n + 1` 프레임으로 맞추거나 `frame_load_cap`을 적절히 설정하는 것이 좋습니다.

### 정리

- 실질 처리 해상도는 `832 x 480`입니다.
- width/height는 `16`의 배수로 맞추는 것이 안전합니다.
- 입력 비디오는 `16fps`로 재구성됩니다.
- `frame_load_cap = 0`이라 기본적으로 전체 프레임을 사용합니다.
- 최종 생성 길이는 위젯의 `77`이 아니라 로드된 비디오 프레임 수를 따라갑니다.
- 가장 안전한 프레임 수는 `4n + 1`입니다.

## 전처리 흐름

### 1. 모델 로드

`OnnxDetectionModelLoader`가 다음 ONNX 모델을 불러옵니다.

- ViTPose: `vitpose-l-wholebody.onnx`
- YOLO: `onnx\yolov10m.onnx`
- Provider: `CUDAExecutionProvider`

이 노드는 `POSEMODEL`을 출력합니다. 이후 `PoseAndFaceDetection`에서 이 모델을 사용합니다.

### 2. 포즈와 얼굴 검출

`PoseAndFaceDetection`은 입력 비디오 프레임을 받아 다음 데이터를 생성합니다.

- `POSEDATA`
  - ViTPose wholebody keypoint 기반 내부 포즈 데이터입니다.
- `face_images`
  - 프레임별 얼굴 crop 이미지입니다.
- `bboxes`
  - 검출된 사람 bounding box입니다.
- `key_frame_body_points`
  - SAM2 positive coordinate로 활용할 수 있는 몸 keypoint 텍스트입니다.

이 workflow에서는 SAM2 입력으로 `bboxes`를 사용합니다.

### 3. 포즈 영상 렌더링

`DrawViTPose`는 `POSEDATA`를 받아 WanAnimate 조건으로 사용할 포즈 이미지를 렌더링합니다.

출력:

- `pose_images`

이 포즈 영상은 WanAnimate의 `pose_video` 입력으로 들어갑니다.

### 4. 캐릭터 마스크 생성

`DownloadAndLoadSAM2Model`이 SAM2 모델을 로드합니다.

- 모델: `sam2.1_hiera_base_plus.safetensors`
- 모드: `video`
- Device: `cuda`
- Precision: `fp16`

`Sam2Segmentation`은 입력 비디오와 `PoseAndFaceDetection`의 `bboxes`를 사용해 사람 영역 마스크를 만듭니다.

후처리:

- `GrowMaskWithBlur`
  - 마스크를 약간 확장하고 보정합니다.
- `BlockifyMask`
  - 마스크를 32 단위 블록 형태로 정리합니다.

최종 마스크는 `character_mask`로 WanAnimate에 전달됩니다.

## WanAnimate 생성 흐름

### 1. Wan 모델과 LoRA

기본 diffusion model:

- `WanVideo\2_2\Wan2_2-Animate-14B_high_fp8_e4m3fn_native_KJ.safetensors`

적용되는 LoRA:

- `WanVideo\wan2.2_animate_14B_relight_lora_bf16.safetensors`
  - strength: `1`
- `WanVideo\Lightx2v\lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors`
  - strength: `1.2`

VAE:

- `wanvideo\Wan2_1_VAE_bf16.safetensors`

Text encoder:

- `umt5_xxl_fp8_e4m3fn_scaled.safetensors`

### 2. 프롬프트

`CLIPTextEncode`에 설정된 프롬프트:

```text
man is walking, style is soft 3D render style, night time, moonlight
```

Negative conditioning은 `ConditioningZeroOut`으로 비워진 조건을 사용합니다.

### 3. WanAnimateToVideo 입력

`WanAnimateToVideo`는 다음 조건을 받아 latent video를 구성합니다.

- `reference_image`
  - `refer.jpeg`를 리사이즈한 참조 이미지입니다.
- `face_video`
  - `PoseAndFaceDetection`에서 나온 얼굴 crop 시퀀스입니다.
- `pose_video`
  - `DrawViTPose`가 렌더링한 포즈 시퀀스입니다.
- `background_video`
  - 마스크를 시각화하거나 배경 조건으로 쓰는 이미지 시퀀스입니다.
- `character_mask`
  - SAM2 기반 캐릭터 마스크입니다.
- `width`, `height`
  - `832 x 480`
- `length`
  - 입력 비디오 프레임 수 또는 설정된 생성 길이와 연결됩니다.

워크플로우의 `WanAnimateToVideo` 위젯값은 다음과 같습니다.

```text
width: 832
height: 480
length: 77
batch_size: 1
```

## 샘플링과 출력

샘플링은 다음 구성으로 진행됩니다.

- `RandomNoise`
  - seed: `42`
  - mode: `fixed`
- `KSamplerSelect`
  - sampler: `lcm`
- `BasicScheduler`
  - scheduler: `simple`
  - steps: `4`
  - denoise: `1`
- `CFGGuider`
  - CFG: `1`

`SamplerCustomAdvanced`가 latent를 샘플링하고, `TrimVideoLatent`가 필요한 trim을 적용한 뒤, `VAEDecode`가 이미지 시퀀스로 디코딩합니다.

마지막으로 `VHS_VideoCombine`이 결과를 MP4로 저장합니다.

- filename prefix: `Wanimate`
- format: `video/h264-mp4`
- frame rate: `16`
- audio: 입력 비디오의 audio 사용
- save output: `true`

## 미리보기와 디버그 출력

워크플로우에는 최종 생성 외에도 중간 결과 확인용 노드가 포함되어 있습니다.

- `face_images` 미리보기
- `pose_images` 미리보기
- `background_image` 미리보기
- `input_video` 미리보기
- 참조 이미지, 얼굴, 포즈, 원본 영상을 concat해서 비교하는 `ImageConcatMulti`
- pose/face/background 각각을 임시 MP4로 확인하는 `VHS_VideoCombine`

이 출력들은 전처리가 제대로 되었는지 확인하는 용도입니다.

## 이 워크플로우에서 이 프로젝트가 담당하는 부분

`ComfyUI-WanAnimatePreprocess`가 담당하는 핵심은 다음 세 노드입니다.

- `OnnxDetectionModelLoader`
  - YOLO와 ViTPose ONNX 모델을 로드합니다.
- `PoseAndFaceDetection`
  - 입력 영상에서 사람 포즈, 얼굴 crop, bbox를 추출합니다.
- `DrawViTPose`
  - 추출된 포즈 데이터를 WanAnimate 조건 이미지로 렌더링합니다.

나머지 노드는 WanVideoWrapper, KJNodes, VideoHelperSuite, SAM2 계열 노드와 연결되어 최종 WanAnimate 생성 파이프라인을 구성합니다.

## 실사용 시 확인할 것

- `models/detection` 폴더에 YOLO와 ViTPose ONNX 파일이 있어야 합니다.
- SAM2 모델이 설치되어 있어야 합니다.
- Wan2.2 Animate diffusion model, LoRA, text encoder, VAE 경로가 현재 ComfyUI 모델 폴더와 맞아야 합니다.
- `raw.mp4`와 `refer.jpeg`가 ComfyUI 입력 폴더에 있어야 합니다.
- 마스크가 잘못 잡히면 `Sam2Segmentation`에서 `bboxes` 대신 `key_frame_body_points`를 positive coordinates로 써보는 구성이 대안입니다.
