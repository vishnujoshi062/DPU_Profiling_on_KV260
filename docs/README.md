# VAITrace Profiling Metrics

This document explains the main metrics reported by **VAITrace** while profiling YOLO inference on the **AMD Xilinx Kria KV260 DPU**.

VAITrace provides two useful views of execution: the **DPU Summary**, which describes the neural-network computation executed on the DPU, and **CPU Functions**, which shows the software operations surrounding the DPU execution.

---

## DPU Summary

| Metric                        | Description                                                                     | Unit |
| ----------------------------- | ------------------------------------------------------------------------------- | ---- |
| **WL (Work Load)**            | Amount of computation performed by the DPU subgraph.                            | GOP  |
| **SW_RT (Software Run Time)** | Execution time calculated from the software/runtime side of the DPU operation.  | ms   |
| **HW_RT (Hardware Run Time)** | Time taken by the DPU hardware to execute the profiled workload.                | ms   |
| **Effi (Efficiency)**         | Actual DPU performance relative to the theoretical peak performance of the DPU. | %    |
| **LdWB**                      | Amount of weight and bias data loaded from external memory.                     | MB   |
| **LdFM**                      | Amount of feature-map data loaded from external memory.                         | MB   |
| **StFM**                      | Amount of feature-map data stored to external memory.                           | MB   |
| **AvgBw (Average Bandwidth)** | Average external-memory bandwidth used during the DPU execution.                | MB/s |

### How to interpret these metrics

**WL** indicates how computationally demanding the DPU subgraph is. A larger workload generally means more operations have to be performed, but workload alone does not determine latency.

**HW_RT** is the key metric for understanding the actual DPU execution time. For a latency-sensitive application, a lower hardware runtime is generally desirable.

**Effi** indicates how effectively the DPU's available computational capability is being used. A higher value means the workload achieves a larger fraction of the DPU's theoretical peak performance.

**LdWB, LdFM and StFM** describe external-memory traffic. In particular, feature-map movement can contribute significantly to memory activity even when the computational workload is relatively small.

**AvgBw** shows the memory bandwidth required by the workload. It helps indicate whether a model places significant demand on the external-memory subsystem.

---

## CPU Functions

VAITrace also reports functions that execute on the **CPU rather than inside the DPU graph**.

Typical functions in the YOLO pipeline include:

* OpenCV preprocessing such as `cv::resize`
* Vitis AI runtime functions
* DPU task management
* YOLO model execution functions
* Display operations such as `cv::imshow`

Each function is reported with:

| Field              | Description                               |
| ------------------ | ----------------------------------------- |
| **Function**       | CPU-side function being profiled          |
| **Device**         | Execution device, typically CPU           |
| **Runs**           | Number of times the function was executed |
| **AverageRunTime** | Average execution time per invocation.    |

For example:

```text
cv::resize              | CPU | 540 | 3.453 ms
vitis::ai::YOLOvXImp::run | CPU | 540 | 9.259 ms
```

This shows that the CPU is still involved in the inference pipeline even though the neural-network computation is accelerated by the DPU.

---

## DPU Runtime vs. Application Runtime

An important point when reading the results is:

> **DPU hardware runtime is not the same as total application runtime.**

A typical inference pipeline is:

```text
Camera
  ↓
Pre-processing
  ↓
Vitis AI Runtime
  ↓
DPU Inference
  ↓
Post-processing
  ↓
Display
```

`HW_RT` describes the **DPU hardware portion** of this pipeline. CPU functions such as preprocessing, runtime calls, model handling, and display can add additional execution time.

Therefore, both sections of the VAITrace output are retained in this project to understand **DPU performance as well as the surrounding software overhead**.

---

## Metrics Used for Model Comparison

For the YOLO models profiled in this project, the most relevant metrics are:

* **HW_RT** → DPU execution latency
* **Effi** → DPU computational efficiency
* **WL** → computational workload
* **LdWB / LdFM / StFM** → external-memory traffic
* **AvgBw** → memory bandwidth demand
* **CPU Functions** → software-side execution overhead

These metrics provide a more complete picture of accelerator performance than a single FPS value, allowing the different YOLO architectures to be analyzed in terms of **computation, memory behavior, DPU utilization, and CPU overhead**.
