<div align="center">

# WildGuard

**Edge AI for wildlife monitoring on Arduino UNO Q**

![WildGuard live inference presentation thumbnail](assets/cover.jpg)

[![Arduino UNO Q](https://img.shields.io/badge/Arduino-UNO%20Q-00878F?style=for-the-badge&logo=arduino)](https://docs.arduino.cc/hardware/uno-q/)
[![Edge Impulse](https://img.shields.io/badge/Edge%20Impulse-Object%20Detection-243A73?style=for-the-badge)](https://studio.edgeimpulse.com/public/1200829/live)
[![Hackster](https://img.shields.io/badge/Hackster.io-Full%20Tutorial-1BACD8?style=for-the-badge)](https://www.hackster.io/ademosuoluwatobi/wildguard-edge-ai-wildlife-monitoring-with-arduino-uno-q-c9355f)
[![YouTube](https://img.shields.io/badge/YouTube-Live%20Demo-FF0000?style=for-the-badge&logo=youtube)](https://youtu.be/2hsoIEk-TMM)

**A local visual monitoring prototype that distinguishes animals from humans, using a custom detector running on the edge.**

</div>

## Live demonstration



https://github.com/user-attachments/assets/22ac7da8-dc2e-4917-b5eb-e1ff17ff45a1







![Actual WildGuard live inference — accelerated preview](assets/live-preview.gif)

[Watch the full live inference on YouTube](https://youtu.be/2hsoIEk-TMM) · [Open or download the full MP4](assets/live-inference.mp4)

The camera observes a synthetic animated wildlife scene displayed on a monitor. The actual Arduino UNO Q model produces the detection boxes, confidence scores and dashboard observations. Playback is accelerated; no field deployment or poacher identification is claimed.

## Why WildGuard?

Cameras in remote conservation settings can generate large volumes of imagery. WildGuard explores whether a small embedded computer can distinguish **Animal** and **Human** observations locally, without sending every frame to a cloud service.

- Custom Animal/Human object detector trained with Edge Impulse.
- Arduino UNO Q and Arduino App Lab for local inference.
- Web dashboard with confidence control, live bounding boxes and timestamped event observations.
- Webcam or explicitly selected local image/video input; session timeout and stop controls.
- Controlled comparison of two model builds on the same held-out images.

![Studio-style illustrative visual based on the physical WildGuard test setup](assets/bench-illustration.jpg)

*Presentation illustration based on the original test photograph, not experimental evidence.*

## Architecture

![WildGuard system architecture](assets/architecture.png)

Camera or selected file → browser input adapter → Arduino UNO Q detection Brick → local dashboard. Frames are processed locally; event counts are debounced observations, not tracked individuals.

## What the evaluation showed

![Actual captured dashboard on UNO Q](assets/live-detection.png)

The two builds were compared on the same 46 real held-out images (100 annotations), using confidence ≥ 0.50 and IoU ≥ 0.50.

| Model | Precision | Recall | Missed annotations |
|:--|--:|--:|--:|
| **Retained baseline** | 51.52% | **51%** | **49** |
| Retrained candidate | **65.45%** | 36% | 64 |

The candidate reduced false alarms but missed more annotated objects, so the baseline was retained. Both models missed the three deer/antelope training-regression annotations. These are controlled bench results, not field accuracy.

[Read the measured evaluation](results/MATCHED_EVALUATION_REPORT.md) · [Download summary CSV](results/summary.csv)

## Build your own

**Start with the [complete 13-step beginner-friendly Hackster tutorial](https://www.hackster.io/ademosuoluwatobi/wildguard-edge-ai-wildlife-monitoring-with-arduino-uno-q-c9355f).** It includes the detailed training workflow, original screenshots, hardware setup, troubleshooting and deployment notes.

1. Connect an Arduino UNO Q with a data-capable USB-C cable and open Arduino App Lab.
2. Download the [clean WildGuard App Lab source archive](source/WildGuard_AppLab_Source.zip) and import it.
3. Install a compatible Animal/Human model from the [public Edge Impulse project](https://studio.edgeimpulse.com/public/1200829/live) through the App Lab model interface. The public candidate is not automatically equivalent to the retained baseline.
4. Run WildGuard, select an authorized test input, and press Stop input after testing.

The archive contains the manifest, Python code, browser interface and tests; it does not contain API keys, account credentials, private logs or model binaries. Third-party Arduino and Socket.IO notices remain in the archive.

## Author

**Oluwatobi Peter Ademosu**  
Electrical & Electronics Engineer · Embedded Systems · Robotics · Edge AI

[Portfolio](https://oluwatobiademosu.lovable.app/) · [Hackster.io](https://www.hackster.io/ademosuoluwatobi) · [YouTube demo](https://youtu.be/2hsoIEk-TMM)

> WildGuard is an engineering prototype. Classification confidence does not establish overall accuracy, and object detection does not establish a person's intent. The full tutorial contains the original observations and limitations. Original author material is not relicensed by this publication; third-party notices remain applicable.
