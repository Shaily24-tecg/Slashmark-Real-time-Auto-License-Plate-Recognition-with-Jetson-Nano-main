# Slashmark-Real-time-Auto-License-Plate-Recognition-with-Jetson-Nano-main

A real-time Automatic License Plate Recognition (ALPR) system built on **NVIDIA Jetson Nano** using **Jetson Inference**, **TensorRT**, and **ONNX** models. The system detects vehicle license plates from a live camera feed and recognizes the license number using Optical Character Recognition (OCR).

---

## Features

- Real-time license plate detection
- Optical Character Recognition (OCR)
- Optimized for NVIDIA Jetson Nano
- ONNX model support
- Live camera streaming
- High-performance inference using TensorRT

---

## Tech Stack

- Python 3
- NVIDIA Jetson Nano
- Jetson Inference
- TensorRT
- OpenCV
- ONNX
- SSD MobileNet

---

## Project Structure

```
.
├── dataset/
├── doc/
├── networks/
│   ├── az_plate/
│   ├── az_ocr/
│   └── labels.txt
├── detectnet-camera.py
├── README.md
└── requirements.txt
```

---

## Requirements

- NVIDIA Jetson Nano
- JetPack SDK
- Python 3.x
- OpenCV
- Jetson Inference
- TensorRT

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Shaily24-tecg/Slashmark-Real-time-Auto-License-Plate-Recognition-with-Jetson-Nano-main.git
```

Go to the project directory:

```bash
cd Slashmark-Real-time-Auto-License-Plate-Recognition-with-Jetson-Nano-main
```

Install the required dependencies.

---

## Usage

Run the detection script:

```bash
python3 detectnet-camera.py
```

Or run with a custom OCR model:

```bash
python3 detectnet-camera.py \
--model=./networks/az_ocr/az_ocr_ssdmobilenetv1_2.onnx \
--class_labels=./networks/az_ocr/labels.txt \
--input_blob=input_0 \
--output_cvg=scores \
--output_bbox=boxes
```

---

## Output

The system performs:

- Vehicle detection
- License plate localization
- OCR-based text recognition
- Real-time display of detected license numbers

---

## Demo

You can add screenshots or GIFs inside the `doc/images` folder and display them here.

---

## Applications

- Smart Parking Systems
- Traffic Monitoring
- Toll Collection
- Vehicle Access Control
- Security & Surveillance

---

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

## License

This project is intended for educational and research purposes.

---

## Author

**Shaily**

## Intern ID

SMI85485

---

⭐ If you found this project helpful, please consider giving it a Star on GitHub.