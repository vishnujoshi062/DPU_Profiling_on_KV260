# DPU Profiling on AMD Xilinx Kria KV260

## Overview

This project focuses on deploying and profiling multiple **YOLO object detection models** on the **AMD Xilinx Kria KV260** using **Vitis AI and the DPU accelerator**. Custom C++ inference applications are used to run the models on the embedded platform, while **VAITrace** is used to analyze their DPU execution characteristics and system-level runtime behavior.

The objective is to understand how different YOLO architectures and lightweight variants behave on an FPGA-based edge AI platform, with particular focus on **DPU workload, hardware execution time, efficiency, memory traffic, bandwidth, and CPU-side overhead**.

### Models

The project currently includes:

* **YOLOv2**
* **YOLOv3**
* **YOLOv4**
* **YOLOv5-Nano**
* **YOLOX-Nano**

Each model is deployed as a Vitis AI `.xmodel` and executed through a C++ application on the KV260 DPU.

---

## Why YOLO?

YOLO models are widely used for real-time object detection because they provide a useful trade-off between **accuracy, computational complexity, and inference latency**. The different YOLO generations and lightweight variants make them suitable for investigating how changes in model architecture translate into performance on resource-constrained edge accelerators.

The following Ultralytics benchmark illustrates this accuracy-versus-latency trade-off across different YOLO model generations. The benchmark shown is measured on an **NVIDIA T4 using TensorRT 10 FP16**, and is included only as a reference for the broader YOLO model-performance landscape; the profiling results in this repository are obtained separately on the **Kria KV260 DPU**.

![Ultralytics YOLO Performance Comparison](docs/performance-comparisonultralytics.png)

---

## DPU Profiling with VAITrace

The deployed models are profiled using **VAITrace** to obtain detailed information about the execution of the DPU and the surrounding software pipeline.

The profiling output includes:

* **Workload (WL)** : DPU computational workload
* **Software Runtime (SW_RT)** : software-side execution time
* **Hardware Runtime (HW_RT)** : DPU hardware execution time
* **Efficiency** : DPU performance relative to its theoretical peak
* **Load/Store Feature Map** : external memory traffic for feature maps
* **Load Weight/Bias** : external memory traffic for weights and biases
* **Average Bandwidth** : average external memory bandwidth
* **CPU Functions** : execution time and call count of CPU-side functions such as preprocessing, Vitis AI runtime calls, inference functions, and display operations

The complete profiling results for each model are available in the corresponding directory under [`profiling/`](profiling/).

---

## Running the Profiling

After compiling the corresponding C++ application and preparing the required `.xmodel`, VAITrace can be executed using:

```bash
vaitrace --txt_summary -t <seconds> ./executable ./xmodel
```

For example:

```bash
vaitrace --txt_summary -t 60 ./test_yolox tsd_yolox_pt
```

where:

* `--txt_summary` generates the profiling summary as text
* `-t <seconds>` specifies the profiling duration
* `./executable` is the compiled C++ inference application
* `./xmodel` is the Vitis AI model used for inference

The resulting VAITrace output is retained with the corresponding model's profiling results for analysis.

---

## Platform

| Component       | Platform                                        |
| --------------- | ----------------------------------------------- |
| Hardware        | AMD Xilinx Kria KV260                           |
| AI Accelerator  | DPU                                             |
| AI Runtime      | Vitis AI                                        |
| Application     | C++                                             |
| Computer Vision | OpenCV                                          |
| Profiling       | VAITrace                                        |
| Models          | YOLOv2, YOLOv3, YOLOv4, YOLOv5-Nano, YOLOX-Nano |
