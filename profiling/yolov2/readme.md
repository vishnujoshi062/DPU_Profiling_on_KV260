# YOLOv2 — DPU Profiling

## Overview

This experiment profiles **YOLOv2 inference on the AMD Xilinx Kria KV260** using the Vitis AI DPU. A custom C++ application captures frames from a USB webcam and passes them through the Vitis AI YOLOv2 inference pipeline. The DPU execution and surrounding CPU-side operations are profiled using **VAITrace**.

The purpose of this profile is to understand the computational workload, DPU execution time, accelerator efficiency, memory traffic, and software overhead associated with running YOLOv2 on the KV260.

---

## VAITrace Profile

![YOLOv2 VAITrace DPU Profile](yolov2dpu.png)

The profile was collected using a **single DPU instance with batch size 1**. VAITrace identifies the profiled DPU subgraph as `layer0-conv`.

### DPU Performance

| Metric            |            Result |
| ----------------- | ----------------: |
| DPU               |     `DPUCZDX8G_1` |
| Batch Size        |               `1` |
| DPU SubGraph      |     `layer0-conv` |
| Workload          |    **34.082 GOP** |
| Software Runtime  |     **33.862 ms** |
| Hardware Runtime  |     **33.725 ms** |
| DPU Efficiency    |         **82.2%** |
| Weight/Bias Load  |     **48.299 MB** |
| Feature Map Load  |     **22.107 MB** |
| Feature Map Store |      **7.823 MB** |
| Average Bandwidth | **2319.663 MB/s** |

### What the Results Show

The profiled YOLOv2 DPU subgraph has a workload of **34.082 GOP** and requires **33.725 ms of hardware execution time**. The software-reported runtime is **33.862 ms**, showing that the software and hardware measurements are closely aligned for this DPU operation.

The most notable result is the **82.2% DPU efficiency**. This indicates that the profiled workload makes effective use of the available DPU computational resources.

The workload also generates substantial external-memory traffic. **48.299 MB** of weights and biases are loaded, while **22.107 MB** of feature maps are loaded and **7.823 MB** are stored. The resulting average external-memory bandwidth is **2319.663 MB/s**.

---

## CPU-Side Execution

VAITrace also reports functions that execute on the CPU outside the DPU graph.

| Function                                 | Runs | Average Runtime |
| ---------------------------------------- | ---: | --------------: |
| `cv::resize`                             |  444 |        3.254 ms |
| `xir::XrtCu::run`                        |  443 |       33.820 ms |
| `vitis::ai::DpuTaskImp::run`             |  443 |       34.140 ms |
| `vitis::ai::ConfigurableDpuTaskImp::run` |  443 |       34.159 ms |
| `vitis::ai::YOLOv2Imp::run`              |  443 |       38.922 ms |
| `cv::imshow_1`                           |  443 |        0.479 ms |

The CPU profile shows that the DPU is only one part of the complete inference pipeline.

`cv::resize` accounts for an average of **3.254 ms** of CPU-side preprocessing, while `vitis::ai::YOLOv2Imp::run` averages **38.922 ms**. The DPU/runtime functions are around **34 ms**, which is consistent with the approximately **33.7 ms DPU hardware runtime** reported in the DPU summary.

The higher-level YOLOv2 runtime therefore includes additional software overhead around the DPU execution.

> **DPU hardware runtime should not be treated as the total application latency.**

---

## Key Observations

* **High DPU efficiency:** The YOLOv2 workload achieves **82.2% efficiency**, indicating effective utilization of the DPU.
* **Compute workload:** The profiled DPU subgraph represents a **34.082 GOP** workload.
* **DPU latency:** The measured hardware execution time is **33.725 ms**.
* **Memory activity:** The workload involves **48.299 MB** of weight/bias loading, along with **22.107 MB** of feature-map loading and **7.823 MB** of feature-map storage.
* **Memory bandwidth:** The measured average external-memory bandwidth is **2319.663 MB/s**.
* **CPU overhead:** The complete YOLOv2 execution path takes longer than the DPU hardware operation because preprocessing and Vitis AI runtime/model-management operations also execute on the CPU.
* **Pipeline perspective:** The profile demonstrates that DPU performance should be evaluated together with the CPU-side operations surrounding accelerator execution.
