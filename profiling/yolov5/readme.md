# YOLOv5-Nano — DPU Profiling

## Overview

This experiment profiles **YOLOv5-Nano inference on the AMD Xilinx Kria KV260** using the Vitis AI DPU. The lightweight YOLOv5-Nano model is executed through a C++ inference application, while **VAITrace** is used to analyze DPU workload, execution time, efficiency, memory traffic, and CPU-side runtime.

As a lightweight YOLO variant, YOLOv5-Nano provides an interesting contrast to the larger YOLO models profiled in this project, particularly in terms of computational workload and memory behavior.

---

## VAITrace Profile

![YOLOv5-Nano VAITrace DPU Profile](yolov5dpu.png)

The profile was collected using a **single DPU instance with batch size 1**. VAITrace reports the profiled DPU subgraph as:

```text id="2r6h4d"
Model__Model_C3_model__C3_13__Cat_cat__input_111
```

### DPU Performance

| Metric            |                                             Result |
| ----------------- | -------------------------------------------------: |
| DPU               |                                      `DPUCZDX8G_1` |
| Batch Size        |                                                `1` |
| DPU SubGraph      | `Model__Model_C3_model__C3_13__Cat_cat__input_111` |
| Workload          |                                      **4.488 GOP** |
| Software Runtime  |                                       **7.162 ms** |
| Hardware Runtime  |                                       **7.051 ms** |
| DPU Efficiency    |                                          **51.8%** |
| Weight/Bias Load  |                                       **1.781 MB** |
| Feature Map Load  |                                      **16.997 MB** |
| Feature Map Store |                                      **11.222 MB** |
| Average Bandwidth |                                  **4254.712 MB/s** |

### What the Results Show

The profiled YOLOv5-Nano DPU subgraph represents a relatively small **4.488 GOP** computational workload and requires **7.051 ms** of hardware execution time. The software-reported runtime is **7.162 ms**, remaining close to the measured hardware runtime.

The DPU efficiency is **51.8%**, which is considerably lower than the efficiencies observed in the YOLOv2, YOLOv3, and YOLOv4 profiles. This indicates that the smaller workload does not fully utilize the available DPU computational capability.

At the same time, the profile shows significant memory activity relative to the computational workload. Only **1.781 MB** of weight and bias data is loaded, while **16.997 MB** of feature maps are loaded and **11.222 MB** are stored. The resulting average external-memory bandwidth is **4254.712 MB/s**, the highest among the profiles considered so far.

This makes the YOLOv5-Nano result particularly useful for illustrating that **DPU performance is influenced by both computation and data movement**. A lightweight model can have a low computational workload while still generating substantial memory traffic.

---

## CPU-Side Execution

VAITrace reports the following CPU-side functions:

| Function                                 | Runs | Average Runtime |
| ---------------------------------------- | ---: | --------------: |
| `cv::resize`                             |  459 |        4.469 ms |
| `xir::XrtCu::run`                        |  459 |        7.139 ms |
| `vitis::ai::DpuTaskImp::run`             |  459 |        7.644 ms |
| `vitis::ai::ConfigurableDpuTaskImp::run` |  459 |        7.662 ms |
| `vitis::ai::YOLOv3Imp::run`              |  459 |       16.419 ms |
| `cv::imshow_1`                           |  459 |        0.420 ms |

The CPU-side results show that the higher-level model execution takes longer than the DPU hardware operation. The reported model execution function averages **16.419 ms**, compared with **7.051 ms** for the DPU hardware runtime.

The preprocessing operation `cv::resize` contributes **4.469 ms** on average, while the display operation `cv::imshow_1` contributes only **0.420 ms**.

> **The DPU hardware runtime represents only the accelerator portion of the inference pipeline and should not be interpreted as the complete application latency.**

**Note:** The VAITrace output identifies the model execution function as `vitis::ai::YOLOv3Imp::run`. This name is retained exactly as reported by the profiling output.

---

## Key Observations

* **Lightweight workload:** The profiled subgraph represents only **4.488 GOP**, substantially lower than the workloads measured for YOLOv2, YOLOv3, and YOLOv4.
* **Low DPU latency:** The measured hardware runtime is **7.051 ms**.
* **DPU efficiency:** The reported efficiency is **51.8%**, indicating lower utilization of the DPU's theoretical computational capability compared with the larger workloads profiled earlier.
* **High memory bandwidth:** Despite the small computational workload, the average external-memory bandwidth reaches **4254.712 MB/s**, the highest among the profiles considered so far.
* **Feature-map traffic:** **16.997 MB** of feature maps are loaded and **11.222 MB** are stored, showing that data movement remains significant even for this lightweight model.
* **CPU overhead:** The higher-level model execution averages **16.419 ms**, considerably above the **7.051 ms** DPU hardware runtime.
* **Computation vs. memory:** The profile demonstrates that reducing model computation does not necessarily reduce memory-bandwidth demand or maximize DPU utilization.
