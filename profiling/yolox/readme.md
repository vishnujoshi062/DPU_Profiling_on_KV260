# YOLOX-Nano — DPU Profiling

## Overview

This experiment profiles **YOLOX-Nano inference on the AMD Xilinx Kria KV260** using the Vitis AI DPU. The lightweight YOLOX-Nano model is executed through a C++ inference application, while **VAITrace** is used to analyze the DPU workload, execution time, computational efficiency, memory traffic, and CPU-side runtime.

YOLOX-Nano provides a lightweight workload for examining how a small object-detection model utilizes the DPU and how its computational requirements relate to memory activity and software overhead.

---

## VAITrace Profile

![YOLOX-Nano VAITrace DPU Profile](yoloxnano.png)

The profile was collected using a **single DPU instance with batch size 1**. VAITrace reports the profiled DPU subgraph as:

```text id="yolxsubgraph"
...FPN_backbone__BaseConv_lateral_conv0__Conv2d_conv__input_277
```

### DPU Performance

| Metric            |                                                            Result |
| ----------------- | ----------------------------------------------------------------: |
| DPU               |                                                     `DPUCZDX8G_1` |
| Batch Size        |                                                               `1` |
| DPU SubGraph      | `...FPN_backbone__BaseConv_lateral_conv0__Conv2d_conv__input_277` |
| Workload          |                                                     **0.949 GOP** |
| Software Runtime  |                                                      **3.679 ms** |
| Hardware Runtime  |                                                      **3.560 ms** |
| DPU Efficiency    |                                                         **21.7%** |
| Weight/Bias Load  |                                                      **0.861 MB** |
| Feature Map Load  |                                                      **4.284 MB** |
| Feature Map Store |                                                      **2.774 MB** |
| Average Bandwidth |                                                 **2224.293 MB/s** |

### What the Results Show

The profiled YOLOX-Nano DPU subgraph represents a very small **0.949 GOP** computational workload and requires only **3.560 ms** of DPU hardware execution time. The software-reported runtime of **3.679 ms** is closely aligned with the hardware measurement.

The reported DPU efficiency is **21.7%**, which is significantly lower than the efficiencies observed for the larger YOLOv2, YOLOv3, YOLOv4, and YOLOv6 workloads in this project. This indicates that the small YOLOX-Nano workload does not fully utilize the available DPU computational capability.

Despite the low computational workload, the DPU still performs external-memory transfers. The profile records **0.861 MB** of weight and bias loading, **4.284 MB** of feature-map loading, and **2.774 MB** of feature-map storage, with an average external-memory bandwidth of **2224.293 MB/s**.

This demonstrates that a lightweight model can achieve low DPU execution latency while still exhibiting relatively low DPU computational efficiency.

---

## CPU-Side Execution

VAITrace reports the following CPU-side functions:

| Function                                 | Runs | Average Runtime |
| ---------------------------------------- | ---: | --------------: |
| `cv::resize`                             |  540 |        3.453 ms |
| `xir::XrtCu::run`                        |  540 |        3.657 ms |
| `vitis::ai::DpuTaskImp::run`             |  540 |        3.984 ms |
| `vitis::ai::ConfigurableDpuTaskImp::run` |  540 |        4.001 ms |
| `vitis::ai::YOLOvXImp::run_1`            |  540 |        9.290 ms |
| `vitis::ai::YOLOvXImp::run`              |  540 |        9.259 ms |
| `cv::imshow_1`                           |  540 |        0.453 ms |

The CPU-side profile shows that the complete YOLOX-Nano execution path takes longer than the DPU hardware operation. The higher-level YOLOX execution functions average approximately **9.26–9.29 ms**, compared with **3.560 ms** for the DPU hardware runtime.

Image resizing contributes **3.453 ms** on average, while display contributes only **0.453 ms**.

The profile therefore shows a clear difference between the **DPU computation time** and the **time spent by the complete software inference path**.

> **The DPU hardware runtime represents the accelerator portion of execution and should not be interpreted as the complete application latency.**

---

## Key Observations

* **Very small workload:** The profiled YOLOX-Nano subgraph represents only **0.949 GOP**.
* **Low DPU latency:** The measured hardware runtime is **3.560 ms**, the lowest among the profiles collected in this project.
* **DPU efficiency:** The reported efficiency is **21.7%**, indicating relatively low utilization of the DPU's theoretical computational capability for this small workload.
* **Memory activity:** The profile records **0.861 MB** of weight/bias loading, **4.284 MB** of feature-map loading, and **2.774 MB** of feature-map storage.
* **Memory bandwidth:** The average external-memory bandwidth is **2224.293 MB/s** despite the very small computational workload.
* **CPU overhead:** The higher-level YOLOX execution functions average approximately **9.3 ms**, significantly above the **3.560 ms** DPU hardware runtime.
* **Lightweight-model behavior:** YOLOX-Nano demonstrates that minimizing computational workload can reduce DPU latency substantially, but does not necessarily result in high DPU efficiency.
