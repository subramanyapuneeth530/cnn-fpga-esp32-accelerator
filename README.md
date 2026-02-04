# 🚀 CNN Deployment on FPGA with ESP32 Interface

This repository implements an end‑to‑end system for deploying a trained Convolutional Neural Network (CNN) onto an FPGA using Vitis HLS and Vivado, with an ESP32 used as an external controller to provide input data and receive inference results.

The goal of this project is to bridge **Machine Learning**, **Hardware Acceleration**, and **Embedded Systems** in a practical, reproducible way.

---

## 📌 Project Overview

- Train a CNN model on a PC (Python)
- Convert the trained model into an FPGA‑friendly format
- Implement the CNN using **Vitis HLS (C/C++)**
- Synthesize and deploy the accelerator on FPGA using **Vivado**
- Use **ESP32** as an external controller to:
  - Send input data (image / feature vector)
  - Receive output predictions

---

## 🧠 Project Motivation

This project explores practical deployment of machine learning inference on reconfigurable hardware. The focus is on translating a trained CNN into a hardware accelerator, integrating it into an FPGA design, and validating real‑world data exchange with an external microcontroller.

---

## 🧰 Tech Stack

### Software
- Python (Training)
- TensorFlow / PyTorch
- NumPy
- Vitis HLS
- Vivado
- Arduino IDE / ESP‑IDF

### Hardware
- FPGA Board (Xilinx recommended)
- ESP32
- USB / UART / SPI / GPIO (communication)

---

## 🗂️ Repository Structure

```
cnn-fpga-esp32/
│
├── model_training/
│   ├── train_cnn.py
│   ├── model.h5
│   └── weights.npy
│
├── hls_cnn/
│   ├── cnn.cpp
│   ├── cnn.h
│   ├── testbench.cpp
│   └── build.tcl
│
├── vivado/
│   ├── block_design.tcl
│   └── bitstream
│
├── esp32/
│   ├── esp32_uart.cpp
│   └── protocol.md
│
├── docs/
│   ├── architecture.png
│   └── dataflow.md
│
└── README.md
```

---

## 🧩 System Architecture

**High‑level flow:**

```
[ ESP32 ]  -->  [ FPGA CNN Accelerator ]  -->  [ ESP32 ]
     Input Data            Inference               Output
```

- ESP32 sends pre‑processed input
- FPGA performs CNN inference
- FPGA sends classification result back

---

## 🏗️ System Workflow

The system is implemented as a multi‑stage pipeline consisting of model training, hardware synthesis, FPGA integration, and external communication. Each stage produces artifacts that are consumed by the next stage.

---

### 2️⃣ Prepare Model for FPGA

- Convert floating‑point weights to:
  - Fixed‑point (Q‑format)
- Export weights as C arrays
- Validate accuracy after quantization

---

### 3️⃣ Implement CNN in Vitis HLS

- Write CNN layers in **C/C++**
- Each layer becomes a hardware block:
  - Convolution
  - Activation
  - Pooling
  - Fully Connected

Use HLS pragmas:

```c
#pragma HLS PIPELINE
#pragma HLS ARRAY_PARTITION
```

- Simulate using C testbench
- Synthesize and export IP

---

### 4️⃣ Integrate in Vivado

- Import HLS IP
- Create block design
- Connect:
  - AXI interface
  - Memory / BRAM
- Generate bitstream
- Program FPGA

---

### 5️⃣ ESP32 Communication

- ESP32 sends input via:
  - UART / SPI / GPIO
- FPGA processes data
- Output sent back to ESP32

Simple protocol example:

```
[START][DATA][END]
```

---

### 6️⃣ End‑to‑End Testing

- Send test inputs from ESP32
- Compare FPGA output vs Python output
- Measure:
  - Latency
  - Accuracy
  - Throughput

---

## 📡 Communication Options

| Method | Speed | Complexity |
|------|------|-----------|
| UART | Low | Easy |
| SPI | Medium | Medium |
| GPIO | Low | Easy |
| AXI | High | Advanced |

---

## 📈 Performance Goals

- Inference latency < few ms
- Fixed‑point accuracy loss < 2%
- Low power consumption

---

## 🔍 Design Considerations

- Model size is constrained by on‑chip memory and latency targets
- Fixed‑point arithmetic is used to balance accuracy and resource usage
- Modular HLS design enables reuse and verification of individual CNN layers

---

## 🛠️ Toolchain

- Python 3.x
- TensorFlow or PyTorch (training and weight export)
- Vitis HLS
- Vivado Design Suite
- Arduino IDE or ESP‑IDF

---

## 📚 Learning Resources

- Xilinx Vitis HLS Docs
- FPGA CNN papers
- Embedded ML tutorials

---

## 🚧 Future Scope

- DMA‑based high‑throughput data transfer
- Increased parallelism across CNN layers
- Support for larger or deeper models
- Integration with real‑time sensor or camera inputs

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

## 📜 License

MIT License

---

## ⭐ Summary

This project demonstrates a complete ML‑to‑hardware deployment flow, showing how a CNN model can be transformed into a hardware accelerator and integrated into a real embedded system using an ESP32‑FPGA interface.

