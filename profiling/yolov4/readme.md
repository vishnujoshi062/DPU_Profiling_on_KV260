# YOLOv4 — DPU Profiling

## Overview

This experiment profiles **YOLOv4 inference on the AMD Xilinx Kria KV260** using the Vitis AI DPU. The model is executed through a C++ inference application, while **VAITrace** is used to examine the DPU workload, execution time, computational efficiency, memory traffic, and CPU-side runtime.

The profile provides a view of how the substantially larger YOLOv4 workload is handled by the KV260 DPU and how its execution compares with the surrounding software pipeline.

---

## VAITrace Profile

![YOLOv4 VAITrace DPU Profile](yolov4dpu.png)

The profile was collected using a **single DPU instance with batch size 1**. VAITrace reports the profiled DPU subgraph as:

```text
...eatureConcat_module_list__ModuleList_108__Cat_cat__input_214
```

### DPU Performance

| Metric            |                                                            Result |
| ----------------- | ----------------------------------------------------------------: |
| DPU               |                                                     `DPUCZDX8G_1` |
| Batch Size        |                                                               `1` |
| DPU SubGraph      | `...eatureConcat_module_list__ModuleList_108__Cat_cat__input_214` |
| Workload          |                                                   **122.172 GOP** |
| Software Runtime  |                                                    **119.353 ms** |
| Hardware Runtime  |                                                    **119.191 ms** |
| DPU Efficiency    |                                                         **83.4%** |
| Weight/Bias Load  |                                                     **52.566 MB** |
| Feature Map Load  |                                                    **154.355 MB** |
| Feature Map Store |                                                     **96.349 MB** |
| Average Bandwidth |                                                 **2544.410 MB/s** |

### What the Results Show

The YOLOv4 profile represents a **122.172 GOP** DPU workload, requiring **119.191 ms** of hardware execution time. The software runtime of **119.353 ms** is very close to the hardware measurement, showing a close correspondence between the software-observed and hardware execution times for the profiled DPU operation.

A notable result is the **83.4% DPU efficiency**. Despite the significantly larger workload, the DPU achieves a higher reported efficiency than the YOLOv2 and YOLOv3 profiles, indicating strong utilization of the available DPU computational resources for this workload.

The memory activity is also considerably higher. The profile reports **154.355 MB** of feature-map loading and **96.349 MB** of feature-map storage, together with **52.566 MB** of weight and bias loading. The resulting average external-memory bandwidth is **2544.410 MB/s**.

---

## CPU-Side Execution

VAITrace also reports functions executed on the CPU outside the DPU graph.

| Function                                 | Runs | Average Runtime |
| ---------------------------------------- | ---: | --------------: |
| `cv::resize`                             |  177 |        4.580 ms |
| `xir::XrtCu::run`                        |  176 |      119.308 ms |
| `vitis::ai::DpuTaskImp::run`             |  176 |      119.851 ms |
| `vitis::ai::ConfigurableDpuTaskImp::run` |  176 |      119.873 ms |
| `vitis::ai::YOLOv3Imp::run`              |  176 |      128.850 ms |
| `cv::imshow_1`                           |  176 |        0.450 ms |

The CPU-side profile shows that the higher-level model execution takes longer than the DPU hardware operation itself. The Vitis AI model execution function averages **128.850 ms**, compared with **119.191 ms** for the DPU hardware runtime.

The preprocessing operation `cv::resize` contributes an average of **4.580 ms**, while `cv::imshow_1` contributes only **0.450 ms** per invocation.

> **The DPU hardware runtime represents the accelerator portion of execution and should not be interpreted as the complete application latency.**

---

## Key Observations

* **Large computational workload:** The profiled YOLOv4 subgraph represents **122.172 GOP**, substantially higher than the YOLOv2 and YOLOv3 profiles.
* **DPU latency:** The measured hardware runtime is **119.191 ms**.
* **High DPU efficiency:** YOLOv4 achieves **83.4% efficiency**, the highest among the YOLOv2, YOLOv3, and YOLOv4 profiles collected in this project.
* **High feature-map traffic:** The profile records **154.355 MB** of feature-map loading and **96.349 MB** of feature-map storage.
* **Memory bandwidth:** The average external-memory bandwidth reaches **2544.410 MB/s**, higher than the YOLOv2 and YOLOv3 profiles.
* **CPU overhead:** `vitis::ai::YOLOv3Imp::run` averages **128.850 ms**, exceeding the DPU hardware runtime because the higher-level inference function includes software/runtime activity surrounding the DPU execution.
* **Architecture vs. efficiency:** The profile shows that a larger computational workload does not necessarily result in lower DPU efficiency. YOLOv4 achieves **83.4% efficiency** despite its substantially larger workload.
