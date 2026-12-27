<img src="https://raw.githubusercontent.com/Meridian-Open-Source-Foundation/webcam-enhancer/main/docs/banner.svg" width="100%" alt="webcam-enhancer. Real-time webcam image correction.">

<div align="center">

**Real-time webcam image correction sent to a virtual camera.**

Part of [Meridian Open Source Foundation](https://github.com/Meridian-Open-Source-Foundation) · By [Juwon Seo](https://github.com/sjw0328) · [Korean](https://github.com/Meridian-Open-Source-Foundation/webcam-enhancer/blob/main/README.ko.md)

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

## Notes

- Some features download model files on first use into `~/.webcam_enhancer`: YuNet face detector (opencv/opencv_zoo) and MediaPipe selfie segmenter (Google). Those models are covered by their own licenses, not by this repository's license.
- Image quality and frame rate depend on the camera and PC.

## Status

- Not actively maintained. Issues and pull requests may not be answered.
- Code was written with the help of AI tools. Tested only on a limited set of PCs.
- Read the source before running, and use at your own risk.

---

<sub>MIT, see [LICENSE](LICENSE). Provided "AS IS", without warranty of any kind. Originally published in [sjw0328/archive](https://github.com/sjw0328/archive).</sub>
