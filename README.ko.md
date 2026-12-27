<img src="https://raw.githubusercontent.com/Meridian-Open-Source-Foundation/webcam-enhancer/main/docs/banner.svg" width="100%" alt="webcam-enhancer">

<div align="center">

**웹캠 화질을 실시간으로 보정해 가상 카메라로 내보내는 프로그램입니다. 단일 파일입니다.**

[Meridian Open Source Foundation](https://github.com/Meridian-Open-Source-Foundation) · 만든 사람 [Juwon Seo (서주원)](https://github.com/sjw0328) · [English](https://github.com/Meridian-Open-Source-Foundation/webcam-enhancer/blob/main/README.md)

</div>

## 실행

```bash
pip install opencv-python numpy pyvirtualcam customtkinter pillow
pip install mediapipe        # optional: background blur
python webcam_enhancer.py            # GUI
python webcam_enhancer.py --bench    # benchmark
python webcam_enhancer.py --list     # list cameras
```

가상 카메라 출력에는 가상 카메라 드라이버(예: OBS Studio 설치 시 함께 설치되는 것)가 필요합니다. 없으면 미리보기만 됩니다.

## 참고

- 일부 기능은 처음 쓸 때 모델 파일을 `~/.webcam_enhancer` 로 내려받습니다: YuNet 얼굴 검출기(opencv/opencv_zoo), MediaPipe 셀피 분할 모델(Google). 해당 모델은 이 저장소 라이선스가 아니라 각자의 라이선스를 따릅니다.
- 화질과 프레임은 카메라·PC 사양에 따라 달라집니다.

## 상태

- 적극적으로 유지보수하지 않습니다. 이슈·PR에 응답하지 않을 수 있습니다.
- 코드는 AI 도구를 활용해 작성했고, 일부 PC에서만 시험했습니다.
- 실행 전 소스를 확인하고, 사용에 따른 책임은 사용자에게 있습니다.

---

<sub>MIT 라이선스, [LICENSE](LICENSE) 참고. 어떠한 보증 없이 "있는 그대로(AS IS)" 제공됩니다.</sub>
