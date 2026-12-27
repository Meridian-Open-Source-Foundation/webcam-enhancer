<img src="https://raw.githubusercontent.com/Meridian-Open-Source-Foundation/webcam-enhancer/main/docs/banner.svg" width="100%" alt="webcam-enhancer. Real-time webcam image correction.">

<div align="center">

**Real-time webcam image correction sent to a virtual camera.**

웹캠 화질을 실시간으로 보정해 가상 카메라로 내보내는 프로그램입니다. 단일 파일입니다.

Part of [Meridian Open Source Foundation](https://github.com/Meridian-Open-Source-Foundation) · By [Juwon Seo (서주원)](https://github.com/sjw0328)

[![License](https://img.shields.io/badge/License-MIT-111111?style=flat-square)](https://github.com/Meridian-Open-Source-Foundation/webcam-enhancer/blob/main/LICENSE)
[![Status](https://img.shields.io/badge/Status-not%20actively%20maintained-111111?style=flat-square)](https://github.com/Meridian-Open-Source-Foundation/webcam-enhancer#status)
[![Email](https://img.shields.io/badge/Email-seodes105%40gmail.com-111111?style=flat-square)](mailto:seodes105@gmail.com)

</div>

<table>
<tr>
<td width="250" align="center"><h3>1 file</h3>Python</td>
<td width="250" align="center"><h3>Real-time</h3>correction</td>
<td width="250" align="center"><h3>Virtual camera</h3>output</td>
<td width="250" align="center"><h3>Windows</h3>GUI</td>
</tr>
</table>

## What it does

<table>
<tr>
<th width="300" align="left">Area</th>
<th width="700" align="left">Details</th>
</tr>
<tr><td><b>Clean up</b></td><td>Denoise, motion deblur</td></tr>
<tr><td><b>Light and color</b></td><td>Exposure, white balance, local tone</td></tr>
<tr><td><b>Background</b></td><td>Blur (optional, needs mediapipe)</td></tr>
</table>

## Run

```bash
pip install opencv-python numpy pyvirtualcam customtkinter pillow
pip install mediapipe        # optional: background blur
python webcam_enhancer.py            # GUI
python webcam_enhancer.py --bench    # benchmark
python webcam_enhancer.py --list     # list cameras
```

Virtual camera output needs a virtual camera driver (for example the one installed with OBS Studio). Without it, preview only.

가상 카메라 출력에는 가상 카메라 드라이버(예: OBS Studio 설치 시 함께 설치되는 것)가 필요합니다. 없으면 미리보기만 됩니다.

## Notes

- Some features download model files on first use into `~/.webcam_enhancer`: YuNet face detector (opencv/opencv_zoo) and MediaPipe selfie segmenter (Google). Those models are covered by their own licenses, not by this repository's license.
- Image quality and frame rate depend on the camera and PC.

## Status

- Not actively maintained. Issues and pull requests may not be answered.
- Code was written with the help of AI tools. Tested only on a limited set of PCs.
- Read the source before running, and use at your own risk.

## 한국어 안내

**참고**

- 일부 기능은 처음 쓸 때 모델 파일을 `~/.webcam_enhancer` 로 내려받습니다: YuNet 얼굴 검출기(opencv/opencv_zoo), MediaPipe 셀피 분할 모델(Google). 해당 모델은 이 저장소 라이선스가 아니라 각자의 라이선스를 따릅니다.
- 화질과 프레임은 카메라·PC 사양에 따라 달라집니다.

**상태**

- 적극적으로 유지보수하지 않습니다. 이슈·PR에 응답하지 않을 수 있습니다.
- 코드는 AI 도구를 활용해 작성했고, 일부 PC에서만 시험했습니다.
- 실행 전 소스를 확인하고, 사용에 따른 책임은 사용자에게 있습니다.

---

<sub>MIT, see [LICENSE](LICENSE). Provided "AS IS", without warranty of any kind. / MIT 라이선스. 어떠한 보증 없이 "있는 그대로(AS IS)" 제공됩니다. Originally published in [sjw0328/archive](https://github.com/sjw0328/archive).</sub>
