# YOLOv6 — DPU Profiling

## Overview

This experiment profiles **YOLOv6 inference on the AMD Xilinx Kria KV260** using the Vitis AI DPU. The model is executed through a C++ inference application, while **VAITrace** is used to analyze the DPU workload, execution time, computational efficiency, memory traffic, and CPU-side execution.

The profile provides insight into how YOLOv6 utilizes the KV260 DPU and how its computational and memory characteristics compare with the other YOLO models evaluated in this project.

---

## VAITrace Profile

![YOLOv6 VAITrace DPU Profile](yolov6dpu.png)

The profile was collected using a **single DPU instance with batch size 1**. VAITrace reports the profiled DPU subgraph as:

```text id="v6subgraph"
...epBackbone_backbone__RealVGGBlock_stem__Conv2d_conv__input_3
```

### DPU Performance

| Metric            |                                                            Result |
| ----------------- | ----------------------------------------------------------------: |
| DPU               |                                                     `DPUCZDX8G_1` |
| Batch Size        |                                                               `1` |
| DPU SubGraph      | `...epBackbone_backbone__RealVGGBlock_stem__Conv2d_conv__input_3` |
| Workload          |                                                    **81.415 GOP** |
| Software Runtime  |                                                     **75.103 ms** |
| Hardware Runtime  |                                                     **74.955 ms** |
| DPU Efficiency    |                                                         **88.4%** |
| Weight/Bias Load  |                                                     **32.657 MB** |
| Feature Map Load  |                                                     **79.082 MB** |
| Feature Map Store |                                                     **45.409 MB** |
| Average Bandwidth |                                                 **2096.576 MB/s** |

### What the Results Show

The profiled YOLOv6 DPU subgraph represents an **81.415 GOP** computational workload and requires **74.955 ms** of DPU hardware execution time. The software-reported runtime of **75.103 ms** is very close to the hardware measurement.

The most notable result is the **88.4% DPU efficiency**, which is the highest efficiency observed among the YOLOv2, YOLOv3, YOLOv4, YOLOv5-Nano, and YOLOv6 profiles collected so far. This indicates that the profiled YOLOv6 workload makes particularly effective use of the available DPU computational resources.

The profile records **32.657 MB** of weight and bias loading, together with **79.082 MB** of feature-map loading and **45.409 MB** of feature-map storage. The resulting average external-memory bandwidth is **2096.576 MB/s**.

---

## CPU-Side Execution

VAITrace reports the following CPU-side functions:

| Function                                 | Runs | Average Runtime |
| ---------------------------------------- | ---: | --------------: |
| `cv::resize`                             |  167 |       20.189 ms |
| `xir::XrtCu::run`                        |  166 |       75.068 ms |
| `vitis::ai::DpuTaskImp::run`             |  166 |       75.556 ms |
| `vitis::ai::ConfigurableDpuTaskImp::run` |  166 |       75.577 ms |
| `cv::imshow_1`                           |  166 |        0.521 ms |

The CPU profile shows that the DPU execution is surrounded by additional software operations. The Vitis AI DPU task functions are reported at approximately **75.5 ms**, closely corresponding to the **74.955 ms** DPU hardware runtime.

A notable CPU-side result is `cv::resize`, which has an average runtime of **20.189 ms** in this profile. This is substantially higher than the resize times reported in the other model profiles collected in this project and therefore represents a significant measured CPU-side operation in the YOLOv6 profiling result.

The display operation `cv::imshow_1` contributes only **0.521 ms** per invocation.

> **The DPU hardware runtime represents the accelerator portion of execution and should not be interpreted as the complete application latency.**

---

## Key Observations

* **Highest DPU efficiency:** YOLOv6 achieves **88.4% efficiency**, the highest reported among the profiles collected so far.
* **Computational workload:** The profiled DPU subgraph represents **81.415 GOP**.
* **DPU latency:** The measured hardware runtime is **74.955 ms**.
* **Memory traffic:** The profile records **32.657 MB** of weight/bias loading, **79.082 MB** of feature-map loading, and **45.409 MB** of feature-map storage.
* **Memory bandwidth:** The measured average external-memory bandwidth is **2096.576 MB/s**.
* **CPU preprocessing:** `cv::resize` is reported at **20.189 ms**, making it a notable CPU-side operation in this profile.
* **DPU utilization:** The high efficiency indicates that the relatively large YOLOv6 workload maps effectively onto the available DPU compute resources.
