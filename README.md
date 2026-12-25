# Driver Drowsiness Detection & Collision Avoidance System (STM32H7 / OpenMV H7 Plus)

> **M.Tech Final Year Thesis — VLSI & Embedded Systems**  
> Department of Electronics and Communication Engineering, Govt. Model Engineering College (MEC), Thrikkakara

An affordable, real-time **Edge AI** driver safety system deployed directly on an **STM32H743II** microcontroller (**OpenMV H7 Plus**) that combines lightweight **TensorFlow Lite CNN** eye-state classification with **Benewake TF-Luna ToF LiDAR** obstacle sensing.

## Key Engineering Highlights

- **On-MCU Deep Learning Inference:** Custom quantized 2D CNN (`<512 KB`, `64×64×1` grayscale eye-region input) running directly on an ARM Cortex-M7 @ 480 MHz with 1 MB internal SRAM.
- **High Classification Performance:** Trained and evaluated on 4,314 labeled eye-state images (3,452 train / 862 validation) achieving **98.42% test accuracy** and **0.99 macro F1-score**.
- **Active Collision Avoidance:** When driver drowsiness or distraction is detected, a **TF-Luna Time-of-Flight LiDAR** (1–8 m range over UART) actively monitors road obstacles ahead and triggers immediate audible (3.3V buzzer) and visual (128×160 SPI LCD) alerts.

## Evaluation Summary

| Class | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| Awake (`0`) | 0.99 | 1.00 | 0.99 | 223 |
| Drowsy (`1`) | 1.00 | 0.99 | 0.99 | 223 |
| **Macro Avg** | **0.99** | **0.99** | **0.99** | **446** |

## Hardware Architecture

| Subsystem | Component / Interface |
|---|---|
| Core MCU / SoC | STM32H743II (ARM Cortex-M7, 480 MHz, 1 MB SRAM, 2 MB Flash) on OpenMV H7 Plus |
| Vision Sensor | OV5640 5MP Camera Module |
| Distance Sensor | Benewake TF-Luna LiDAR (1–8 m range, UART P4/P5) |
| Display & Alert | 128×160 TFT SPI LCD (3.3V) & 3.3V Active Buzzer (GPIO P1) |
| Software Stack | TensorFlow / Keras, TensorFlow Lite Micro, OpenMV IDE (MicroPython), Google Colab |

## Repository Contents

- `Copy_of_model_on_15th.ipynb` — CNN architecture, data augmentation, training/evaluation metrics, and `.h5` → `.tflite` conversion notebook
- `Schematic_OpenMV_2025-04-11.png` — Hardware interconnection schematic
- `Majorprojectreport.pdf` — Complete M.Tech thesis report
- `s4 final ppt.pptx` — Final defense presentation deck
- `Software simulation.mp4` & hardware demo videos — Live inference and LiDAR test demonstrations

## Author

**Antony Jose** — Embedded Systems & VLSI Engineer  
LinkedIn: [Antony Jose](https://www.linkedin.com/in/antony-jose-a66472134) · GitHub: [@antonyjose681](https://github.com/antonyjose681)
