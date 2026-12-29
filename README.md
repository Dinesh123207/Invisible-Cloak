<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="Invisible-Cloak — Project Banner" />
</p>

# Invisible Cloak (OpenCV)

## Detailed Summary

Harry Potter-inspired **color detection and segmentation** effect built with **Python 3, NumPy, and OpenCV** (`invisible.py`). Captures a static background frame and replaces pixels matching the cloak color range with the background in real time. Includes `Explanation.txt`.

![1](https://github.com/Dinesh123207/Invisible-Cloak/assets/66234432/9b7dd8de-b5a7-46a4-81f1-60c5631c1cc7)
![2](https://github.com/Dinesh123207/Invisible-Cloak/assets/66234432/1cdd50f2-b46f-4d5f-b383-a9df47d8f72e)
![3](https://github.com/Dinesh123207/Invisible-Cloak/assets/66234432/d9ddac89-9c8d-4795-8ca2-f72089f8af92)

## Architecture / Flow Diagram

```mermaid
flowchart LR
  BG["Static Background Capture"] --> COMP["Mask Composition (invisible.py)"]
  LIVE["Live Webcam Frame"] --> HSV["HSV Color Segmentation Mask"]
  HSV --> COMP
  COMP --> OUT["Rendered Invisibility Video"]
```

## Process Flow

```mermaid
flowchart TD
  A["1. Record clean background frames on startup"] --> B["2. Convert each live frame to HSV color space"]
  B --> C["3. Threshold cloak hue mask & refine with morphological ops"]
  C --> D["4. Replace masked region with stored background pixels"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python 3 |
| **Libraries** | OpenCV, NumPy |

## Getting Started

```bash
python invisible.py
```
