# YOLOv3 — DPU Profiling

## Overview

This experiment profiles **YOLOv3 inference on the AMD Xilinx Kria KV260** using the Vitis AI DPU. The YOLOv3 model is executed through a C++ inference application, with VAITrace used to analyze the DPU workload, execution time, computational efficiency, memory traffic, and CPU-side runtime.

The profile provides a detailed view of how the YOLOv3 workload is handled by the KV260 DPU and the software pipeline surrounding the accelerator.

---

## VAITrace Profile

![YOLOv3 VAITrace DPU Profile](yolov3dpu.png)

The profile was collected using a **single DPU instance with batch size 1**. VAITrace identifies the profiled DPU subgraph as `add_1/add`.

### DPU Performance

| Metric            |            Result |
| ----------------- | ----------------: |
| DPU               |     `DPUCZDX8G_1` |
| Batch Size        |               `1` |
| DPU SubGraph      |       `add_1/add` |
| Workload          |    **65.496 GOP** |
| Software Runtime  |     **67.200 ms** |
| Hardware Runtime  |     **67.050 ms** |
| DPU Efficiency    |         **79.5%** |
| Weight/Bias Load  |     **58.746 MB** |
| Feature Map Load  |     **53.562 MB** |
| Feature Map Store |     **33.427 MB** |
| Average Bandwidth | **2173.515 MB/s** |

### What the Results Show

The profiled YOLOv3 DPU subgraph represents a **65.496 GOP** computational workload and requires **67.050 ms** of DPU hardware execution time. The software-reported runtime of **67.200 ms** is very close to the hardware measurement, indicating that the software and hardware execution measurements are closely aligned for this workload.

The DPU achieves an efficiency of **79.5%**, showing that the workload makes effective use of the available DPU computational resources.

Compared with the YOLOv2 profile, the YOLOv3 workload is substantially larger at **65.496 GOP**, resulting in a higher DPU hardware runtime of **67.050 ms**. The profile also shows higher feature-map traffic, with **53.562 MB** loaded and **33.427 MB** stored during the profiled execution.

The measured average external-memory bandwidth is **2173.515 MB/s**, reflecting the memory activity associated with the YOLOv3 DPU workload.

---

## CPU-Side Execution

VAITrace also reports functions executed on the CPU outside the DPU graph.

| Function                                 | Runs | Average Runtime |
| ---------------------------------------- | ---: | --------------: |
| `cv::resize`                             |  308 |        2.996 ms |
| `xir::XrtCu::run`                        |  307 |       67.162 ms |
| `vitis::ai::DpuTaskImp::run`             |  307 |       67.546 ms |
| `vitis::ai::ConfigurableDpuTaskImp::run` |  307 |       67.565 ms |
| `vitis::ai::YOLOv3Imp::run`              |  307 |       72.182 ms |
| `cv::imshow_1`                           |  307 |        0.459 ms |

The CPU-side profile shows that the higher-level YOLOv3 execution takes longer than the DPU hardware operation itself.

The `vitis::ai::YOLOv3Imp::run` function averages **72.182 ms**, compared with **67.050 ms** for the DPU hardware runtime. This difference represents additional software/runtime activity surrounding the DPU execution.

The preprocessing operation `cv::resize` contributes an average of **2.996 ms**, while the display operation `cv::imshow_1` contributes only **0.459 ms** per invocation in the profiled application.

> **The 67.050 ms DPU hardware runtime represents the accelerator portion of execution and should not be interpreted as the complete application latency.**

---

## Key Observations

* **Computational workload:** The profiled YOLOv3 DPU subgraph represents **65.496 GOP**, substantially more computation than the YOLOv2 profile.
* **DPU latency:** The measured hardware runtime is **67.050 ms**.
* **DPU efficiency:** The workload achieves **79.5% efficiency**, indicating effective utilization of the DPU.
* **Memory traffic:** The profile records **58.746 MB** of weight/bias loading, **53.562 MB** of feature-map loading, and **33.427 MB** of feature-map storage.
* **Memory bandwidth:** The average external-memory bandwidth is **2173.515 MB/s**.
* **CPU overhead:** `vitis::ai::YOLOv3Imp::run` averages **72.182 ms**, exceeding the DPU hardware runtime because the complete model execution path includes software/runtime operations around the DPU.
* **YOLOv2 vs YOLOv3:** The YOLOv3 profile demonstrates a significantly larger computational workload and correspondingly higher DPU execution time, while maintaining a high DPU efficiency of **79.5%**.
