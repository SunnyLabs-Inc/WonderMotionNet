# WonderMotionNet-527

[한국어](README.ko.md) · [SunnyLabs overview](https://wondrbrix.com/product/wondermotionnet/) · [Model card and weights](https://huggingface.co/SunnyLabs/WonderMotionNet-527)

WonderMotionNet is a **9.79 MB mobile pose estimation model** for up to four players sharing one smartphone camera. SunnyLabs developed it for Wonder Bricks motion games, including the installation at Ground Planet in Seoul Grand Park. The model estimates 17 body landmarks per person, including wrists and ankles.

## What can I download?

The [Hugging Face release](https://huggingface.co/SunnyLabs/WonderMotionNet-527/tree/main) contains model weights and graphs derived from Google MoveNet MultiPose Lightning. The native decoder required to reproduce the full system, training code and game app are not included. This repository provides documentation.

[Download ZIP](https://huggingface.co/SunnyLabs/WonderMotionNet-527/resolve/main/WonderMotionNet-527.zip?download=true) · [Apache 2.0 license for model files](https://huggingface.co/SunnyLabs/WonderMotionNet-527/blob/main/LICENSE) · [Changes and attribution](https://huggingface.co/SunnyLabs/WonderMotionNet-527/blob/main/NOTICE)

## Galaxy S22 benchmarks

When four people share a frame, each player appears smaller and limbs can overlap. We measured how often the system found the right people and how quickly it responded.

| Metric | MediaPipe Pose Landmarker Lite | MoveNet MultiPose Lightning (256 px) | WonderMotionNet-527 |
|---|---:|---:|---:|
| COCO keypoint AP ↑ | 7.73 | 21.41 | **26.97** |
| Four-person F1 ↑ | 25.87% | 45.84% | **65.25%** |
| Four-person F1 on degraded images ↑ | 9.92% | 26.40% | **43.46%** |
| Four-person inference time, p95 ↓ | 37.96 ms | 31.52 ms | **15.24 ms** |

Compared with MoveNet at 256 px, four-person F1 rose by **42%** relative to baseline and p95 inference time fell by **52%**. F1 accounts for missed people and false detections. It does not measure how often all four players were found together. The p95 time covers 95% of completed inference calls.

- **Images.** AP uses 5,000 COCO val2017 images. Four-person F1 uses 13 landmarks on 150 images from that set and their downscaled, compressed copies. The dataset informed development. These exploratory results compare different input sizes and CPU/GPU configurations.
- **Timing.** In a separate 10-minute replay of 152 frames from seven exercise videos, all 18,000 responses met the 30 Hz deadline. Empty results counted. Timing excluded capture, game logic and rendering. Battery temperature did not rise during this run. Charging conditions differed across systems, limiting thermal comparisons.

See the [full evaluation and limitations](https://huggingface.co/SunnyLabs/WonderMotionNet-527) for the hardware settings and additional results.
